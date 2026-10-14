# ডেটা প্রাইভেসি ও কমপ্লায়েন্স: GDPR ও CCPA (Data Privacy: GDPR & Compliance)

> **আন্তর্জাতিক ডেটা সুরক্ষা আইন (GDPR, CCPA) মেনে সিস্টেম ও ডেটাবেস ডিজাইন করার মূলনীতি।**

---

## ১. GDPR-এর সাতটি মূল স্তম্ভ (GDPR Core Principles)

```
১. Lawful, Fair & Transparent (আইনসঙ্গত, ন্যায্য ও স্বচ্ছ প্রক্রিয়া)
২. Purpose Limitation (সুনির্দিষ্ট ও ঘোষিত উদ্দেশ্যের মধ্যে সীমাবদ্ধ রাখা)
৩. Data Minimization (কাজের জন্য যতটুকু প্রয়োজন কেবল ততটুকু ডেটা সংগ্রহ করা)
৪. Accuracy (সর্বদা তথ্য নির্ভুল ও হালনাগাদ রাখা)
৫. Storage Limitation (প্রয়োজনের অতিরিক্ত সময় ডেটা সংরক্ষণ না করা)
৬. Integrity & Confidentiality (সর্বোচ্চ নিরাপত্তা ও গোপনীয়তা বজায় রাখা)
৭. Accountability (নিয়ম মানার প্রমাণ ও অডিট রেকর্ড সংরক্ষণ)
```

---

## ২. ডেটা ক্লাসিফিকেশন (Data Classification)

```mermaid
graph TB
    Data[ইউজার ডেটা] --> PII[PII: ব্যক্তিগত সনাক্তকরণ তথ্য]
    Data --> SPI[SPI: সংবেদনশীল ব্যক্তিগত তথ্য]
    Data --> Public[পাবলিক ও অ্যানোনিমাস ডেটা]
    
    PII --> Name[নাম]
    PII --> Email[ইমেইল]
    PII --> Phone[ফোন নম্বর]
    
    SPI --> Finance[ক্রেডিট কার্ড ও ব্যাংক তথ্য]
    SPI --> Health[স্বাস্থ্য ও মেডিকেল রেকর্ড]
    SPI --> Biometric[বায়োমেট্রিক ও ফেসিয়াল ডেটা]
```

| টাইপ (Type) | বাস্তব উদাহরণ | সুরক্ষার মাত্রা ও পদ্ধতি |
|---|---|---|
| **PII (Personal Identifiable Information)** | নাম, ব্যক্তিগত ইমেইল, ফোন, IP ঠিকানা | মাঝারি (ফিল্ড-লেভেল হ্যাশিং / সিমেট্রিক এনক্রিপশন) |
| **SPI (Sensitive Personal Information)** | ক্রেডিট কার্ড, পাসওয়ার্ড, মেডিকেল হিস্ট্রি | সর্বোচ্চ (AES-256-GCM, HSM-ম্যানেজড কি) |
| **Public / Telemetry** | ব্লগের পাবলিক পোস্ট, জেনেরিক মেট্রিক্স | সাধারণ বেসিক অ্যাক্সেস কন্ট্রোল |

---

## ৩. ডেটা সাবজেক্টের মৌলিক অধিকারসমূহ (Data Subject Rights)

| অধিকার (Right) | বিবরণ | সিস্টেম বাস্তবায়ন কৌশল |
|---|---|---|
| **Right to Access (অ্যাক্সেস)** | ব্যবহারকারী তার নিজের সংরক্ষিত সমস্ত ডেটা দেখতে পারেন | সেলফ-সার্ভিস API: `GET /api/v1/users/me/export` |
| **Right to Rectification (সংশোধন)** | ভুল বা সেকেলে তথ্য পরিবর্তন করার অধিকার | API: `PUT /api/v1/users/me` |
| **Right to Erasure (মুছে ফেলা)** | "বিস্মৃত হওয়ার অধিকার" (Right to be Forgotten) | হার্ড ডিলিট / ক্যাসকেডিং ট্রানজ্যাকশন + অ্যানোনিমাইজেশন |
| **Right to Portability (স্থানান্তর)** | এক সার্ভিস থেকে অন্য সার্ভিসে ডেটা নেওয়ার সুবিধা | স্ট্যান্ডার্ড JSON / CSV ফরম্যাটে এক্সপোর্ট ডাউনলোড |
| **Right to Object (আপত্তি)** | মার্কেটিং বা ট্র্যাকিং ডেটা প্রসেসিং বন্ধ করার অধিকার | ইউজার সেটিংস ও প্রিফারেন্স সেন্টার |
| **Right to Restrict (সীমাবদ্ধকরণ)** | ডেটা মুছে না ফেলে নির্দিষ্ট প্রসেসিং ব্লক করা | ডেটাবেসে ফ্ল্যাগ সেট (`processing_restricted = true`) |

---

