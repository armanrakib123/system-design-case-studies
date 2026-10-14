# 📊 Mermaid ডায়াগ্রাম টেমপ্লেটস (GitHub Native)

> **প্রো টিপ (Pro Tip)**: আপনার GitHub ইস্যু, PR বা Markdown ফাইলে এই Mermaid স্নsnippet-গুলো ব্যবহার করুন। এগুলো গিটহাবে নেটিভভাবে রেন্ডার হয় এবং স্থির ছবির (static images) চেয়ে জীবন্ত কোলাবোরেশনের জন্য অনেক বেশি কার্যকর।

---

## ১. হাই-লেভেল থ্রি-টিয়ার আর্কিটেকচার (Three-Tier Architecture)
উপযুক্ত ক্ষেত্র: সাধারণ ওয়েব অ্যাপ, URL শর্টনার, সাধারণ CRUD সার্ভিস।

```mermaid
graph TD
    User((ব্যবহারকারী))
    LB[Load Balancer]
    API1[API Server 1]
    API2[API Server 2]
    Redis[(Redis Cache)]
    DB[(Postgres DB)]
    S3[Object Storage]

    User --> LB
    LB --> API1
    LB --> API2
    API1 --> Redis
    API2 --> Redis
    API1 --> DB
    API2 --> DB
    API1 --> S3
```

---

## ২. ইভেন্ট-ড্রিভেন পাইপলাইন (Kafka Pipeline)
উপযুক্ত ক্ষেত্র: লগিং, অ্যানালিটিক্স, নোটিফিকেশন সিস্টেম।

```mermaid
graph LR
    P1[Producer A] --> K[(Kafka Cluster)]
    P2[Producer B] --> K
    K --> C1[Consumer 1]
    K --> C2[Consumer 2]
    C1 --> DB[(Cassandra)]
    C2 --> S3[S3 Data Lake]
```

---

## ৩. মাইক্রোসার্ভিসেস ও API গেটওয়ে (Microservices & API Gateway)
উপযুক্ত ক্ষেত্র: Uber, News Feed, ই-কমার্স প্ল্যাটফর্ম।

```mermaid
graph TB
    Client((Mobile App)) --> GW[API Gateway / BFF]
    GW --> US[User Service]
    GW --> OS[Order Service]
    GW --> PS[Payment Service]
    
    US --> UDB[(User SQL)]
    OS --> ODB[(Order SQL)]
    PS --> PDB[(Payment SQL)]

    OS -- Events --> Kafka[(Kafka)]
    Kafka --> Analytics[Analytics Service]
```

---

## ৪. মাল্টি-রিজিয়ন অ্যাক্টিভ-অ্যাক্টিভ (Multi-Region Active-Active)
উপযুক্ত ক্ষেত্র: গ্লোবাল ক্লাউড সার্ভিস, ডিজাস্টার রিকভারি।

```mermaid
graph TB
    subgraph Region_US_East
    LB1[Global Accelerator] --> App1[App Tier]
    App1 --> DB1[(Primary DB)]
    end

    subgraph Region_EU_West
    LB2[Global Accelerator] --> App2[App Tier]
    App2 --> DB2[(Read Replica)]
    end

    DB1 -- Async Replication --> DB2
```

---

## ৫. সিকোয়েন্স ডায়াগ্রাম: OAuth2 ফ্লো (Sequence Diagram)
উপযুক্ত ক্ষেত্র: অথেনটিকেশন বা একাধিক সার্ভিসের হ্যান্ডশেক ব্যাখ্যায়।

```mermaid
sequenceDiagram
    participant User as ব্যবহারকারী
    participant Client as ক্লায়েন্ট অ্যাপ
    participant AuthServer as অথেনটিকেশন সার্ভার
    participant ResourceServer as রিসোর্স API সার্ভার

    User->>Client: লগইন বাটনে ক্লিক
    Client->>AuthServer: অনুমোদনের জন্য রিকোয়েস্ট (Authorization Request)
    AuthServer->>User: লগইন পেজ প্রদর্শন
    User->>AuthServer: ক্রেডেনশিয়াল প্রদান
    AuthServer-->>Client: অথরাইজেশন কোড প্রদান
    Client->>AuthServer: কোড দিয়ে অ্যাক্সেস টোকেন সংগ্রহ
    AuthServer-->>Client: অ্যাক্সেস টোকেন প্রদান
    Client->>ResourceServer: টোকেন সহ ডেটা রিকোয়েস্ট
    ResourceServer-->>Client: সুরক্ষিত রিসোর্স ডেটা রিটার্ন
```

---

## 🎨 ডায়াগ্রামের জন্য ডিজাইন সিস্টেম (Design System for Diagrams)

আপনার রিপোজিটরির ডায়াগ্রাম প্রিমিয়াম রাখতে এই Mermaid সিনট্যাক্স নিয়মগুলো মেনে চলুন:

| সত্ত্বা (Entity) | আকৃতি (Shape) | সিনট্যাক্স (Syntax) |
| :--- | :--- | :--- |
| **ব্যবহারকারী / ক্লায়েন্ট** | বৃত্ত (Circle) | `User((Name))` |
| **ডেটাবেস** | সিলিন্ডার (Cylinder) | `DB[(Name)]` |
| **সিদ্ধান্ত বা শর্ত** | রম্বস (Choice) | `Decision{?}` |
| **সার্ভিস বা API** | আয়তক্ষেত্র (Rect) | `API[Name]` |

---

## 💡 ভিজ্যুয়াল লার্নিং কৌশল
১.  **অতিরিক্ত জটিল করবেন না**: শুরুতে ৪-৫টি বক্স দিয়ে শুরু করুন। ইন্টারভিউয়ার প্রশ্ন করলেই কেবল জটিলতা বাড়ান।
২.  **কালার কোডিং**: "New" বনাম "Legacy" কম্পোনেন্ট বোঝাতে Mermaid-এর `classDef` ব্যবহার করুন।
3.  **প্রবাহের দিক**: স্তরবিন্যাস বা হায়ারার্কি বোঝাতে `graph TB` (Top to Bottom) এবং ডেটা পাইপলাইনের জন্য `graph LR` (Left to Right) ব্যবহার করুন।
