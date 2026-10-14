# ভিজ্যুয়াল লার্নিং গাইড (Visual Learning Guide)

> **চিত্র, ডায়াগ্রাম এবং ভিজ্যুয়ালাইজেশনের মাধ্যমে সিস্টেম ডিজাইন অনুধাবন।**

---

## ১. আর্কিটেকচার ডায়াগ্রামের প্রকারভেদ

### ১.১ আর্কিটেকচার ডায়াগ্রাম (Architecture Diagram)

```
┌─────────────┐     ┌─────────────┐
│   Client    │────▶│Load Balancer│
└─────────────┘     └──────┬──────┘
                           │
            ┌──────────────┼──────────────┐
            │              │              │
            ▼              ▼              ▼
      ┌──────────┐   ┌──────────┐   ┌──────────┐
      │ Service A│   │ Service B│   │ Service C│
      └────┬─────┘   └────┬─────┘   └────┬─────┘
           │              │              │
           └──────────────┼──────────────┘
                          ▼
                   ┌──────────┐
                   │ Database │
                   └──────────┘
```

**ব্যবহার**: সিস্টেম কম্পোনেন্ট এবং তাদের মধ্যকার আন্তঃসম্পর্ক প্রদর্শন করা।

### ১.২ ফ্লোচার্ট (Flowchart)

```
শুরু → রিকোয়েস্ট গ্রহণ
  ↓
ক্যাশে ডেটা আছে কি?
  ├─ হ্যাঁ → ক্যাশ থেকে রিটার্ন
  └─ না → ডেটাবেসে কুয়েরি
  ↓
ক্যাশ আপডেট
  ↓
রেসপন্স প্রদান
  ↓
সমাপ্ত
```

**ব্যবহার**: ব্যবসায়িক লজিক বা প্রক্রিয়াকরণের ধাপসমূহ (Processing Flow) দেখানো।

### ১.৩ সিকোয়েন্স ডায়াগ্রাম (Sequence Diagram)

```
Client      Service       Database
  │            │             │
  │─REQUEST───▶│             │
  │            │─SELECT─────▶│
  │            │◀─RESULT─────│
  │◀─RESPONSE──│             │
  │            │             │
```

**ব্যবহার**: সময়ের সাথে একাধিক সার্ভিসের মিথস্ক্রিয়া ও ডেটা আদান-প্রদান দেখানো।

### ১.৪ স্টেট মেশিন (State Machine)

```
     ┌────────┐
     │ Start  │
     └───┬────┘
         │
         ▼
    ┌──────────┐     ত্রুটি      ┌───────┐
    │Processing│ ───────────────▶│ Error │
    └────┬─────┘                 └───────┘
         │
       সফলতা
         │
         ▼
    ┌──────────┐
    │   Done   │
    └──────────┘
```

**ব্যবহার**: বিভিন্ন ইভেন্টে একটি অবজেক্ট বা ট্রানজ্যাকশনের স্টেট পরিবর্তন প্রদর্শন।

---

## ২. Mermaid কুইক রেফারেন্স

### ২.১ ফ্লোচার্ট

```mermaid
graph TD
    A[শুরু] --> B{শর্ত যাচাই}
    B -->|হ্যাঁ| C[অ্যাকশন ১]
    B -->|না| D[অ্যাকশন ২]
    C --> E[সমাপ্ত]
    D --> E
```

### ২.২ সিকোয়েন্স ডায়াগ্রাম

```mermaid
sequenceDiagram
    Alice->>Bob: Hello
    Bob-->>Alice: Hi there
```

### ২.৩ স্টেট ডায়াগ্রাম

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Processing: Start Event
    Processing --> Done: Success
    Done --> [*]
```

### ২.৪ ক্লাস ডায়াগ্রাম

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    class Animal {
        +String name
        +makeSound()
    }
```

---

## ৩. সাধারণ আর্কিটেকচারাল প্যাটার্ন ভিজ্যুয়ালাইজেশন

### ৩.১ মাইক্রোসার্ভিসেস আর্কিটেকচার

```mermaid
graph TB
    subgraph "API Gateway Layer"
        GW[Gateway Router]
    end
    
    subgraph "Microservices"
        S1[User Service]
        S2[Order Service]
        S3[Payment Service]
    end
    
    subgraph "Dedicated Databases"
        DB1[(User DB)]
        DB2[(Order DB)]
        DB3[(Payment DB)]
    end
    
    GW --> S1
    GW --> S2
    GW --> S3
    
    S1 --> DB1
    S2 --> DB2
    S3 --> DB3
```

