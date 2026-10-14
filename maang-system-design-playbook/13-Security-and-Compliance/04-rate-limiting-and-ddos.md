# রেট লিমিটিং এবং DDoS প্রোটেকশন (Rate Limiting and DDoS Protection)

> **সার্ভিসকে অপব্যবহার (Abuse), ব্রুটফোর্স এবং বিশালাকার DDoS সাইবার আক্রমণ থেকে সুরক্ষার কৌশল।**

---

## ১. সাইবার আক্রমণের প্রকারভেদ (Types of Attacks)

```mermaid
graph TB
    Attack[সাইবার আক্রমণ] --> DDoS[DDoS আক্রমণ]
    Attack --> Abuse[API অপব্যবহার ও স্ক্র্যাপিং]
    Attack --> Brute[ক্রেডেনশিয়াল ব্রুটফোর্স]
    
    DDoS --> Volumetric[ভলিউমেট্রিক আক্রমণ]
    DDoS --> Protocol[প্রোটোকল-লেভেল আক্রমণ]
    DDoS --> App[অ্যাপ্লিকেশন লেয়ার আক্রমণ]
    
    Volumetric --> Amplification[DNS/NTP অ্যামপ্লিফিকেশন]
    Protocol --> SYN[TCP SYN Flood]
    App --> HTTP[Layer 7 HTTP Flood]
```

| আক্রমণের ধরন | বৈশিষ্ট্য | প্রধান প্রতিরোধ কৌশল |
|---|---|---|
| **ভলিউমেট্রিক (Volumetric - L3/L4)** | শত শত Gbps ব্যান্ডউইথ ফ্লাড | Anycast CDN, ক্লাউড স্ক্রাবিং সেন্টার (Cloudflare/AWS Shield) |
| **প্রোটোকলভিত্তিক (Protocol)** | সার্ভার কানেকশন টেবিল নিঃশেষ করা | SYN Cookies, কানেকশন টাইমআউট টিউনিং |
| **অ্যাপ্লিকেশন লেয়ার (Layer 7)** | বৈধ ব্রাউজারের ছদ্মবেশে জটিল কুয়েরি কল | ডিস্ট্রিবিউটেড রেট লিমিটিং, WAF, Bot Management |

---

## ২. রেট লিমিটিং অ্যালগরিদমসমূহ (Rate Limiting Algorithms)

### ২.১ টোকেন বাকেট (Token Bucket - সর্বাধিক জনপ্রিয়)

```mermaid
graph TB
    subgraph "Token Bucket Mechanism"
        Bucket[টোকেন বাকেট] -->|প্রতি রিকোয়েস্টে ১টি টোকেন| Req[রিকোয়েস্ট প্রসেস]
        Refill[রিফিল ওয়ার্কার] -->|নির্দিষ্ট হারে টোকেন যোগ| Bucket
    end
    
    Refill -->|নিয়মিত রিফিল রেট| R[Rate: ১০০ টোকেন/সেকেন্ড]
```

**প্রধান বৈশিষ্ট্য**:
- আকস্মিক স্বল্প ট্র্যাফিক বার্স্ট (Burst) অনুমোদন করে
- স্মুথ ও স্থিতিশীল ট্র্যাফিক আউটপুট নিশ্চিত করে
- মেমোরি ও গণনার দিক থেকে অত্যন্ত হালকা

```python
import time

class TokenBucket:
    def __init__(self, rate: float, capacity: float):
        self.rate = rate          # প্রতি সেকেন্ডে যোগ হওয়া টোকেন সংখ্যা
        self.capacity = capacity  # বাকেটের সর্বোচ্চ ধারণক্ষমতা
        self.tokens = capacity
        self.last_update = time.time()
    
    def allow_request(self) -> bool:
        now = time.time()
        # সময় অতিবাহিত হওয়ার সাথে সাথে টোকেন রিফিল করুন
        elapsed = now - self.last_update
        self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
        self.last_update = now
        
        if self.tokens >= 1:
            self.tokens -= 1
            return True  # রিকোয়েস্ট অনুমোদিত
        return False     # রেট লিমিট অতিক্রান্ত (429 Too Many Requests)
```

### ২.২ স্লাইডিং উইন্ডো লগ / কাউন্টার (Sliding Window)

```mermaid
graph LR
    W1[উইন্ডো ১ মিনিট] --> W2[উইন্ডো ১ মিনিট]
    W2 --> W3[উইন্ডো ১ মিনিট]
    
    W1 --> R1[৫০ রিকোয়েস্ট]
    W2 --> R2[৫০ রিকোয়েস্ট]
    W3 --> R3[৫০ রিকোয়েস্ট]
    
    R1 -->|স্লাইডিং উইন্ডো ক্যালকুলেশন| Limit[লিমিট: ১০০/মিনিট]
```

**প্রধান বৈশিষ্ট্য**:
- ফিক্সড উইন্ডোর মতো বাউন্ডারি বা সীমানায় দ্বিগুণ ট্র্যাফিক লিক হতে দেয় না
- অতি নিখুঁত ট্র্যাফিক নিয়ন্ত্রণ নিশ্চিত করে

