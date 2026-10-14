# সুচারু ডিগ্রেডেশন (Graceful Degradation)

> **সিস্টেমের কিছু উপাদান বা নন-ক্রিটিক্যাল ফিচার ডাউন হলেও যেন সামগ্রিক সিস্টেম ব্যবহারযোগ্য থাকে।**

---

## ১. গ্রেসফুল ডিগ্রেডেশন কী?

```mermaid
graph TB
    subgraph "পূর্ণ কার্যকারিতা (Full Functionality)"
        F1[ব্যবহারকারী] --> F2[সকল ফিচার সচল]
    end
    
    subgraph "গ্রেসফুল ডিগ্রেডেশন (Graceful Degradation)"
        D1[ব্যবহারকারী] --> D2[কোর ফিচার সচল]
        D1 -->|ডিগ্রেড| D3[সরলীকৃত / ক্যাশড ফিচার]
    end
```

**মূল দর্শন**: সবকিছু চলবে অথবা কিছুই চলবে না—এমন চরম বাইনারি পদ্ধতির বদলে সর্বদা ব্যবসার মূল কোর ফিচারগুলো (যেমন: পেমেন্ট বা লগইন) চালু রাখা।

---

## ২. ডিগ্রেডেশন কৌশলসমূহ (Degradation Strategies)

### ২.১ ফিচার ডিগ্রেডেশন (Feature Degradation)

| ফিচার | স্বাভাবিক সংস্করণ | ডিগ্রেডেড সংস্করণ |
|---|---|---|
| **হোমপেজ রিকমেন্ডেশন** | ভারী জটিল ML পারসোনালাইজেশন | স্ট্যাটিক ট্রেন্ডিং বা সবচেয়ে বিক্রিত আইটেম |
| **সার্চ** | ফুল-টেক্সট লাইভ কুয়েরি | সাম্প্রতিক ক্যাশ করা রেজাল্ট |
| **প্রোডাক্ট কমেন্ট** | রিয়েল-টাইম লাইভ কমেন্ট | রিড-অনলি বা সাময়িক বন্ধ |
| **পেমেন্ট গেটওয়ে** | ক্রেডিট কার্ড ও তাৎক্ষণিক গেটওয়ে | ক্যাশ অন ডেলিভারি (COD) ফলব্যাক |

### ২.২ ডেটা ডিগ্রেডেশন (Data Degradation)

```python
# সম্পূর্ণ ডেটা বনাম ফলব্যাক ডেটা
async def get_user_profile(user_id):
    try:
        # সম্পূর্ণ প্রোফাইল ডেটা আনার চেষ্টা (টাইমআউট ১০০ms)
        profile = await fetch_profile(user_id, timeout=0.1)
        return profile
    except TimeoutError:
        # টাইমআউট হলে ক্যাশ বা জেনেরিক ডিফল্ট ডেটা ফেরত দেওয়া
        return get_default_profile(user_id)
```

### ২.৩ ক্যাশ ডিগ্রেডেশন (Stale-While-Revalidate)

```mermaid
sequenceDiagram
    User->>Cache: ডেটার জন্য রিকোয়েস্ট
    Cache-->>User: ক্যাশ হিট (সরাসরি রিটার্ন)
    
    Cache->>Cache: ক্যাশ মিস
    Cache->>DB: ডেটাবেসে কুয়েরি
    DB-->>Cache: নতুন ডেটা রিটার্ন
    
    alt ডেটাবেস ডাউন বা মারাত্মক স্লো
        Cache-->>User: পুরনো ক্যাশড ডেটা (Stale Cache) রিটার্ন
    end
```

---

## ৩. বাস্তবায়ন পদ্ধতি (Implementation Patterns)

### ৩.১ ফিচার ফ্ল্যাগ দ্বারা ডিগ্রেডেশন (Feature Flags)

```python
# ফিচার ফ্ল্যাগ কন্ট্রোল
if feature_flags.is_enabled("heavy_personalized_recommendation"):
    return await get_ml_recommendations(user_id)
else:
    return get_popular_static_recommendations()  # সাশ্রয়ী ডিগ্রেডেড সংস্করণ
```

### ৩.২ সার্কিট ব্রেকার ফলব্যাক (Circuit Breaker Fallback)

