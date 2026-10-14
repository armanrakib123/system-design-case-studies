# ডেটা মডেল বাস্তব উদাহরণ (Data Model Examples)

> **বিভিন্ন ধরনের ডিস্ট্রিবিউটেড সিস্টেমের পূর্ণাঙ্গ ডেটা মডেল ডিজাইন উদাহরণ।**

---

## ১. ইউজার ম্যানেজমেন্ট সিস্টেম (SQL - PostgreSQL)

```sql
-- ইউজার টেবিল
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    avatar_url VARCHAR(500),
    status VARCHAR(20) DEFAULT 'active',
    email_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    INDEX idx_email (email),
    INDEX idx_status (status),
    INDEX idx_created (created_at)
);

-- ইউজার সেটিংস টেবিল (ওয়ান-টু-ওয়ান সম্পর্ক)
CREATE TABLE user_settings (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    language VARCHAR(10) DEFAULT 'en',
    timezone VARCHAR(50) DEFAULT 'UTC',
    notifications JSONB DEFAULT '{}',
    preferences JSONB DEFAULT '{}',
    updated_at TIMESTAMP DEFAULT NOW()
);

-- অ্যাড্রেস টেবিল (ওয়ান-টু-মেনি: একজন ইউজারের একাধিক ঠিকানা থাকতে পারে)
CREATE TABLE addresses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    type VARCHAR(20), -- 'billing', 'shipping'
    line1 VARCHAR(255),
    line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(2),
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

---

## ২. ই-কমার্স অর্ডার সিস্টেম (NoSQL - DynamoDB Single-Table Design)

```json
// Orders টেবিলের মেটাডেটা রেকর্ড
{
  "PK": "ORDER#12345",
  "SK": "METADATA",
  "order_id": "12345",
  "user_id": "user:abc",
  "status": "SHIPPED",
  "total": {
    "amount": 199.99,
    "currency": "USD"
  },
  "items_count": 3,
  "shipping_address": {
    "city": "Dhaka",
    "country": "BD"
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-16T14:20:00Z"
}

// Order Items (একই অর্ডারের পণ্যের তালিকা)
{
  "PK": "ORDER#12345",
  "SK": "ITEM#prod_001",
  "order_id": "12345",
  "product_id": "prod_001",
  "quantity": 2,
  "price": {
    "amount": 49.99,
    "currency": "USD"
  }
}

// User Orders (GSI - ব্যবহারকারী অনুযায়ী অর্ডার খোঁজার গ্লোবাল সেকেন্ডারি ইনডেক্স)
{
  "PK": "USER#abc",
  "SK": "ORDER#12345",
  "order_id": "12345",
  "status": "SHIPPED",
  "total": 199.99,
  "created_at": "2024-01-15T10:30:00Z"
}
```

**পার্টিশন কি ডিজাইন বিবেচনা**:
- **PK**: অর্ডার আইডি (উচ্চ কার্ডিনালিটি / High Cardinality)।
- **GSI1**: UserID + OrderStatus (নির্দিষ্ট ইউজারের সক্রিয় অর্ডার দ্রুত কুয়েরি করার জন্য)।
- **GSI2**: CreatedAt (নির্দিষ্ট তারিখের অর্ডার রেঞ্জ কুয়েরি করার জন্য)।

---

## ৩. সোশ্যাল মিডিয়া ফিড (Wide Column - Apache Cassandra / ScyllaDB)

```sql
-- ইউজার টাইমলাইন টেবিল (রিসিভারের ফিড)
CREATE TABLE user_timeline (
    user_id UUID,
    posted_at TIMESTAMP,
    post_id UUID,
    author_id UUID,
    content TEXT,
    PRIMARY KEY (user_id, posted_at, post_id)
) WITH CLUSTERING ORDER BY (posted_at DESC, post_id DESC);

-- গ্লোবাল টাইমলাইন (ট্রেন্ডিং ও ট্রেন্ডস)
CREATE TABLE global_timeline (
    bucket INT,  -- ঘণ্টা বা দিনের বাকেট পার্টিশন
    posted_at TIMESTAMP,
    post_id UUID,
    author_id UUID,
    content TEXT,
    likes_count INT,
    PRIMARY KEY (bucket, posted_at, post_id)
) WITH CLUSTERING ORDER BY (posted_at DESC);

-- ইউজারের নিজস্ব পোস্টসমূহ
CREATE TABLE user_posts (
    user_id UUID,
    post_id UUID,
    posted_at TIMESTAMP,
    content TEXT,
    PRIMARY KEY (user_id, post_id)
);
```

---

## ৪. ইনস্ট্যান্ট মেসেজিং সিস্টেম (Time-Series অপ্টিমাইজড)

```sql
-- মেসেজ টেবিল (Cassandra/ScyllaDB)
CREATE TABLE messages (
    channel_id UUID,
    message_id TIMEUUID,
    user_id UUID,
    content TEXT,
    attachments JSONB,
    reactions JSONB,
    thread_id UUID,
    created_at TIMESTAMP,
    PRIMARY KEY (channel_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);

-- ইউজার চ্যানেল স্টেট (আনরিড কাউন্টারের জন্য)
CREATE TABLE user_channels (
    user_id UUID,
    channel_id UUID,
    last_read_message_id TIMEUUID,
    unread_count INT,
    PRIMARY KEY (user_id, channel_id)
);

-- ফুল-টেক্সট সার্চ ইনডেক্স (Elasticsearch Mapping)
{
  "index": "messages",
  "body": {
    "mappings": {
      "properties": {
        "message_id": { "type": "keyword" },
        "content": { "type": "text", "analyzer": "standard" },
        "author": { "type": "keyword" },
        "channel_id": { "type": "keyword" },
        "created_at": { "type": "date" }
      }
    }
  }
}
```

---

## ৫. পেমেন্ট ও লেজার সিস্টেম (ACID + অপরিবর্তনশীল Audit)

```sql
-- অ্যাকাউন্ট ব্যালেন্স টেবিল
CREATE TABLE accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    type VARCHAR(20), -- 'checking', 'savings', 'credit'
    balance DECIMAL(19,4) NOT NULL DEFAULT 0,
    currency VARCHAR(3) NOT NULL,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- ডাবল-এন্ট্রি লেজার ট্রানজ্যাকশন টেবিল
CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id UUID NOT NULL REFERENCES accounts(id),
    type VARCHAR(20), -- 'credit', 'debit'
    amount DECIMAL(19,4) NOT NULL,
    balance_after DECIMAL(19,4) NOT NULL,
    reference_id UUID, -- অর্ডার বা বাহ্যিক পেমেন্ট রেফারেন্স
    description TEXT,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT NOW()
);

-- অপরিবর্তনীয় অডিট লগ টেবিল (Immutable Audit Trail)
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type VARCHAR(50),
    entity_id UUID,
    action VARCHAR(50), -- 'INSERT', 'UPDATE', 'DELETE'
    old_value JSONB,
    new_value JSONB,
    performed_by UUID,
    performed_at TIMESTAMP DEFAULT NOW(),
    ip_address INET,
    user_agent TEXT
);

