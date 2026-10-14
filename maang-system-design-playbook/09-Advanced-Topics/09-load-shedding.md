# লোড শেডিং (Load Shedding)

> **সিস্টেম ওভারলোডেড হলে সক্রিয়ভাবে কিছু রিকোয়েস্ট ড্রপ করে পুরো সিস্টেমকে ক্র্যাশ হওয়া থেকে রক্ষা করা।**

---

## ১. কেন Load Shedding প্রয়োজন?

```mermaid
graph TB
    subgraph "লোড শেডিং ছাড়া (Without Load Shedding)"
        U[ইউজার রিকোয়েস্ট] -->|ক্রমাগত বৃদ্ধি| S[সার্ভার ক্লাস্টার]
        S -->|ক্যাপাসিটি অতিক্রম| C[সম্পূর্ণ ক্র্যাশ]
    end
    
    subgraph "লোড শেডিং সহ (With Load Shedding)"
        U2[ইউজার রিকোয়েস্ট] -->|ক্রমাগত বৃদ্ধি| LS[Load Shedder]
        LS -->|কম-অগ্রাধিকার বাদ| D1[ড্রপ / 429]
        LS -->|কোর অনুমোদন| S2[সার্ভার ক্লাস্টার]
    end
```

**মূল উদ্দেশ্য**:
- কোর ও ক্রিটিক্যাল সার্ভিসগুলোকে সুরক্ষিত রাখা।
- চরম চাপের মধ্যেও আংশিক প্রাপ্যতা (Availability) অক্ষুণ্ণ রাখা।
- সুচারু ও মার্জিত ডিগ্রেডেশন (Graceful Degradation)।

---

## ২. লোড শেডিং কৌশলসমূহ (Strategies)

### ২.১ কিউ দৈর্ঘ্যের ওপর ভিত্তি করে (Queue-Based Shedding)

```python
class QueueBasedShedder:
    def __init__(self, max_queue_size=1000):
        self.queue = asyncio.Queue(maxsize=max_queue_size)
    
    async def process(self, request):
        try:
            self.queue.put_nowait(request)
        except asyncio.QueueFull:
            # কিউ পূর্ণ হয়ে গেলে অতিরিক্ত রিকোয়েস্ট ড্রপ করা
            metrics.increment("load_shed.queue_full")
            raise DroppedError("Queue full - System overloaded")
        
        # রিকোয়েস্ট প্রসেস করা
        return await self.do_process()
```

### ২.২ কনকারেন্সির ওপর ভিত্তি করে (Concurrency-Based Shedding)

```python
class ConcurrencyShedder:
    def __init__(self, max_concurrent=100):
        self.semaphore = asyncio.Semaphore(max_concurrent)
    
    async def process(self, request):
        # সেমাফোর লক খালি আছে কি না চেষ্টা করা
        if not self.semaphore.locked():
            async with self.semaphore:
                return await self.do_process()
        else:
            metrics.increment("load_shed.concurrent_full")
            raise DroppedError("Too many concurrent requests")
```

### ২.৩ অগ্রাধিকার ভিত্তিক শেডিং (Priority-Based Shedding)

```mermaid
graph TB
    Req[ইনকামিং রিকোয়েস্ট] --> P1[অগ্রাধিকার ১: পেমেন্ট]
    Req --> P2[অগ্রাধিকার ২: অর্ডার তৈরি]
    Req --> P3[অগ্রাধিকার ৩: সার্চ কুয়েরি]
    Req --> P4[অগ্রাধিকার ৪: অ্যানালিটিক্স ও লগ]
    
    P4 -->|ড্রপ| D[ড্রপ]
    P3 -->|ড্রপ| D
    P2 -->|অনুমোদন| A[প্রসেসিং]
    P1 -->|অনুমোদন| A
```

```python
class PriorityShedder:
    def __init__(self):
        self.limits = {
            "payment": 1000,   # পেমেন্টে কোনো লিমিট নেই (সর্বোচ্চ অগ্রাধিকার)
            "order": 500,
            "search": 100,
            "analytics": 0      # চরম লোডে সমস্ত অ্যানালিটিক্স রিকোয়েস্ট ড্রপ
        }
        self.counters = {k: 0 for k in self.limits}
    
    def should_accept(self, request) -> bool:
        priority = request.priority
        limit = self.limits.get(priority, 0)
        
        if self.counters[priority] >= limit:
            return False
        
        self.counters[priority] += 1
        return True
```

---

## ৩. বাস্তবায়ন প্যাটার্ন (Implementation Patterns)