### ২.৩ লিকি বাকেট (Leaky Bucket)

```mermaid
graph TB
    In[ইনকামিং রিকোয়েস্ট] -->|জমা হয়| Bucket[ফিক্সড-সাইজ বাকেট]
    Bucket -->|স্থির গতিতে লিক/ডিসপ্যাচ| Out[প্রসেসিং ইঞ্জিন]
    Bucket -->|উচে পড়লে| Reject[ড্রপ / 429 Reject]
```

---

## ৩. ডিস্ট্রিবিউটেড রেট লিমিটিং (Distributed Rate Limiting)

### ৩.১ Redis + Lua স্ক্রিপ্ট (পারমাণবিক ও রেস-কন্ডিশন মুক্ত)

```lua
-- Redis-এ পারমাণবিক রেট লিমিটিং স্ক্রিপ্ট
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])

local current = redis.call('INCR', key)
if current == 1 then
    redis.call('EXPIRE', key, window)
end

if current > limit then
    return 0 -- রেট লিমিট অতিক্রান্ত
else
    return 1 -- রিকোয়েস্ট অনুমোদন
end
```

### ৩.২ মাল্টি-টায়ার্ড ডিফেন্স-ইন-ডেপথ (Layered Defense)

```mermaid
graph TB
    User[ইন্টারনেট ক্লায়েন্ট] --> CDN[১. CDN Edge Layer]
    CDN -->|IP-বেসড স্ক্রিনিং| WAF[২. WAF Rules]
    WAF -->|টোকেন ও সিক্রেট কি| API[৩. API Gateway]
    API -->|ইউজার আইডি ও মেথড| Svc[৪. Internal Microservices]
    
    CDN -->|ক্যাশড রেসপন্স| Cache[(Redis Cluster)]
    WAF -->|গ্লোবাল ব্লকলিস্ট| Cache
    API -->|স্লাইডিং কাউন্টার| Cache
```

| লেয়ার | লিমিটিং মেট্রিক | আদর্শ থ্রেশহোল্ড |
|---|---|---|
| **CDN (Cloudflare)** | Client IP | ১,০০০ QPS |
| **WAF** | IP + Geolocation | ৫০০ QPS |
| **API Gateway** | User ID / Bearer Token | ১০০ QPS |
| **Microservice** | Tenant ID / API Method | ৫০ QPS |

---

## ৪. DDoS প্রটেকশন আর্কিটেকচার (DDoS Protection)

### ৪.১ ট্র্যাফিক ফিল্টারিং লেয়ার

```mermaid
graph TB
    Attack[আক্রমণকারী ট্র্যাফিক] --> Layer1[১. টিয়ার-১ ISP BGP অ্যানাউন্সমেন্ট]
    Layer1 --> Layer2[২. Anycast CDN এজ নেটওয়ার্ক]
    Layer2 --> Layer3[৩. ক্লাউড স্ক্রাবিং ফিল্টার]
    Layer3 --> Layer4[৪. WAF & অ্যাপ্লিকেশন রেট লিমিট]
    Layer4 --> Clean[বিশুদ্ধ গ্রাহক ট্র্যাফিক]
```

### ৪.২ শীর্ষ ক্লাউড DDoS মিটিগেশন প্ল্যাটফর্মসমূহ

| প্রোভাইডার | সার্ভিস | ডিফেন্স ক্যাপাসিটি |
|---|---|---|
| **Cloudflare** | Magic Transit / DDoS Protection | ১৯০+ Tbps গ্লোবাল নেটওয়ার্ক |
| **AWS** | AWS Shield Advanced | Layer 3, 4 ও 7 পূর্ণাঙ্গ অটো মিটিগেশন |
| **Google Cloud** | Cloud Armor | গ্লোবাল লোড ব্যালেন্সার সমন্বিত |
| **Akamai** | Prolexic Routed | পেটাবাইট-স্কেল স্ক্রাবিং সেন্টার |

### ৪.৩ কনফিগারেশন রুলস উদাহরণ

```yaml
# Cloudflare Page Rules & WAF
- url: "api.example.com/v1/auth/login"
  rate_limit:
    requests: 5
    seconds: 60
    action: "challenge" # Captcha চ্যালেঞ্জ থ্রো করুন
    response_code: 429
    
# রেসপন্স হেডার্স
headers:
  X-RateLimit-Limit: "100"
  X-RateLimit-Remaining: "42"
  X-RateLimit-Reset: "1672531200"
```

---

## ৫. ইনসিডেন্টের সময় জরুরি প্রতিক্রিয়া (Incident Playbook)

### ৫.১ পর্যায়ক্রমিক অ্যাকশন

