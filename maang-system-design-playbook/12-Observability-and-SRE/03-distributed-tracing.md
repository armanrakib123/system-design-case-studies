# ডিস্ট্রিবিউটেড ট্রেসিং (Distributed Tracing)

> **ডিস্ট্রিবিউটেড মাইক্রোসার্ভিস আর্কিটেকচারে প্রতিটি রিকোয়েস্টের শুরু থেকে শেষ পর্যন্ত পূর্ণাঙ্গ গতিপথ ট্র্যাক করার কৌশল।**

---

## ১. ডিস্ট্রিবিউটেড ট্রেসিং কী? (What is Distributed Tracing?)

```mermaid
sequenceDiagram
    participant Client
    participant API as API Gateway
    participant Auth as Auth Service
    participant Order as Order Service
    participant DB as Database
    
    Client->>API: GET /orders/123
    API->>Auth: Validate token
    Auth-->>API: OK
    API->>Order: Fetch order
    Order->>DB: SELECT * FROM orders
    DB-->>Order: Order data
    Order-->>API: Order response
    API-->>Client: Order JSON
```

**সমস্যা**: একটি ক্লায়েন্ট রিকোয়েস্ট ১০টির বেশি স্বতন্ত্র মাইক্রোসার্ভিসের মধ্য দিয়ে যাতায়াত করে। যদি পুরো রিকোয়েস্ট ৩ সেকেন্ড সময় নেয়, তবে ঠিক কোন সার্ভিসে বা কোন ডেটাবেস কলে কত সময় নষ্ট হয়েছে তা কীভাবে শনাক্ত করবেন?

**সমাধান**: ডিস্ট্রিবিউটেড ট্রেসিং (Distributed Tracing)।

---

## ২. মূল ধারণাসমূহ (Core Concepts)

### ২.১ ট্রেস এবং স্প্যান (Trace & Span)

```
Trace: একটি সম্পূর্ণ ক্লায়েন্ট রিকোয়েস্টের এন্ড-টু-এন্ড লাইফসাইকেল
Span:  নির্দিষ্ট কোনো একটি সার্ভিস বা ইন্টারনাল অপারেশনের একক টাইমড ব্লক

┌─────────────────────────────────────────────────────┐
│ Trace: abc123                                       │
│  ├─ Span: api-gateway (10ms)                        │
│  │   ├─ Span: auth-service (2ms)                   │
│  │   └─ Span: order-service (8ms)                  │
│  │       └─ Span: database (5ms)                    │
│  └─ Span: response-transform (1ms)                 │
└─────────────────────────────────────────────────────┘
```

### ২.২ ট্রেস কনটেক্সট প্রপাগেশন (Trace Context - W3C Standard)

```http
# HTTP Request Header
traceparent: 00-0af7651916cd43dd8448eb211c80319-cb5e6a4f5a7dd123-01

# হেডার ফিল্ড ডিকনস্ট্রাকশন:
# version: 00 (W3C standard)
# trace-id: 0af7651916cd43dd8448eb211c80319 (পুরো রিকোয়েস্টের জন্য ইউনিক)
# parent-id: cb5e6a4f5a7dd123 (সংশ্লিষ্ট প্যারেন্ট স্প্যান আইডি)
# trace-flags: 01 (স্যাম্পল করা হয়েছে কি না: 01 মানে হ্যাঁ)
```

---

## ৩. ট্রেসিং সিস্টেম আর্কিটেকচার (Tracing Architecture)

```mermaid
graph TB
    App[অ্যাপ্লিকেশন সার্ভিস] -->|ট্রেস আইডি ইনজেক্ট| Inst[OpenTelemetry SDK]
    Inst -->|অ্যাসিঙ্ক ব্যাচ এক্সপোর্ট| Collector[OpenTelemetry Collector]
    Collector -->|বাফার| Kafka[Kafka Broker]
    Kafka -->|কনজিউম| Processor[ট্রেস প্রসেসর ও স্যাম্পলার]
    Processor -->|স্টোরেজ| DB[(Jaeger / Tempo / Zipkin)]
    DB -->|কোয়েরি ও ভিউ| UI[Tracing Web UI / Grafana]
```

---

## ৪. বাস্তবায়ন পদ্ধতিসমূহ (Implementation Methods)