### ৩.১ এন্ট্রি লেয়ার লোড শেডিং (API Gateway Level)

```python
# API Gateway স্তর
async def handle_request(request):
    # লোড শেডিং সক্রিয় কি না পরীক্ষা করা
    if not await shedder.should_accept(request):
        return Response(429, "Service temporarily overloaded, please retry shortly")
    
    # প্রসঙ্গ পাস করা
    request.ctx['shedder'] = shedder
    return await next_handler(request)
```

### ৩.২ স্তরভিত্তিক লোড শেডিং (Multi-Tier Shedding)

```mermaid
graph LR
    CDN[Edge CDN] --> WAF[WAF]
    WAF --> LB[Load Balancer]
    LB --> GW[API Gateway]
    GW --> Svc[Microservice]
    
    GW -->|ড্রপ| Svc
    
    style GW fill:#f96
    style Svc fill:#f96
```

| স্তর | নিয়ন্ত্রণ ক্ষেত্র | প্রতিক্রিয়া |
|---|---|---|
| **CDN** | IP / জিওগ্রাফি | 503 অথবা স্ট্যাটিক ফলব্যাক পেজ |
| **WAF** | IP / বটের ধরন | 429 Too Many Requests |
| **API Gateway** | ইউজার টোকেন / রুট | 429 সাথে `Retry-After` হেডার |
| **Microservice** | প্রায়োরিটি টায়ার | ডিগ্রেডেড রেসপন্স (ডিফল্ট ক্যাশড ডেটা) |

---

## ৪. প্রমিথিউস মনিটরিং মেট্রিক্স

```promql
# প্রতি ৫ মিনিটে ড্রপ হওয়া রিকোয়েস্টের হার
rate(load_shed_requests_total[5m])

# বর্তমান সমসাময়িক সক্রিয় রিকোয়েস্ট
current_concurrent_requests

# পেন্ডিং কিউ গভীরতা
queue_depth

# P99 রেসপন্স লেটেন্সি
histogram_quantile(0.99, request_duration_seconds)
```

---

## ৫. ইন্টারভিউ বক্তব্য (Interview Narrative)

> "লোড শেডিং সিস্টেমকে অতিরিক্ত ট্র্যাফিক চাপে সম্পূর্ণ ধ্বংস হওয়া থেকে রক্ষা করে। আমরা API Gateway লেয়ারে অগ্রাধিকার-ভিত্তিক (Priority-Based) লোড শেডিং বাস্তবায়ন করব: পেমেন্ট ও চেকআউট রিকোয়েস্ট পাবে সর্বোচ্চ অগ্রাধিকার, ক্যাটালগ সার্চ পাবে দ্বিতীয় অগ্রাধিকার, আর অ্যানালিটিক্স বা ট্র্যাকিং রিকোয়েস্ট সরাসরি ড্রপ করা হবে।
>
> যখন সিস্টেমের P99 লেটেন্সি বা CPU ব্যবহার থ্রেশহোল্ড অতিক্রম করে, তখন অটোমেটিক শেডার সক্রিয় হয়ে কম গুরুত্বপূর্ণ রিকোয়েস্টে HTTP 429 ফেরত দেয়। এর ফলে সিস্টেম ক্র্যাশ না করে নিরাপদে পিক ট্র্যাফিক পার করতে পারে।"

---

## ৬. সাধারণ প্রশ্নাবলি (FAQ)

### প্রশ্ন: Load Shedding বনাম Rate Limiting-এর মধ্যে পার্থক্য কী?
- **Rate Limiting**: কোনো একক ব্যবহারকারী বা IP যেন সীমার বেশি রিকোয়েস্ট পাঠাতে না পারে তা নিশ্চিত করে (ক্লায়েন্ট কেন্দ্রিক)।
- **Load Shedding**: পুরো সিস্টেম যখন সার্ভার ওভারলোডে ভোগে তখন নিজেকে বাঁচাতে সামগ্রিক ট্র্যাফিক কাটছাঁট করে (সার্ভার কেন্দ্রিক)।

### প্রশ্ন: থ্রেশহোল্ড কীভাবে নির্ধারণ করবেন?
- হিস্টোরিক্যাল স্ট্রেস টেস্টিং এবং বিশৃঙ্খলা পরীক্ষার (Chaos testing) ফলাফলের ভিত্তিতে।
- মেমরি, CPU এবং কিউ ডেপথের রিয়েল-টাইম মেট্রিক্স পর্যবেক্ষণ করে ডাইনামিক অ্যাডাপ্টেশন।
