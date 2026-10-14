# ট্রানজ্যাকশনাল আউটবক্স প্যাটার্ন (Transactional Outbox Pattern)

> **ব্যবসায়িক ডেটাবেস আপডেট এবং সংশ্লিষ্ট ডোমেইন ইভেন্ট একই সাথে নির্ভরযোগ্যভাবে প্রকাশ করার নিখুঁত কৌশল।**

---

## ১. মূল সমস্যা (The Problem)

```mermaid
sequenceDiagram
    DB->>DB: UPDATE order SET status='paid'
    DB->>Queue: PUBLISH "OrderPaid"
    Queue-->>Handler: Process
    Handler->>DB: READ order details
    Note over DB,Queue: যদি মেসেজ কিউ ডাউন থাকে বা দ্বিতীয় ধাপ ব্যর্থ হয়?
```

**সমস্যা**: ডেটাবেস আপডেট করা এবং মেসেজ কিউতে ইভেন্ট পাবলিশ করা দুটি সম্পূর্ণ আলাদা নেটওয়ার্ক অপারেশন—এরা একসাথে অ্যাটমিক (Atomic) নয়। যদি ডেটাবেস ট্রানজ্যাকশন সফল হয় কিন্তু কিউতে মেসেজ পাঠানোর সময় নেটওয়ার্ক ফেইল করে, তবে ডেটাবেস ও কিউয়ের মধ্যে মারাত্মক অমিল (Data Inconsistency) তৈরি হয়।

---

## ২. সমাধান: আউটবক্স প্যাটার্ন (The Outbox Solution)

```mermaid
sequenceDiagram
    participant User
    participant DB
    participant OutboxTable
    participant Worker
    
    User->>DB: UPDATE order SET status='paid'
    DB->>DB: INSERT INTO outbox (event)
    DB-->>User: Success
    
    par Async
        Worker->>OutboxTable: SELECT events
        OutboxTable-->>Worker: [OrderPaid]
        Worker->>Queue: PUBLISH "OrderPaid"
        Worker->>OutboxTable: DELETE/MARK processed
    end
```

**একটিমাত্র লোকাল ডেটাবেস ট্রানজ্যাকশনে দুটি কাজ সম্পন্ন করা (Atomic)**:
১. মূল ব্যবসায়িক টেবিলের ডেটা আপডেট করা (যেমন অর্ডার স্ট্যাটাস Paid করা)
২. একই সাথে ডেটাবেসের একটি বিশেষ `outbox` টেবিলে ইভেন্ট রেকর্ড ইনসার্ট করা

**এরপর ব্যাকগ্রাউন্ডে একটি অ্যাসিনক্রোনাস ওয়ার্কার** আউটবক্স টেবিল থেকে ইভেন্টগুলো পড়ে মেসেজ কিউতে (যেমন Kafka বা RabbitMQ) সফলভাবে পাবলিশ করে।

---

## ৩. ইমপ্লিমেন্টেশন ও কোড উদাহরণ

### ডেটাবেস স্কিমা (Database Schema)

```sql
-- মূল ব্যবসায়িক টেবিল
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    customer_id UUID,
    status VARCHAR(20),
    total DECIMAL(10,2),
    created_at TIMESTAMP
);

-- আউটবক্স টেবিল (একই ডেটাবেসে অবস্থান করবে)
CREATE TABLE outbox (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(50),
    aggregate_id UUID,
    event_type VARCHAR(50),
    payload JSONB,
    created_at TIMESTAMP,
    processed_at TIMESTAMP,
    
    INDEX idx_created (created_at),
    INDEX idx_unprocessed (processed_at)
);
```

### অ্যাপ্লিকেশন কোড (Python)

```python
async def process_payment(order_id: str, amount: Decimal):
    async with db.transaction():
        # ১. অর্ডার টেবিল আপডেট করা
        await db.execute(
            "UPDATE orders SET status='paid' WHERE id = ?", 
            order_id
        )
        
        # ২. একই ট্রানজ্যাকশনের ভেতরে আউটবক্স টেবিলে ইভেন্ট লেখা
        await db.execute(
            """INSERT INTO outbox 
               (id, aggregate_type, aggregate_id, event_type, payload, created_at)
               VALUES (?, 'order', ?, 'PaymentReceived', ?, now())""",
            uuid4(), order_id, json.dumps({"amount": str(amount)})
        )
```

### ব্যাকগ্রাউন্ড আউটবক্স ওয়ার্কার (Background Worker)

```python
async def outbox_worker():
    while True:
        # অপ্রসেসড ইভেন্টগুলো ব্যাচ আকারে তুলে নেওয়া
        events = await db.fetch_all(
            """SELECT * FROM outbox 
               WHERE processed_at IS NULL 
               ORDER BY created_at 
               LIMIT 100"""
        )
        
        for event in events:
            try:
                # মেসেজ কিউতে পাঠানো
                await message_queue.publish(
                    topic=event["event_type"],
                    payload=event["payload"]
                )
                # সফল হলে প্রসেসড হিসেবে চিহ্নিত করা
                await db.execute(
                    "UPDATE outbox SET processed_at = NOW() WHERE id = ?",
                    event["id"]
                )
            except Exception as e:
                # ব্যর্থ হলে রিট্রাই লজিক কার্যকর করা
                await handle_failure(event, e)
        
        await asyncio.sleep(1)
```

---

## ৪. দেবেজিয়াম সিডিসি বিকল্প (Debezium CDC Alternative)

কাস্টম পোলিং ওয়ার্কার কোড না লিখে ডেটাবেসের ট্রানজ্যাকশন লগ সরাসরি পড়ার আধুনিক প্রযুক্তি:

