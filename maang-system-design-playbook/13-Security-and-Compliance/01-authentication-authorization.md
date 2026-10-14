# অথেনটিকেশন এবং অথরাইজেশন (Authentication and Authorization)

> **ডিস্ট্রিবিউটেড সিস্টেমে পরিচয় যাচাইকরণ (Identity Verification) এবং অ্যাক্সেস কন্ট্রোল (Access Control)।**

---

## ১. অথেনটিকেশন বনাম অথরাইজেশন (Authentication vs Authorization)

```
অথেনটিকেশন (Authentication / AuthN): "আপনি কে?"
- ব্যবহারকারী লগইন ও ক্রেডেনশিয়াল যাচাই
- API টোকেন বা সিক্রেট কি ভ্যালিডেশন
- মাল্টি-ফ্যাক্টর অথেনটিকেশন (MFA / 2FA)

অথরাইজেশন (Authorization / AuthZ): "আপনার কী করার অনুমতি আছে?"
- রোল-ভিত্তিক পারমিশন (Role permissions)
- রিসোর্স-লেভেল অ্যাক্সেস কন্ট্রোল (যেমন: নির্দিষ্ট ফোল্ডার দেখা)
- API মেথড ও স্কোপ সীমাবদ্ধতা (Read/Write/Delete)
```

---

## ২. অথেনটিকেশন পদ্ধতিসমূহ (Authentication Methods)

### ২.১ সেশন-ভিত্তিক অথেনটিকেশন (Session-Based Auth)

```mermaid
sequenceDiagram
    User->>Server: POST /login (username, password)
    Server->>DB: ক্রেডেনশিয়াল যাচাই
    DB-->>Server: OK (সফল)
    Server->>Server: সেশন তৈরি ও Redis/DB-তে স্টোর
    Server-->>User: Set-Cookie: session_id=abc123; HttpOnly; Secure
    
    User->>Server: GET /data (Browser sends Cookie)
    Server->>Server: সেশন স্টোরে ভ্যালিডেট করুন
    Server-->>User: ডেটা রেসপন্স
```

**ব্যবহারের ক্ষেত্র**: মনোলিথিক ওয়েব অ্যাপ্লিকেশন এবং সার্ভার-রেন্ডার্ড পেজ (SSR)।

### ২.২ JWT (JSON Web Token - টোকেন-ভিত্তিক আর্কিটেকচার)

```mermaid
sequenceDiagram
    User->>Server: POST /login
    Server-->>Server: ক্রিপ্টোগ্রাফিক সাইনিং দ্বারা JWT তৈরি
    Server-->>User: {access_token: "eyJhbGci...", refresh_token: "..."}
    
    User->>Server: GET /data (Header: Authorization: Bearer <token>)
    Server->>Server: পাবলিক কি দিয়ে সিগনেচার যাচাই (DB কল ব্যতীত)
    Server-->>User: ডেটা রেসপন্স
```

**JWT এর গঠন**:
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9  # হেডার (Header: অ্যালগরিদম ও টাইপ)
.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIn0  # পেলোড (Payload: ক্লেইমস ও ইউজার ডেটা)
.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c  # ক্রিপ্টোগ্রাফিক সিগনেচার (Signature)
```

**Payload ডেটার বাস্তব উদাহরণ**:
```json
{
  "sub": "user123",
  "name": "Rahim Ahmed",
  "role": "admin",
  "iat": 1516239022,
  "exp": 1516242622
}
```

### ২.৩ OAuth 2.0 এবং OIDC (Federated Identity)

```mermaid
sequenceDiagram
    User->>App: "Google দিয়ে লগইন" ক্লিক করলেন
    App->>Google: রিডাইরেক্ট: /oauth/authorize (client_id, scope)
    Google-->>User: কনসেন্ট ও লগইন পেজ
    User->>Google: লগইন সম্পন্ন ও অনুমতি প্রদান
    Google->>App: কলব্যাক রিডাইরেক্ট উইথ Auth Code
    App->>Google: Auth Code পাঠিয়ে Token রিকোয়েস্ট (Server-to-Server)
    Google-->>App: Access Token + ID Token
    App->>Google: ইউজার প্রোফাইল API কল
    Google-->>App: প্রোফাইল তথ্য প্রদান
    App-->>User: সফলভাবে লগইন সম্পন্ন
```

### ২.৪ API Keys (সার্ভিস-টু-সার্ভিস কমিউনিকেশন)

```http
# অভ্যন্তরীণ বা বাহ্যিক API কলের জন্য হেডার
GET /api/v1/orders
X-API-Key: sk_live_abc123def456
Authorization: ApiKey sk_live_abc123def456
```

---

## ৩. অথরাইজেশন মডেলসমূহ (Authorization Models)

### ৩.১ RBAC (Role-Based Access Control)

```yaml
# রোল এবং তাদের পারমিশন ম্যাপিং
roles:
  admin:
    - users:read
    - users:write
    - users:delete
    - orders:*
    
  manager:
    - users:read
    - orders:read
    - orders:write
    
  user:
    - orders:read
    - profile:read
    - profile:write
```

### ৩.২ ABAC (Attribute-Based Access Control)

```json
{
  "effect": "allow",
  "actions": ["order:read"],
  "conditions": {
    "resource.owner": {"eq": "${user.id}"},
    "resource.status": {"in": ["active", "pending"]},
    "request.ip_country": {"eq": "BD"}
  }
}
```

### ৩.৩ ReBAC (Relationship-Based Access Control - Google Zanzibar Pattern)

```json
{
  "effect": "allow",
  "action": "document:edit",
  "condition": {
    "resource.folder.parent_team": {"eq": "user.department"}
  }
}
```

---

## ৪. সেরা নিরাপত্তা অনুশীলনসমূহ (Security Best Practices)

### ৪.১ সিকিউরিটি রেসপন্স হেডার্স (Security Headers)

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
```

