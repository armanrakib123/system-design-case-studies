# বাল্কহেড প্যাটার্ন (Bulkhead Pattern)

> **ব্যর্থতাকে নির্দিষ্ট গণ্ডিতে সীমাবদ্ধ রেখে পুরো সিস্টেমের পতন রোধ করা (জাহাজের ওয়াটারটাইট কম্পার্টমেন্টের মতো)।**

---

## ১. সমস্যা (The Problem)

```mermaid
graph TB
    Client --> PoolA[Pool A: Critical]
    Client --> PoolB[Pool B: Analytics]
    PoolA --> S1[Service]
    PoolB --> S1
    style S1 fill:#f96
```

একটিমাত্র ধীরগতির বা ক্র্যাশ হওয়া সার্ভিস সিস্টেমের সমস্ত কানেকশন ও থ্রেড গ্রাস করে ফেলে, ফলে সম্পূর্ণ সিস্টেম অচল হয়ে যায়।

---

## ২. সমাধান: বাল্কহেড প্যাটার্ন (The Bulkhead Solution)

```mermaid
graph TB
    Client --> P1[Pool A: 10 connections]
    Client --> P2[Pool B: 100 connections]
    Client --> P3[Pool C: 5 connections]
    P1 --> S1[Critical Service]
    P2 --> S2[Analytics Service]
    P3 --> S3[External API]
```

**আলাদা করার স্তরসমূহ (Isolation Levels)**:
- **কানেকশন পুল (Connection Pool)**: প্রতি সার্ভিসের জন্য আলাদা ডেটাবেস/নেটওয়ার্ক কানেকশন পুল
- **থ্রেড পুল (Thread Pool)**: প্রতি সার্ভিসের জন্য আলাদা থ্রেড পুল বরাদ্দ রাখা
- **প্রসেস লেভেল (Process)**: স্বতন্ত্র অপারেটিং সিস্টেম প্রসেসে চালানো
- **রিজিয়ন লেভেল (Region)**: ভৌগোলিকভাবে আলাদা ডেটাসেন্টারে সম্পূর্ণ স্বাধীন ডিপ্লয়মেন্ট

---

## ৩. ইমপ্লিমেন্টেশন ও কোড উদাহরণ

### কানেকশন পুল বাল্কহেড (Python)

```python
# প্রতিটি সার্ভিসের জন্য আলাদা কানেকশন পুল
user_pool = ConnectionPool(max_connections=10)
order_pool = ConnectionPool(max_connections=50)
analytics_pool = ConnectionPool(max_connections=100)

async def get_user(user_id):
    async with user_pool.connection() as conn:
        return await conn.query("SELECT * FROM users...")

async def get_orders(order_id):
    async with order_pool.connection() as conn:
        return await conn.query("SELECT * FROM orders...")
```

### থ্রেড পুল বাল্কহেড (Java - Resilience4j)

```java
// জাভাতে Resilience4j দিয়ে থ্রেড পুল আলাদা করা
@Bulkhead(value = "userService", fallingBack = "fallback")
public User getUser(String id) {
    return userClient.get(id);
}

@Bulkhead(value = "orderService", fallingBack = "fallback")
public Order getOrder(String id) {
    return orderClient.get(id);
}
```

---

## ৪. সার্কিট ব্রেকারের সাথে তুলনা

| বিষয় | বাল্কহেড (Bulkhead) | সার্কিট ব্রেকার (Circuit Breaker) |
|--------|----------|-----------------|
| **মূল উদ্দেশ্য** | রিসোর্স আলাদা করে বিচ্ছিন্ন রাখা | ব্যর্থ সার্ভিসে কল পাঠানো বন্ধ করা |
| **ট্রিগার** | আগেই রিসোর্স কোটা নির্ধারণ করা | ব্যর্থতার নির্দিষ্ট হার পার হলে |
| **ব্যর্থতার রূপ** | একটি পুল পূর্ণ হলেও অন্যটি সচল থাকে | সব কল সাথে সাথে ফেইল-ফাস্ট হয় |
| **একসাথে ব্যবহার** | হ্যাঁ - দুটোই একসাথে ব্যবহার করা সেরা চর্চা | হ্যাঁ - দুটোই একসাথে ব্যবহার করা সেরা চর্চা |

---

## ৫. ডিজাইন প্যাটার্নসমূহ (Design Patterns)

### থ্রেড পুল আইসোলেশন (Thread Pool Isolation)

```mermaid
graph TB
    subgraph "Request Thread"
        RT[Main Thread]
    end
    subgraph "Bulkhead Pools"
        TP1[User Pool: 5 threads]
        TP2[Order Pool: 10 threads]
        TP3[Payment Pool: 3 threads]
    end
    RT --> TP1
    RT --> TP2
    RT --> TP3
```

### প্রসেস আইসোলেশন (Process Isolation)

```mermaid
graph TB
    Client --> LB[Load Balancer]
    LB --> P1[Process 1: Users]
    LB --> P2[Process 2: Orders]
    LB --> P3[Process 3: Payments]
    P1 --> DB1[(User DB)]
    P2 --> DB2[(Order DB)]
    P3 --> DB3[(Payment DB)]
```

---

## ৬. ইন্টারভিউতে যেভাবে তুলে ধরবেন

> "বাল্কহেড প্যাটার্ন সিস্টেমের রিসোর্সগুলোকে এমনভাবে আলাদা রাখে যাতে একটি ব্যর্থ সার্ভিস পুরো অ্যাপ্লিকেশনের সমস্ত মেমোরি বা থ্রেড গ্রাস করতে না পারে। যেমন: আমরা ক্রিটিক্যাল পেমেন্ট সার্ভিসের জন্য ১০টি নিবেদিত কানেকশন এবং কম গুরুত্বপূর্ণ অ্যানালিটিক্সের জন্য আলাদা ৫০টি কানেকশন পুল রাখব। অ্যানালিটিক্স সার্ভিসে হঠাৎ সমস্যা তৈরি হলেও তা শুধুমাত্র তার নিজস্ব ৫০টি কানেকশনেই সীমাবদ্ধ থাকবে এবং পেমেন্ট সার্ভিসের কোনো ক্ষতি করতে পারবে না। সার্কিট ব্রেকার ও বাল্কহেড একসাথে ব্যবহার করলে আমরা নিখুঁত ডিফেন্স-ইন-ডেপথ (Defense in Depth) নিরাপত্তা পাই।"

---

## ৭. সচরাচর জিজ্ঞাসিত ফলো-আপ প্রশ্নসমূহ

১. **পুল সাইজ কীভাবে নির্ধারণ করবেন?**
   - লোড টেস্টিংয়ের মাধ্যমে সর্বোচ্চ কাজের চাপ পরিমাপ করে
   - সবচেয়ে গুরুত্বপূর্ণ ও অর্থকরী পাথের জন্য সবসময় সংরক্ষিত ক্যাপাসিটি বরাদ্দ রেখে
   - পুলের স্যাচুরেশন মেট্রিক্স সার্বক্ষণিক পর্যবেক্ষণ করে

২. **বাল্কহেডের বাড়তি খরচ বা ট্রেড-অফ কী?**
   - সামগ্রিকভাবে কিছুটা বেশি রিসোর্স (মেমোরি ও থ্রেড) দরকার হয়
   - কোনো কোনো পুল অলস বসে থাকতে পারে (Underutilization)
   - একাধিক পুল তদারক করার পরিচালনগত জটিলতা