-- দ্রুত অনুসন্ধানের জন্য ইনডেক্স
CREATE INDEX idx_transactions_account ON transactions(account_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## ৬. ইন্টারভিউতে গুরুত্বপূর্ণ তুলনামূলক দিকসমূহ

### SQL বনাম NoSQL নির্বাচনের যুক্তি:

| সিস্টেম | প্রস্তাবিত সমাধান | মূল কারণ |
|---|---|---|
| **ইউজার প্রোফাইল** | SQL (PostgreSQL/MySQL) | সম্পর্কযুক্ত রিলেশনাল কুয়েরি এবং স্পষ্ট স্কিমা। |
| **ই-কমার্স অর্ডার** | NoSQL (DynamoDB) | উচ্চ রাইট ভলিউম, একক পার্টিশন কি-তে দ্রুত লুকআপ। |
| **সোশ্যাল ফিড** | Wide Column (Cassandra) | টাইমলাইন রেঞ্জ কুয়েরি এবং টাইম-সিরিজ ডেটা ক্লাস্টারিং। |
| **মেসেজিং সিস্টেম** | হাইব্রিড | স্টোরেজের জন্য Cassandra + ফুল-টেক্সট সার্চের জন্য Elasticsearch। |
| **পেমেন্ট লেজার** | SQL (PostgreSQL) | কড়া ACID গ্যারান্টি, কঠোর অডিট ও কনসিস্টেন্সি। |

### পার্টিশন কি ডিজাইন নীতিমালা:
1. **উচ্চ কার্ডিনালিটি (High Cardinality)**: হট পার্টিশন প্রতিরোধে অনন্য মান ব্যবহার।
2. **কুয়েরি-বান্ধব (Query-Driven)**: সবচেয়ে গুরুত্বপূর্ণ অ্যাক্সেস প্যাটার্নের সাথে সিঙ্ক রাখা।
3. **সুষম বণ্টন (Even Distribution)**: ক্লাস্টারের সকল নোডে লোড সমভাবে বিতরণ করা।

---

## ৭. ইন্টারভিউ বক্তব্য (Interview Narrative)

> "ই-কমার্স অর্ডার সিস্টেমের জন্য আমি AWS DynamoDB বেছে নেব, কারণ ফ্ল্যাশ সেল বা পিক আওয়ারে প্রতি সেকেন্ডে হাজার হাজার অর্ডার সুরক্ষিতভাবে রাইট করা প্রয়োজন। এখানে প্রাথমিক পার্টিশন কি হবে `order_id`। কোনো নির্দিষ্ট ইউজারের পূর্বের সমস্ত অর্ডার রিড করার জন্য আমরা `user_id`-র ওপর একটি Global Secondary Index (GSI) তৈরি করব। হট-পার্টিশনের ঝুঁকি এড়াতে সুপার-বায়ার বা পাইকারি ক্রেতাদের অর্ডারের ক্ষেত্রে আমরা সাফিক্স সল্টিং (salt) ব্যবহার করব। অন্যদিকে পেমেন্ট ও লেজারের জন্য আমি PostgreSQL ব্যবহার করব, যা গ্যারান্টিযুক্ত ACID ট্রানজ্যাকশন এবং অপরিবর্তনীয় অডিট লগ নিশ্চিত করে কোনো প্রকার অর্থনৈতিক অসঙ্গতি ঘটতে দেয় না।"