### ৩.২ ইভেন্ট-ড্রিভেন আর্কিটেকচার

```mermaid
graph LR
    Producer[Producer Service] -->|Publish Event| Queue[Message Broker: Kafka]
    Queue -->|Subscribe| Consumer1[Consumer 1: Analytics]
    Queue -->|Subscribe| Consumer2[Consumer 2: Notification]
```

### ৩.৩ CQRS (Command Query Responsibility Segregation)

```mermaid
graph TB
    subgraph "Command Side (Writes)"
        Cmd[Write Commands] --> Svc[Command Service]
        Svc --> CmdDB[(Primary Write DB)]
    end
    
    subgraph "Query Side (Reads)"
        Query[Read Queries] --> Svc2[Query Service]
        Svc2 --> ReadDB[(Optimized Read DB)]
    end
    
    CmdDB -.->|Async Replication / CDC| ReadDB
```

---

## ৪. ক্যাপাসিটি প্ল্যানিং ভিজ্যুয়ালাইজেশন

### ৪.১ QPS ডিস্ট্রিবিউশন

```
     ▲
     │                    ████
     │            ██    ████
     │     ██  ████  ██████
     │  ████████████████████
     └──────────────────────▶
        ০   ১০০  ৫০০  ১০০০  QPS
```

### ৪.২ লেটেন্সি শতকরা পারসেন্টাইল বণ্টন (Latency Percentiles)

```
     ▲
     │    ┌ P50 (সাধারণ গড় লেটেন্সি)
     │────┤
     │    │       ┌ P95 (৯৫% ব্যবহারকারীর লেটেন্সি)
     │────┤───────┤
     │    │       │       ┌ P99 (টেইল লেটেন্সি - সবচেয়ে ধীর ১%)
     │────┤───────┼───────┤
     │    │       │       │
     └────┴───────┴───────┴────▶
        10ms   50ms   200ms   Latency
```

---

## ৫. ফেইলিউর ও রিকভারি ভিজ্যুয়ালাইজেশন

### ৫.১ ক্যাসকেডিং ফেইলিউরের বিস্তার (Failure Cascading)

```mermaid
graph LR
    A[DB ডাউন / স্লো] --> B[সার্ভিস A স্লো]
    B --> C[সার্ভিস B টাইমআউট]
    C --> D[সার্ভিস C সার্কিট ব্রেকার ওপেন]
    D --> E[পুরো প্ল্যাটফর্ম অচল]
    
    style A fill:#f96
    style E fill:#f96
```

### ৫.২ রিকভারি কার্ভ (Availability Recovery)

```
Availability
    ▲
100%│                      ████ (সম্পূর্ণ পুনরুদ্ধার)
    │                 █████
 99%│            █████
    │       █████ (ট্র্যাফিক ড্রেনিং ও স্কেলিং)
 95%│███████
    │
    └──────────────────────────────▶
         রিকভারি চলমান     রিকভারি সম্পন্ন
```

---

## ৬. ডায়াগ্রাম আঁকার সেরা কৌশলসমূহ

### ৬.১ কালার কোডের অর্থ

| রঙ | অর্থ |
|---|---|
| **সবুজ (Green)** | সুস্থ, স্বাভাবিক ও সক্রিয় নোড |
| **লাল (Red)** | ফেইলিউর, ক্র্যাশ বা ত্রুটি |
| **হলুদ (Yellow)** | সতর্কবার্তা, থ্রটলিং বা ডিগ্রেডেশন |
| **নীল (Blue)** | স্টোরেজ ও ডেটাবেস |
| **ধূসর (Gray)** | বাহ্যিক বা থার্ড-পার্টি সার্ভিস |

### ৬.২ লেআউটের নীতি

- সর্বদা বাম থেকে ডানে (Left to Right) অথবা উপর থেকে নিচে (Top to Bottom) প্রবাহ রাখুন।
- মূল কোর সার্ভিসগুলোকে কেন্দ্রে রাখুন।
- আন্তঃসম্পর্কিত কম্পোনেন্টগুলোকে সাব-গ্রাফে গ্রুপভুক্ত করুন।
- স্পষ্ট লেয়ারিং (ক্লায়েন্ট -> গেটওয়ে -> সার্ভিস -> স্টোরেজ) বজায় রাখুন।