```python
@circuit_breaker(failure_threshold=5, fallback=get_fallback_recommendations)
async def get_recommendations(user_id):
    return await recommendation_service.get(user_id)

async def get_fallback_recommendations(user_id):
    # রিমোট সার্ভিস ডাউন থাকলে লোকাল ক্যাশ বা স্ট্যাটিক ডেটা ফেরত দেওয়া
    return cache.get(f"recommendations:{user_id}") or get_default_trending()
```

### ৩.৩ টাইমআউট ডিগ্রেডেশন (Timeout Degradation)

```python
async def get_product_details(product_id):
    # সমান্তরাল টাস্ক
    tasks = [
        get_product_core_info(product_id),  # কোর ফিচার (৫০ms)
        get_product_reviews(product_id),    # নন-কোর (২০০ms)
        get_related_products(product_id),   # নন-কোর (২০০ms)
    ]
    
    # কোর ফিচার অবশ্যই সফল হতে হবে
    core_info = await tasks[0]
    
    # নন-কোর ফিচারের জন্য কঠোর টাইমআউট (১০০ms)
    reviews = await asyncio.wait_for(tasks[1], timeout=0.1)
    related = await asyncio.wait_for(tasks[2], timeout=0.1)
    
    return {
        "info": core_info,
        "reviews": reviews or [],     # টাইমআউট হলে খালি তালিকা (UI ক্র্যাশ করবে না)
        "related": related or []
    }
```

---

## ৪. ডিগ্রেডেশন সিদ্ধান্ত বৃক্ষ (Decision Tree)

```mermaid
graph TD
    Req[ইনকামিং রিকোয়েস্ট] --> Cache{ক্যাশে আছে?}
    Cache -->|হ্যাঁ| Fresh{ক্যাশ কি টাটকা?}
    Fresh -->|হ্যাঁ| Return[ডেটা রিটার্ন]
    Fresh -->|না| DB{ডেটাবেস সচল?}
    DB -->|হ্যাঁ| Update[ক্যাশ আপডেট ও রিটার্ন]
    DB -->|না| Stale{পুরনো ক্যাশ আছে?}
    Stale -->|হ্যাঁ| ReturnStale[পুরনো ক্যাশ রিটার্ন]
    Stale -->|না| Default[ডিফল্ট ভ্যালু রিটার্ন]
```

---

## ৫. প্রমিথিউস মনিটরিং ও অ্যালার্ট

```yaml
# ডিগ্রেডেশন রেট মনিটরিং
- alert: HighDegradationRate
  expr: |
    rate(degradation_fallback_total[5m]) 
    / rate(requests_total[5m]) > 0.10
  annotations:
    summary: "১০%-এর বেশি ইউজার রিকোয়েস্টে ফলব্যাক ডিগ্রেডেশন চলছে"
```

---

## ৬. ইন্টারভিউ বক্তব্য (Interview Narrative)

> "গ্রেসফুল ডিগ্রেডেশন নিশ্চিত করে যে ব্যাকএন্ডের কিছু মাইক্রোসার্ভিস বা ডেটাবেস ডাউন থাকলেও ব্যবহারকারীরা যেন নির্বিঘ্নে কোর ফিচারগুলো ব্যবহার করতে পারেন।
>
> আমরা স্তরভিত্তিক অগ্রাধিকার নির্ধারণ করি: **পেমেন্ট > কার্ট > প্রোডাক্ট ইনফো > রিকমেন্ডেশন**। কোনো কারণে ML রিকমেন্ডেশন সার্ভিস টাইমআউট হলে ইউজারকে কোনো এরর স্ক্রিন না দেখিয়ে ব্যাকগ্রাউন্ডে প্রি-কম্পিউটেড ট্রেন্ডিং আইটেম দেখানো হয়।
>
> ডেটাবেস সম্পূর্ণ ক্র্যাশ করলেও ক্যাশ লেয়ার স্টেল ডেটা (Stale-While-Revalidate) পরিবেশন করতে থাকবে যাতে সাইট দৃশ্যমান থাকে। এর ফলে ডাউনটাইমের সময়েও ব্যবসা ১০০% বন্ধ না হয়ে ৮০-৯০% রাজস্ব সচল থাকে।"