### ৪.১ অ্যাপ্লিকেশন কোড ইনস্ট্রুমেন্টেশন (OpenTelemetry Python)

```python
from opentelemetry import trace
from opentelemetry.exporter.jaeger import JaegerExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# ট্রেসার প্রোভাইডার সেটআপ
provider = TracerProvider()
processor = BatchSpanProcessor(JaegerExporter(
    agent_host_name="jaeger-collector",
    agent_port=6831,
))
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)

# ট্রেসার ইনস্ট্যান্স তৈরি
tracer = trace.get_tracer(__name__)

def get_order(order_id):
    # নতুন স্প্যান তৈরি ও শুরু
    with tracer.start_as_current_span("get_order") as span:
        span.set_attribute("order_id", order_id)
        
        # বিজনেস ও ডেটাবেস লজিক
        order = db.query(order_id)
        
        return order
```

### ৪.২ সার্ভিস মেশ ভিত্তিক স্বয়ংক্রিয় ট্রেসিং (Istio / Envoy Service Mesh)

```yaml
# কোনো কোড পরিবর্তন ছাড়াই সমস্ত ইনবাউন্ড ও আউটবাউন্ড ট্র্যাফিকের অটো ট্রেসিং
apiVersion: networking.istio.io/v1beta1
kind: Telemetry
metadata:
  name: tracing-default
spec:
  tracing:
  - providers:
    - name: jaeger
    randomSamplingPercentage: 10.0 # ১০% রিকোয়েস্ট অটো স্যাম্পলিং
```

---

## ৫. স্যাম্পলিং স্ট্র্যাটেজি (Sampling Strategies)

| স্ট্র্যাটেজি (Strategy) | স্যাম্পলিং হার | ব্যবহারের উদ্দেশ্য ও সুবিধা |
|---|---|---|
| **Head Sampling** | ১-১০% | রিকোয়েস্টের শুরুতে র‍্যান্ডম স্যাম্পল করা (কম ওভারহেড) |
| **Tail Sampling** | ডায়নামিক | পুরো রিকোয়েস্ট শেষ হওয়ার পর স্লো (> ৫০০ms) বা এরর দেখে ১০০% রাখা |
| **Error Sampling** | ১০০% | যেকোনো এরর ঘটলে সেই ট্রেস বাধ্যতামূলকভাবে সংরক্ষণ করা |
| **Adaptive Sampling** | স্বয়ংক্রিয় | সিস্টেম লোডের ওপর ভিত্তি করে স্যাম্পল রেট ব্যালেন্স করা |

```python
# ফেইল্ড ও এরর রিকোয়েস্টের জন্য বাধ্যতামূলক স্যাম্পলিং লজিক
def should_sample(span):
    if span.status_code == "ERROR" or span.duration_ms > 500:
        return True  # ক্র্যাশ বা টেল লেটেন্সি হলে ১০০% রাখুন
    return random.random() < 0.05  # সাধারণ রিকোয়েস্টে ৫% রাখুন
```

---

## ৬. জনপ্রিয় ডিস্ট্রিবিউটেড ট্রেসিং টুলস (Popular Tools)

| টুল (Tool) | ধরন | মূল বৈশিষ্ট্য |
|---|---|---|
| **Jaeger** | ওপেন সোর্স (CNCF) | Uber উদ্ভাবিত, অত্যন্ত জনপ্রিয় ও পূর্ণাঙ্গ ওপেন সোর্স ট্রেসিং |
| **Zipkin** | ওপেন সোর্স | Twitter উদ্ভাবিত, হালকা ও দ্রুত সেটআপ |
| **Grafana Tempo** | ওপেন সোর্স | অবজেক্ট স্টোরেজ (S3) ভিত্তিক সাশ্রয়ী হাই-স্কেল ট্রেসিং |
| **DataDog APM** | কমার্শিয়াল SaaS | অটোমেটেড ট্রেসিং, লগ ও মেট্রিক্স ইন্টিগ্রেশন |
| **AWS X-Ray / GCP Trace** | ক্লাউড নেটিভ | সংশ্লিষ্ট ক্লাউড সার্ভিসের সাথে গভীর ইন্টিগ্রেশন |

---

## ৭. ইন্টারভিউ প্রশ্নোত্তর (Interview Questions)