```mermaid
graph TB
    DB[(Database)] -->| WAL / Binlog | Debezium[Debezium CDC]
    Debezium -->|Stream| Kafka[Kafka]
    Kafka --> Consumer[Consumer]
```

**Debezium দিয়ে চেঞ্জ ডেটা ক্যাপচার (CDC)-এর সুবিধাসমূহ**:
- ডেটাবেসের রাইট-অ্যাহেড লগ (WAL / MySQL Binlog) সরাসরি পড়ে
- স্বয়ংক্রিয়ভাবে ইভেন্ট Kafka-তে স্ট্রিম করে
- ডেটাবেসে ঘন ঘন `SELECT` পোলিং করার ওভারহেড থাকে না
- কোনো বাড়তি অ্যাপ্লিকেশন কোড লেখার প্রয়োজন হয় না

---

## ৫. ডিজাইনের মূল বিবেচ্য বিষয়সমূহ

### প্রশ্ন: ডিস্ট্রিবিউটেড ট্রানজ্যাকশন (2PC) কেন ব্যবহার করছি না?
**উত্তর**: 
- Two-Phase Commit (2PC) চরম ধীরগতির এবং পারফরম্যান্সে বিশাল ধাক্কা দেয়
- কিউ এবং ডেটাবেস উভয় সিস্টেমেই 2PC সাপোর্ট থাকতে হয় যা বাস্তবে পাওয়া যায় না
- Outbox প্যাটার্ন সাধারণ ডেটাবেস ট্রানজ্যাকশন ব্যবহার করে অনেক হালকা ও শতভাগ নির্ভরযোগ্য সমাধান দেয়

### প্রশ্ন: আউটবক্স ইভেন্ট কি ডুপ্লিকেট হতে পারে?
**উত্তর**: 
- হ্যাঁ, এটি মূলত **At-Least-Once** ডেলিভারি নিশ্চয়তা দেয়। কিউতে মেসেজ পাঠানোর পর ডেটাবেসে স্ট্যাটাস আপডেট করার আগেই ওয়ার্কার ক্র্যাশ করলে মেসেজটি পুনরায় যেতে পারে
- তাই কনজিউমার সার্ভিসগুলোকে অবশ্যই **Idempotent** হতে হবে (ইভেন্ট আইডি দিয়ে ডুপ্লিকেট শনাক্ত করতে হবে)

### প্রশ্ন: বিশাল ট্রাফিক স্কেলে আউটবক্স কীভাবে পরিচালনা করবেন?
**উত্তর**:
- ১০০টি করে ইভেন্ট ব্যাচ আকারে প্রসেস করা
- সমান্তরাল মাল্টিপল ওয়ার্কার চালানো
- `aggregate_id`-এর ওপর ভিত্তি করে শার্ডিং বা পার্টিশনিং করা

---

## ৬. ইন্টারভিউতে যেভাবে তুলে ধরবেন

> "আউটবক্স প্যাটার্ন ডেটাবেস আপডেট এবং মেসেজ কিউ পাবলিশের মধ্যে ডুয়াল-রাইট (Dual-Write) সমস্যা সমাধান করে। আমরা মূল ডেটাবেস আপডেট এবং আউটবক্স টেবিলে ইভেন্ট ইনসার্ট একটিমাত্র লোকাল ডেটাবেস ট্রানজ্যাকশনের মধ্যে সম্পন্ন করব। এরপর একটি অ্যাসিনক্রোনাস ওয়ার্কার (অথবা Debezium CDC) আউটবক্স টেবিল থেকে ইভেন্ট পড়ে Kafka-তে স্ট্রিম করবে। এটি নির্ভরযোগ্য At-least-once ডেলিভারি নিশ্চিত করে। ডাউনস্ট্রিম কনজিউমারগুলোতে আমরা ইভেন্ট আইডি দিয়ে আইডেমপোটেন্ট লজিক রাখব যাতে ডুপ্লিকেট মেসেজ আসলেও কোনো ভুল না হয়। উচ্চ ট্রাফিকের ক্ষেত্রে আমরা ব্যাচিং ও সমান্তরাল প্রসেসিং দিয়ে প্রতি সেকেন্ডে হাজার হাজার ইভেন্ট অনায়াসে প্রসেস করতে পারব।"

---

## ৭. সচরাচর জিজ্ঞাসিত ফলো-আপ প্রশ্নসমূহ

১. **ইভেন্টগুলোর সুনির্দিষ্ট ক্রম (Ordering) কীভাবে বজায় রাখবেন?**
   - `aggregate_id` (যেমন `order_id`) অনুযায়ী Kafka টপিকে পার্টিশন কী হিসেবে ব্যবহার করা
   - একই অর্ডারের সমস্ত ইভেন্ট একই পার্টিশনে যাবে, ফলে Kafka নিজস্বভাবে তাদের সঠিক ক্রম নিশ্চিত করবে

২. **আউটবক্স ওয়ার্কার যদি কাজ করার সময় ক্র্যাশ করে?**
   - অপ্রসেসড ইভেন্টগুলো আউটবক্স টেবিলেই সুরক্ষিত থাকবে
   - নতুন ওয়ার্কার ওঠার পর সেখান থেকেই আবার প্রসেসিং শুরু করবে (কোনো ডেটা লস হবে না)

৩. **আউটবক্স টেবিলের আকার কি দিন দিন বাড়তেই থাকবে?**
   - সফলভাবে প্রসেস হওয়া ইভেন্টগুলো定期（নিয়মিতভাবে）ক্রন জব দিয়ে মুছে ফেলতে হবে
   - প্রয়োজনে পুরোনো ইভেন্টগুলো অ্যানালিটিক্স বা কোল্ড স্টোরেজে (S3) আর্কাইভ করে রাখা যায়