## ৪. কমপ্লায়েন্স আর্কিটেকচার (Compliance Architecture)

### ৪.১ ডেটা প্রসেসিং ফ্লো

```mermaid
graph LR
    User[ব্যবহারকারী] -->|তথ্য প্রদান| Collector[ইনজেশন সার্ভিস]
    Collector -->|স্টোর| DB[(প্রাইমারি ডেটাবেস)]
    Collector -->|অডিট লগ| Log[লগিং ক্লাস্টার]
    
    DB -->|রিড| API[বিজনেস API]
    DB -->|অ্যানোনিমাইজড ডেটা| Analytics[অ্যানালিটিক্স লেক]
    
    User -->|অধিকার প্রয়োগ| RightsAPI[GDPR Rights API]
    RightsAPI --> DB
    RightsAPI --> Log
    
    DPO[DPO / অডিটর] -->|কমপ্লায়েন্স অডিট| DB
    DPO -->|অডিট ট্রেল| Log
```

### ৪.২ ডেটাবেস স্কিমা ডিজাইন (Database Schema Design)

```sql
-- ইউজার টেবিল (সংবেদনশীল ফিল্ড এনক্রিপ্ট করে সংরক্ষণ)
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email_encrypted BYTEA NOT NULL,  -- AES-GCM এনক্রিপ্টেড
    name_encrypted BYTEA,
    phone_encrypted BYTEA,
    preferences JSONB DEFAULT '{}',     -- ট্র্যাকিং ও নোটিফিকেশন প্রিফারেন্স
    consent_record JSONB NOT NULL,   -- ইউজারের সম্মতির সংস্করণ ও টাইমস্ট্যাম্প
    deleted_at TIMESTAMP NULL,       -- সফট ডিলিট টাইমস্ট্যাম্প
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- কমপ্লায়েন্স অডিট লগ টেবিল ( অপরিবর্তনীয় অডিট ট্রেইল)
CREATE TABLE processing_audit_log (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    processing_type VARCHAR(50),     -- e.g., 'marketing_email', 'fraud_check'
    purpose VARCHAR(255),
    legal_basis VARCHAR(50),         -- e.g., 'consent', 'contract', 'legitimate_interest'
    performed_at TIMESTAMP DEFAULT NOW(),
    performed_by UUID
);
```

---

## ৫. কনসেন্ট ম্যানেজমেন্ট (Consent Management)

### ৫.১ কনসেন্ট ডেটা মডেল

```json
{
  "user_id": "usr_987654",
  "consents": [
    {
      "purpose": "marketing_emails",
      "granted": true,
      "version": "v2.1",
      "granted_at": "2024-01-15T10:30:00Z",
      "ip_address": "103.45.67.89",
      "method": "explicit_checkbox"
    },
    {
      "purpose": "third_party_analytics",
      "granted": false,
      "granted_at": null
    }
  ]
}
```

### ৫.২ ব্যাকএন্ডে কনসেন্ট যাচাইকরণ লজিক

```python
async def process_user_data(user_id: str, purpose: str):
    # ডেটাবেস থেকে সংশ্লিষ্ট পারপাসের কনসেন্ট আনুন
    consent = await get_consent_record(user_id, purpose)
    
    # ব্যবহারকারী সম্মতি না দিলে প্রসেসিং সম্পূর্ণ বাতিল করুন
    if not consent or not consent.is_granted:
        raise PermissionError(f"GDPR Violation: No active consent for purpose '{purpose}'")
    
    # পলিসি আপডেট হলে নতুন কনসেন্ট প্রয়োজন
    if consent.policy_version != CURRENT_POLICY_VERSION:
        await prompt_reconsent_modal(user_id, purpose)
        return
        
    return await execute_processing_pipeline(user_id)
```

---

## ৬. "Right to be Forgotten" - ডেটা ডিলিট বাস্তবায়ন

### ৬.১ সফট ডিলিট + ব্যাকগ্রাউন্ড ক্যাসকেডিং পার্জিং

```python
async def request_gdpr_deletion(user_id: str):
    # ধাপ ১: তাৎক্ষণিক অ্যাকাউন্ট ডিঅ্যাক্টিভেট ও সফট ডিলিট (ফ্রিজিং)
    await db.execute(
        "UPDATE users SET deleted_at = NOW() WHERE id = ?",
        user_id
    )
    
    # ধাপ ২: মেসেজ কিউতে ডিলিট ইভেন্ট পাঠানো
    await kafka_producer.send("gdpr-erasure-topic", {"user_id": user_id})
    
    # ধাপ ৩: অডিট লগে ডিলিট রিকোয়েস্ট লগ করা
    await log_compliance_event(user_id, event="ERASURE_REQUESTED")

# ব্যাকগ্রাউন্ড ওয়ার্কার (৩০ দিনের গ্রেস পিরিয়ডের মধ্যে পার্মানেন্ট মুছে ফেলা)
async def process_permanent_erasure(user_id: str):
    # অর্ডার, প্রোফাইল ও সেশন পার্মানেন্ট ডিলিট
    await db.execute("DELETE FROM user_profiles WHERE user_id = ?", user_id)
    await db.execute("DELETE FROM auth_sessions WHERE user_id = ?", user_id)
    
    # আর্থিক অডিটের স্বার্থে অর্ডার রেকর্ড সম্পূর্ণ মুছে না ফেলে অ্যানোনিমাইজ করা
    await db.execute("""
        UPDATE orders 
        SET customer_name = 'REDACTED', customer_address = 'REDACTED' 
        WHERE user_id = ?
    """, user_id)
    
    # সার্চ ইনডেক্স ও ক্যাশ পরিষ্কার
    await elasticsearch.delete_by_query(index="users", query={"match": {"user_id": user_id}})
    await redis.delete(f"user:{user_id}")
```