### Q: বিলিয়ন বিলিয়ন রিকোয়েস্টের মাঝে Trace ID কীভাবে গ্লোবালি ইউনিক রাখা হয়?
**A**:
- ১২৮-বিট সিউডো-র‍্যান্ডম জেনারেশন (W3C standard), যাতে দুটি ভিন্ন সার্ভারে একই আইডি তৈরি হওয়ার সম্ভাবনা গণিতিকভাবে শূন্য।
- রিকোয়েস্টের এন্ট্রিপয়েন্টে (API Gateway) ট্রেস আইডি তৈরি হয় এবং ডাউনস্ট্রিম সার্ভিসে কোনো নতুন Trace ID জেনারেট হয় না, কেবল নতুন Span ID তৈরি হয়।

### Q: ডিস্ট্রিবিউটেড ট্রেসিংয়ের পারফরম্যান্স ওভারহেড কত এবং কীভাবে কমানো যায়?
**A**:
- ট্রেস ডেটা কখনোই সিঙ্ক্রোনাসলি নেটওয়ার্কে পাঠানো হয় না; মেমোরিতে বাফার করে ব্যাকগ্রাউন্ড প্রসেসর (BatchSpanProcessor) UDP বা gRPC স্ট্রিমিংয়ে কালেক্টরে পাঠায়।
- বুদ্ধিমান স্যাম্পলিং (Tail-based Sampling) ব্যবহার করে CPU এবং নেটওয়ার্ক ওভারহেড সাধারণত < ১% এর নিচে রাখা হয়।

### Q: লগ এবং ট্রেসের মধ্যে কার্যকর মেলবন্ধন (Correlation) কীভাবে ঘটাবেন?
**A**:
- প্রতিটি অ্যাপ্লিকেশনের Mapped Diagnostic Context (MDC) বা থ্রেড-লোকালে বর্তমান active `trace_id` ইনজেক্ট করা হয়।
- প্রতিটি স্ট্রাকচার্ড লগে স্বয়ংক্রিয়ভাবে `trace_id` প্রিন্ট হয়, ফলে Kibana বা Grafana-তে ট্রেস আইডি সার্চ করে সমস্ত সার্ভিসের সম্মিলিত লগ একক টাইমলাইনে দেখা যায়।

---

## ৮. ইন্টারভিউ ন্যারেটিভ (Interview Narrative)

> "আমাদের ডিস্ট্রিবিউটেড মাইক্রোসার্ভিস ইকোসিস্টেমে আমরা ওপেনটেলিমেট্রি (OpenTelemetry) স্ট্যান্ডার্ড ব্যবহার করে ডিস্ট্রিবিউটেড ট্রেসিং নিশ্চিত করব। ক্লায়েন্ট ট্র্যাফিক API Gateway-তে প্রবেশ করা মাত্র একটি ইউনিক ১২৮-বিট `traceparent` হেডার তৈরি হবে যা ডাউনস্ট্রিম gRPC ও HTTP কলগুলোতে স্বয়ংক্রিয়ভাবে প্রপাগেট হবে। প্রতিটি সার্ভিসের গুরুত্বপূর্ণ ফাংশন ও ডেটাবেস কুয়েরি স্প্যান (Span) হিসেবে রেকর্ড হবে। উচ্চ ট্র্যাফিকের ওভারহেড বাঁচাতে আমরা হাইব্রিড অ্যাডাপ্টিভ স্যাম্পলিং ব্যবহার করব—স্বাভাবিক সফল রিকোয়েস্টের জন্য ৫% Head Sampling এবং সমস্ত ধীরগতির (> ৫০০ms) বা এররযুক্ত রিকোয়েস্টের জন্য ১০০% Tail Sampling। ওপেনটেলিমেট্রি কালেক্টর এই স্প্যানগুলো সংগ্রহ করে Kafka হয়ে Jaeger বা Grafana Tempo-তে পারসিস্ট করবে। লগের ভেতর ট্রেস আইডি ইনজেক্ট থাকার ফলে যেকোনো প্রোডাকশন ত্রুটিতে আমরা তাৎক্ষণিকভাবে উইক-লিংক ও লেটেন্সি বটলনেক শনাক্ত করতে পারব।"