```
ধাপ ১: তাৎক্ষণিক শনাক্তকরণ (০-৫ মিনিট)
- ইনগ্রেস ব্যান্ডউইথ বা 429/503 এরর স্পাইক অ্যালার্ট
- ক্লাউড DDoS সেন্টারে আন্ডার-অ্যাটাক মোড অন

ধাপ ২: ট্র্যাফিক স্ক্রাবিং ও ফিল্টারিং (৫-১৫ মিনিট)
- আক্রমণকারী ASN বা চিহ্নিত বোটনেট IP রেঞ্জ ড্রপ
- লগইন ও পেমেন্ট এন্ডপয়েন্টে চ্যালেঞ্জ (hCaptcha / Turnstile) সক্রিয়করণ

ধাপ ৩: সার্ভিস স্বাভাবিকীকরণ ও পোস্ট-অ্যাটাক (৩০+ মিনিট)
- বৈধ ইউজারদের ফলস-পজিটিভ রেট রিভিউ
- রেট লিমিট পলিসি ফাইন-টিউনিং
```

### ৫.২ পাইথনে অ্যাটাক হ্যান্ডলার অটোমেশন

```python
async def handle_traffic_surge(incoming_qps: int, source_ip: str):
    if incoming_qps > 10000:  # ১০K+ QPS এর তীব্র আক্রমণ
        # ক্লাউড WAF-এ আইপি অবিলম্বে ব্লক করুন
        await cloudflare_waf.block_ip(source_ip, duration_seconds=3600)
        # ইন্টারনাল রেট লিমিটিং সর্বোচ্চ কঠোর মোডে নিন
        await enable_aggressive_throttling()
    elif incoming_qps > 1000:
        # ক্লায়েন্টকে জাভাস্ক্রিপ্ট চ্যালেঞ্জ বা ক্যাপচা দিন
        await cloudflare_waf.challenge_ip(source_ip)
```

---

## ৬. ইন্টারভিউ প্রশ্নোত্তর (Interview Questions)

### Q: রেট লিমিটিং আর্কিটেকচারে কোথায় বসানো উচিত?
**A**:
- **একাধিক স্তরে (Defense-in-Depth)**:
  ১. **এজ / CDN**: ভলিউমেট্রিক এবং আইপি ভিত্তিক স্ক্র্যাপিং আটকাতে।
  ২. **API Gateway**: অথেনটিকেটেড ইউজার ও সাবস্ক্রিপশন টায়ার (Free vs Pro) ভিত্তিক সীমাবদ্ধতা প্রয়োগে।
  ৩. **সার্ভিস লেয়ার**: ডেটাবেসের ভারী কুয়েরি বা ব্যয়বহুল AI মডেল ইনফারেন্স রক্ষা করতে।

### Q: ফলস-পজিটিভে সাধারণ ব্যবহারকারী যাতে আটকে না যায় তা কীভাবে নিশ্চিত করবেন?
**A**:
- শুধুমাত্র IP ভিত্তিক লিমিট না করে **User ID + IP** কম্বিনেশন ব্যবহার করা (NAT বা শেয়ার্ড অফিসের আইপি সমস্যা এড়াতে)।
- সরাসরি ব্লক করার আগে সফট রেসপন্স (HTTP 429 সহ `Retry-After` হেডার) বা ক্যাপচা চ্যালেঞ্জ প্রদর্শন করা।
- বিশ্বস্ত পার্টনার ও মোবাইল অ্যাপ ক্লায়েন্টের জন্য ডেডিকেটেড হোয়াইটলিস্ট ও API কি তৈরি রাখা।

---

## ৭. ইন্টারভিউ ন্যারেটিভ (Interview Narrative)

> "আমাদের সিস্টেমে আক্রমণ প্রতিহত করতে আমরা একটি মাল্টি-লেয়ার ডিফেন্স-ইন-ডেপথ কৌশল গ্রহণ করব। একেবারে ফ্রন্ট-লাইনে Anycast CDN এবং Cloudflare/AWS Shield ভলিউমেট্রিক এবং প্রোটোকল স্তরের (L3/L4) DDoS ট্র্যাফিক শোষণ করবে। অ্যাপ্লিকেশন লেয়ারে (L7), API Gateway-তে Redis ক্লাস্টার সমন্বিত ডিস্ট্রিবিউটেড টোকেন বাকেট অ্যালগরিদম বাস্তবায়ন করব। ট্র্যাফিক চার স্তরে ফিল্টার হবে: CDN-এ IP প্রতি ১০০০ QPS, WAF-এ ৫০০ QPS, গেটওয়েতে ইউজার টোকেন প্রতি ১০০ QPS এবং সার্ভিস লেভেলে ৫০ QPS। প্রতিটি রেট-লিমিটেড রেসপন্সে `X-RateLimit-Remaining` এবং `Retry-After` হেডার ফেরত দেওয়া হবে। কোনো আক্রমণ ঘটলে স্ক্রাবিং সেন্টার স্বয়ংক্রিয়ভাবে দূষিত ট্র্যাফিক পৃথক করবে যাতে শত গিগাবিট আক্রমণের মুখেও আসল ব্যবহারকারীদের জন্য প্ল্যাটফর্ম সার্বক্ষণিক সচল থাকে।"
