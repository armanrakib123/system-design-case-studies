# ডিস্ট্রিবিউটেড সিস্টেমে Split-Brain (Split-Brain in Distributed Systems)

> **নেটওয়ার্ক পার্টিশনের কারণে মাল্টিপল লিডার তৈরি হওয়া এবং কনফ্লিক্টের সমস্যা।**

---

## ১. Split-Brain কী?

```mermaid
graph TB
    subgraph "Network Partition"
        subgraph "Region A"
            S1[Server 1] --> DB1[(DB A)]
        end
        
        subgraph "Region B"
            S2[Server 2] --> DB2[(DB B)]
        end
        
        S1 -.->|নেটওয়ার্ক বিচ্ছিন্ন| S2
    end
    
    C1[Client] --> S1
    C2[Client] --> S2
    
    DB1 -->|দ্বন্দ্ব / কনফ্লিক্ট| Conflict[ডেটা কনফ্লিক্ট]
```

**সমস্যা**: নেটওয়ার্ক বিচ্ছিন্নতার ফলে দুটি পার্টিশনই নিজেদের প্রাইমারি/মাস্টার নোড মনে করে এবং স্বাধীনভাবে রাইট (Write) গ্রহণ করে, যার ফলে মারাত্মক ডেটা অসঙ্গতি (Data Inconsistency) তৈরি হয়।

---

## ২. Split-Brain সিনারিওসমূহ

### ২.১ প্রাইমারি-স্ট্যান্ডবাই ফেইলওভার (Primary-Standby Failover)

```mermaid
sequenceDiagram
    Server1->>Server1: I am primary
    
    Note over Server1,Server2: Network partition
    
    Server2->>Server2: Server1 not responding
    Server2->>Server2: I am primary
    
    Note over Server1,Server2: দুটি প্রাইমারি নোড সক্রিয়!
```

### ২.২ ডিস্ট্রিবিউটেড লক (Distributed Lock)

```
পার্টিশন A: লক অর্জন করেছে Lock-1
পার্টিশন B: লক অর্জন করেছে Lock-1 (ভেবে নিয়েছে A ক্র্যাশ করেছে)

উভয় পার্টিশনই একই সাথে রিসোর্সে মিউটেশন/অপারেশন চালাচ্ছে!
```

---

## ৩. সমাধানসমূহ (Solutions)

### ৩.১ মেজরিটি কোরাম (Majority Quorum)

```yaml
# Raft / কোরাম মেকানিজম
- ৩ নোডের ক্লাস্টার
- প্রাইমারি/লিডার হতে কমপক্ষে ২/৩ মেজরিটি ভোট প্রয়োজন
- নেটওয়ার্ক পার্টিশন ঘটলে কেবল মেজরিটি সাইডই কার্যকর থাকবে
- মাইনরিটি সাইড স্বয়ংক্রিয়ভাবে follower-এ ডিমোট হয়ে যাবে
```

### ৩.২ লিজ মেকানিজম (Lease Mechanism)

```python
# ডিস্ট্রিবিউটেড লক + লিজ (Lease)
lock = etcd.lock("resource-1")
if lock.acquire(lease=10):  # ১০ সেকেন্ডের লিজ
    try:
        # প্রসেসিং লজিক
        pass
    finally:
        lock.release()

# যদি প্রসেসিং ১০ সেকেন্ড অতিক্রম করে, লক স্বয়ংক্রিয়ভাবে এক্সপায়ার হবে
# অন্য নোড নিরাপদে এটি অর্জন করতে পারে (Fencing Token সহ ব্যবহার বাঞ্ছনীয়)
```

### ৩.৩ আইসোলেশন ও অ্যাক্টিভ-প্যাসিভ স্ট্র্যাটেজি (Isolation Mechanism)

```yaml
# রিসোর্স আইসোলেশন
- কেবল একটি ডেডিকেটেড রিজিয়ন রাইট গ্রহণ করতে পারে
- অন্যান্য সব রিজিয়ন স্ট্রিক্টলি রিড-অনলি (Read-Only)
- একে "Primary Region" আর্কিটেকচার বলা হয়
```

### ৩.৪ হেলথ ও নেটওয়ার্ক চেকপয়েন্ট (Checkpoints)