### ৬.২ ডিলিট ভেরিফিকেশন ও কমপ্লায়েন্স সার্টিফিকেশন

```python
async def verify_user_erasure(user_id: str) -> bool:
    """পুরো ডেটাবেসের কোথাও ইউজারের PII অবশিষ্ট আছে কিনা স্বয়ংক্রিয় যাচাই"""
    tables_to_check = ["users", "profiles", "sessions", "notifications"]
    for table in tables_to_check:
        count = await db.fetch_val(f"SELECT COUNT(*) FROM {table} WHERE user_id = ?", user_id)
        if count > 0:
            return False
    return True
```

---

## ৭. CCPA বনাম GDPR মূল পার্থক্য

```yaml
# ক্যালিফোর্নিয়ার CCPA বনাম ইউরোপের GDPR
- Opt-In vs Opt-Out:
    GDPR: ডেটা সংগ্রহের আগেই বাধ্যতামূলক সম্মতি নিতে হয় (Strict Opt-In)।
    CCPA: ডেটা সংগ্রহ করা যায়, তবে ব্যবহারকারীকে অপ্ট-আউট ("Do Not Sell My Info") করার সুযোগ দিতে হয়।
- Data Sale Definition:
    CCPA-তে থার্ড-পার্টি বিজ্ঞাপন ট্র্যাকিংকে "ডেটা বিক্রয়" গণ্য করা হয় এবং স্পষ্ট ডিসক্লেমার থাকা বাধ্যতামূলক।
```

---

## ৮. ইন্টারভিউ ন্যারেটিভ (Interview Narrative)

> "আমাদের আর্কিটেকচার 'Privacy by Design' নীতিতে পরিচালিত। সমস্ত ইউজার ডেটাকে আমরা PII, SPI এবং পাবলিক স্তরে ভাগ করে থাকি। ডেটাবেসে গ্রাহকের ইমেইল ও সংবেদনশীল ফিল্ডগুলো AES-256-GCM ক্রিপ্টোগ্রাফি দিয়ে ফিল্ড-লেভেলে এনক্রিপ্ট করা হয় যাতে ডেটাবেস ডাম্প লিক হলেও ডেটা অপাঠ্য থাকে। আমরা একটি ডেডিকেটেড GDPR Rights API বাস্তবায়ন করেছি যা গ্রাহককে এক ক্লিকে সম্পূর্ণ ডেটা JSON ফরম্যাটে এক্সপোর্ট এবং 'Right to be Forgotten' মেনে ৩০ দিনের মধ্যে সমস্ত মাইক্রোসার্ভিস ও ক্যাশ থেকে পার্মানেন্ট মুছে ফেলা নিশ্চিত করে। আর্থিক লেনদেনের রেকর্ড আইনি কমপ্লায়েন্সের স্বার্থে রেখে দেওয়া হয় তবে তা ক্রিপ্টোগ্রাফিক্যালি অ্যানোনিমাইজ (Pseudonymization) করা হয়। মার্কেটিং ও অ্যানালিটিক্সের ক্ষেত্রে কনসেন্ট ইঞ্জিন প্রতিটি রিকোয়েস্টে ইউজারের সক্রিয় সম্মতি যাচাই করে।"

---

## ৯. কমপ্লায়েন্স বাস্তবায়ন চেকলিস্ট (Checklist)

- [ ] সমস্ত PII এবং SPI ফিল্ড চিহ্নিত এবং স্কিমাতে এনক্রিপ্টেড
- [ ] ডেটা এক্সপোর্ট API (`/export`) সক্রিয়
- [ ] ডেটা পার্জিং ও ক্যাসকেড ডিলিট ওয়ার্কার কার্যকর
- [ ] কনসেন্ট ট্র্যাকিং ও ভার্সনিং ইঞ্জিন চালু
- [ ] অডিট লগ ইমিউটেবল (WORM - Write Once, Read Many) স্টোরেজে সংরক্ষিত
- [ ] ৭২ ঘণ্টার মধ্যে ডেটা ব্রিচ নোটিফিকেশন রেসপন্স প্ল্যান প্রস্তুত