### ৪.২ পাসওয়ার্ড হ্যাশিং ও স্টোরেজ (Password Hashing)

```python
# সঠিক ও নিরাপদ পদ্ধতি: bcrypt বা argon2id ব্যবহার করুন (সল্টিং সহ)
import bcrypt

def hash_password(password: str) -> bytes:
    salt = bcrypt.gensalt(rounds=12)
    return bcrypt.hashpw(password.encode('utf-8'), salt)

def verify_password(password: str, hashed: bytes) -> bool:
    return bcrypt.checkpw(password.encode('utf-8'), hashed)

# ❌ মারাত্মক ভুল: কখনোই MD5, SHA-1 বা সাধারণ SHA-256 ব্যবহার করবেন না (রেইনবো টেবিল অ্যাটাক ঝুঁকিপূর্ণ)
```

### ৪.৩ টোকেন সিকিউরিটি স্ট্র্যাটেজি (Token Lifecycle)

```
Access Token (স্বল্পমেয়াদী):
- মেয়াদ: ১৫ মিনিট থেকে সর্বোচ্চ ১ ঘণ্টা
- ব্রাউজারে স্টোরেজ: ইন-মেমরি ভেরিয়েবল (কখনোই localStorage-এ রাখবেন না, XSS ঝুঁকিমুক্ত রাখতে)

Refresh Token (দীর্ঘমেয়াদী):
- মেয়াদ: ৭ থেকে ৩০ দিন
- ব্রাউজারে স্টোরেজ: Strict SameSite, HttpOnly, Secure Cookie
- রিভোকেশন: Redis-এ টোকেন ব্ল্যাকলিস্ট অথবা ডাটাবেসে রিফ্রেশ টোকেন রোটেশন (RTR)
```

---

## ৫. ইন্টারভিউ প্রশ্নোত্তর (Interview Questions)

### Q: JWT বনাম Session: ডিস্ট্রিবিউটেড সিস্টেমে কোনটি বেছে নেবেন?
**A**:
- **JWT**: স্টেটলেস (Stateless)। যেকোনো মাইক্রোসার্ভিস সেন্ট্রাল DB কল ছাড়াই শুধুমাত্র পাবলিক কি (JWKS) দিয়ে সিগনেচার যাচাই করতে পারে। তবে তাৎক্ষণিক ইনভ্যালিডেশন বা ব্যান করা জটিল।
- **Session**: স্টেটফুল (Stateful)। সেন্ট্রাল ক্যাশে (Redis) থাকে, ফলে তাৎক্ষণিক কোনো সেশন কিল করা সহজ। তবে প্রতি রিকোয়েস্টে Redis লুকআপের নেটওয়ার্ক লেটেন্সি যুক্ত হয়।
- **আধুনিক সমাধান**: স্বল্পমেয়াদী (১৫ মিনিট) JWT Access Token + Redis-এ পরিচালিত Refresh Token।

### Q: টোকেন লিক বা চুরি হলে তা কীভাবে নিষ্ক্রিয় করবেন?
**A**:
- স্বল্পমেয়াদী এক্সেস টোকেন ব্যবহার করা যাতে লিক হলেও সামান্য সময়ে ঝুঁকি শেষ হয়।
- জরুরি প্রয়োজনে Redis-এ টোকেন ব্ল্যাকলিস্ট বজায় রাখা (`jti` ক্লেইম দিয়ে)।
- ব্যবহারকারী পাসওয়ার্ড পরিবর্তন করলে বা "Sign out from all devices" চাপলে সমস্ত রিফ্রেশ টোকেন ডেটাবেস থেকে ডিলিট করা।

---

## ৬. ইন্টারভিউ ন্যারেটিভ (Interview Narrative)

> "আমাদের সিস্টেমে পরিচয় ও অ্যাক্সেস নিয়ন্ত্রণের জন্য আমরা OAuth 2.0 + OIDC ফ্রেমওয়ার্ক ব্যবহার করব। ব্যবহারকারী SSO (Google/GitHub) দিয়ে লগইন করলে Auth Service একটি ক্রিপ্টোগ্রাফিক RS256 অ্যালগরিদমে স্বাক্ষরিত ১৫ মিনিটের স্বল্পমেয়াদী JWT Access Token এবং একটি ৭ দিনের HttpOnly Refresh Token প্রদান করবে। মাইক্রোসার্ভিসগুলো কোনো ডেটাবেস কোয়েরি ছাড়াই স্থানীয়ভাবে JWKS পাবলিক কি ক্যাশ করে টোকেন সিগনেচার যাচাই করবে—যা সিস্টেমকে অতি দ্রুত ও স্টেটলেস রাখে। অথরাইজেশনের জন্য আমরা হাইব্রিড RBAC + ABAC প্যাটার্ন প্রয়োগ করব: সাধারণ রোলের পাশাপাশি ফাইন-গ্রেইনড রিসোর্স ওনারশিপ যাচাই নিশ্চিত করবে। পাসওয়ার্ডের ক্ষেত্রে আমরা সল্টেড bcrypt ব্যবহার করব এবং API গেটওয়ে লেয়ারে রেট লিমিটিং ও কঠোর সিকিউরিটি হেডার্স কার্যকর থাকবে।"