```mermaid
graph TB
    Check[হেলথ চেক] --> P1{Primary?}
    P1 -->|Yes| Continue[চালিয়ে যান]
    P1 -->|No| Fallback[ফলব্যাক / রিড-অনলি]
    
    Check --> P2{Network OK?}
    P2 -->|No| Fallback
```

---

## ৪. CRDT সমাধান (CRDT Solutions)

### CRDT কী?

```
CRDT = Conflict-free Replicated Data Type

মার্জিং অর্ডার যাই হোক না কেন, ফলাফল সব সময় অবধারিতভাবে অভিন্ন এবং সঙ্গতিপূর্ণ (Consistent) হবে!
```

### উদাহরণ: কাউন্টার (Counter)

```python
# G-Counter (Grow-Only Counter, কেবল ইনক্রিমেন্ট হতে পারে)
class GCounter:
    def __init__(self):
        self.counts = {}
    
    def increment(self, node_id):
        self.counts[node_id] = self.counts.get(node_id, 0) + 1
    
    def value(self):
        return sum(self.counts.values())
    
    def merge(self, other):
        for node_id, count in other.counts.items():
            self.counts[node_id] = max(
                self.counts.get(node_id, 0), 
                count
            )
```

---

## ৫. ইন্টারভিউ প্রশ্নোত্তর (Interview Questions)

### Q: Split-Brain কীভাবে শনাক্ত করবেন?
**A**:
- হার্টবিট টাইমআউট ডিটেকশন (Heartbeat timeout detection)
- মেজরিটি কোরাম ভোটিং ব্যর্থতা
- সিস্টেম মেট্রিক্সে সক্রিয় প্রাইমারি নোডের সংখ্যা মনিটরিং (>1 হলে অ্যালার্ট)

### Q: Split-Brain ঘটে যাওয়ার পর ডেটা কীভাবে রিকভার করবেন?
**A**:
- LWW (Last-Write-Wins) অ্যালগরিদম ব্যবহার করে (টাইমস্ট্যাম্প ভেক্টর সহ)
- ম্যানুয়াল রিকনসিলিয়েশন ও মার্জ
- CRDT-ভিত্তিক স্বয়ংক্রিয় ও ম্যাথমেটিক্যাল মার্জ

---

## ৬. ইন্টারভিউ ন্যারেটিভ (Interview Narrative)

> "Split-brain ডিস্ট্রিবিউটেড সিস্টেমের একটি ক্লাসিক ও মারাত্মক সমস্যা। আমরা এটি মেজরিটি কোরামের মাধ্যমে সমাধান করি: Raft বা Paxos প্রোটোকলে লিডার নির্বাচিত হতে অর্ধেকের বেশি নোডের সম্মতির প্রয়োজন হয়, ফলে নেটওয়ার্ক পার্টিশন হলেও কেবল মেজরিটি সাইডই লিডার ধরে রাখতে পারে। ডেটা কনফ্লিক্ট নিরসনে Last-Writer-Wins অথবা CRDT ডেটাস্ট্রাকচার ব্যবহার করা হয়। ক্রস-রিজিয়ন রাইটের ক্ষেত্রে আমরা প্রাইমারি-রিজিয়ন প্যাটার্ন অনুসরণ করি—যেখানে কেবল প্রাইমারি রিজিয়ন রাইট নেয় এবং বাকিরা রিড-অনলি থাকে। মাইনরিটি পার্টিশন অবিলম্বে নিজেকে রিড-অনলিতে ডিমোট করে পুনরায় ক্লাস্টারে সংযুক্ত হওয়ার চেষ্টা করে।"

---

## ৭. সেরা অনুশীলনসমূহ (Best Practices)

| পদ্ধতি | উপযুক্ত ব্যবহারের ক্ষেত্র | জটিলতা |
|---|---|---|
| **Majority Quorum** | স্ট্রং কনসিস্টেন্সি প্রয়োজন হলে | মাঝারি |
| **Lease & Fencing** | ডিস্ট্রিবিউটেড লক সার্ভিস | কম |
| **CRDT** | কাউন্টার, সেট, কোলাবোরেティブ ডকুমেন্টস | মাঝারি |
| **Isolation / Active-Passive** | ডেটাবেস প্রাইমারি-স্ট্যান্ডবাই ফেইলওভার | কম |
