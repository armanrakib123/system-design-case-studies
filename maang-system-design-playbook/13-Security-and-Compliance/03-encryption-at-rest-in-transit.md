# ইন-ট্রানজিট এবং অ্যাট-রেস্ট ডেটা এনক্রিপশন (Encryption at Rest and in Transit)

> **ডিস্ট্রিবিউটেড সিস্টেম আর্কিটেকচারে ডেটা সুরক্ষা ও ক্রিপ্টোগ্রাফিক এনক্রিপশন স্ট্র্যাটেজি।**

---

## ১. এনক্রিপশন লেয়ারসমূহ (Encryption Layers)

```mermaid
graph TB
    subgraph "ট্রান্সমিশন লেয়ার (In Transit)"
        TLS1[TLS 1.3 / mTLS]
    end
    
    subgraph "অ্যাপ্লিকেশন লেয়ার (In Use)"
        AEAD[AEAD / Envelope Encryption]
    end
    
    subgraph "স্টোরেজ লেয়ার (At Rest)"
        DB[ডেটাবেস TDE / ফিল্ড এনক্রিপশন]
        Disk[ব্লক স্টোরেজ ও ডিস্ক এনক্রিপশন]
        Backup[এনক্রিপ্টেড স্ন্যাপশট ও ব্যাকআপ]
    end
    
    TLS1 --> AEAD
    AEAD --> DB
    DB --> Disk
    Disk --> Backup
```

---

## ২. ট্রান্সমিশন এনক্রিপশন (In Transit - TLS & mTLS)

### ২.১ আধুনিক TLS কনফিগারেশন (TLS 1.3 Best Practices)

```nginx
# Nginx হাইপার-সিকিউর TLS কনফিগারেশন
server {
    listen 443 ssl http2;
    server_name api.example.com;
    
    # শুধুমাত্র আধুনিক ও নিরাপদ প্রোটোকল অনুমোদন
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;
    
    ssl_certificate /etc/ssl/certs/server.crt;
    ssl_certificate_key /etc/ssl/private/server.key;
    
    # HSTS (HTTP Strict Transport Security) - ১ বছরের জন্য বাধ্যবাধকতা
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
}
```

### ২.২ কুবারনেটিস ইনগ্রেস সার্টিফিকেট অটোমেশন (cert-manager)

```yaml
# Let's Encrypt অটোমেটেড রিনিউয়াল সহ K8s ইনগ্রেস
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - api.example.com
    secretName: api-tls-secret
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
```

### ২.৩ মিউচুয়াল টিএলএস (mTLS - জিরো ট্রাস্ট সার্ভিস মেশ)

```mermaid
sequenceDiagram
    Client Service->>Server Service: Client Hello + নিজস্ব X.509 সার্টিফিকেট
    Server Service->>Server Service: ক্লায়েন্ট সার্টিফিকেট ও CA ট্রাস্ট ভ্যালিডেট
    Server Service-->>Client Service: Server Hello + সার্ভার সার্টিফিকেট
    Client Service->>Client Service: সার্ভার সার্টিফিকেট ভ্যালিডেট
    Note over Client Service,Server Service: উভয় প্রান্তেই পরিচয় নিশ্চিত (Zero Trust)
    Client Service->>Server Service: এনক্রিপ্টেড gRPC / HTTP রিকোয়েস্ট
    Server Service-->>Client Service: এনক্রিপ্টেড সুরক্ষিত রেসপন্স
```

---

## ৩. স্টোরেজ এনক্রিপশন (Encryption At Rest)

### ৩.১ ডেটাবেস ট্রান্সপারেন্ট এনক্রিপশন (TDE)

```sql
-- PostgreSQL: pgcrypto এক্সটেনশন দিয়ে ফিল্ড-লেভেল সিমেট্রিক এনক্রিপশন
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- ইনসার্ট করার সময় সিমেট্রিক কি দিয়ে এনক্রিপ্ট করুন
INSERT INTO users (id, email_encrypted) 
VALUES (
    gen_random_uuid(),
    pgp_sym_encrypt('user@example.com', 'server_master_kms_key')
);

-- রিড করার সময় ডিক্রিপ্ট করুন
SELECT 
    id,
    pgp_sym_decrypt(email_encrypted::bytea, 'server_master_kms_key') as email
FROM users;
```

### ৩.২ অ্যাপ্লিকেশন লেয়ার এনক্রিপশন (Python Fernet / AES-GCM)

```python
from cryptography.fernet import Fernet

class EncryptionService:
    def __init__(self, key: bytes):
        self.cipher = Fernet(key)
    
    def encrypt(self, plain_text: str) -> str:
        return self.cipher.encrypt(plain_text.encode('utf-8')).decode('utf-8')
    
    def decrypt(self, cipher_text: str) -> str:
        return self.cipher.decrypt(cipher_text.encode('utf-8')).decode('utf-8')

# ব্যবহার:
data_key = Fernet.generate_key()
service = EncryptionService(data_key)
cipher = service.encrypt("sensitive_credit_card_data")
original = service.decrypt(cipher)
```

### ৩.৩ ক্লাউড কি ম্যানেজমেন্ট সার্ভিস (AWS KMS / GCP Cloud KMS)

```yaml
# AWS KMS কাস্টমার ম্যানেজড কি (CMK)
resources:
  - type: AWS::KMS::Key
    properties:
      Description: "কোর ডেটাবেস ও PII ডেটা এনক্রিপশন কি"
      EnableKeyRotation: true # বাৎসরিক স্বয়ংক্রিয় রোটেশন
      KeyPolicy:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              AWS: "arn:aws:iam::123456789012:role/ProductionAppRole"
            Action:
              - kms:Encrypt
              - kms:Decrypt
              - kms:GenerateDataKey
            Resource: "*"
```

---

## ৪. এনভেলপ এনক্রিপশন এবং কি রোটেশন (Envelope Encryption & Key Rotation)

### ৪.১ আর্কিটেকচারাল প্যাটার্ন

```
KMS Master Key (CMK) - কখনো KMS-এর বাইরে বের হয় না
    ↓ KMS Encrypts
Data Encryption Key (DEK) - মেমোরিতে তৈরি হয়
    ↓ লোকাল CPU দিয়ে এনক্রিপ্ট করে
Database Payload (প্রকৃত সংবেদনশীল ডেটা)

কি রোটেশন প্রক্রিয়া (প্রতি ৯০ দিন অন্তর):
১. KMS থেকে নতুন ডেটা কি (DEK) তৈরি করা হয়
২. নতুন ডেটাগুলো নতুন DEK দিয়ে এনক্রিপ্ট হয়
৩. পুরাতন DEK মেমোরি থেকে মুছে ফেলা হয় তবে KMS-এ আর্কাইভ থাকে যাতে পুরাতন ডেটা পড়া যায়
```

### ৪.২ পাইথনে এনভেলপ এনক্রিপশন বাস্তবায়ন

```python
class EnvelopeEncryption:
    def __init__(self, kms_client, master_key_id: str):
        self.kms = kms_client
        self.master_key_id = master_key_id
    
    def generate_envelope_key(self):
        # KMS থেকে প্লেয়িনটেক্সট DEK এবং এনক্রিপ্টেড DEK আনুন
        response = self.kms.generate_data_key(
            KeyId=self.master_key_id,
            KeySpec='AES_256'
        )
        plain_dek = response['Plaintext']
        encrypted_dek = response['CiphertextBlob']
        
        # এনক্রিপ্ট শেষ হলে মেমোরি থেকে plain_dek ফেলে দিন
        return plain_dek, encrypted_dek
    
    def decrypt_envelope(self, encrypted_dek: bytes, encrypted_payload: bytes):
        # প্রথমে KMS দিয়ে DEK ডিক্রিপ্ট করুন
        response = self.kms.decrypt(CiphertextBlob=encrypted_dek)
        dek = response['Plaintext']
        
        # উদ্ধারকৃত DEK দিয়ে ডেটা ডিক্রিপ্ট করুন
        cipher = Fernet(dek)
        return cipher.decrypt(encrypted_payload)
```

---

## ৫. ক্রিপ্টোগ্রাফিক অ্যালগরিদম নির্বাচন গাইড (Algorithm Selection)

| ব্যবহারের ক্ষেত্র | প্রস্তাবিত অ্যালগরিদম | কারণ ও নোটস |
|---|---|---|
| **সিমেট্রিক এনক্রিপশন (Symmetric)** | **AES-256-GCM** | ইন্টিগ্রিটি ও কনফিডেন্সিয়ালিটি উভয়ই নিশ্চিত করে (AEAD) |
| **অ্যাসিমেট্রিক এনক্রিপশন (Asymmetric)** | **RSA-4096 বা ECDSA (P-256/P-384)** | ডিজিটাল সিগনেচার ও কি-এক্সচেঞ্জ |
| **পাসওয়ার্ড হ্যাশিং** | **Argon2id বা bcrypt** | মেমোরি-হার্ড এবং GPU ব্রুটফোর্স রেজিস্ট্যান্ট |
| **ডেটা ইন্টিগ্রিটি / চেকসাম** | **SHA-256 বা BLAKE3** | ক্রিপ্টোগ্রাফিক হ্যাশিং |
| **নেটওয়ার্ক ট্রাফিকের জন্য** | **TLS 1.3** | ফাস্টার ১-RTT হ্যান্ডশেক এবং শক্তিশালী সাইফার স্যুট |

---

## ৬. ইন্টারভিউ প্রশ্নোত্তর (Interview Questions)

### Q: নেটওয়ার্কে TLS থাকা সত্ত্বেও কেন ডেটাবেসে আলাদাভাবে এনক্রিপশন (At Rest) প্রয়োজন?
**A**:
- **TLS** কেবল দুটি সার্ভারের মধ্যবর্তী নেটওয়ার্ক ক্যাবল ও রাউটারে ডেটা চুরি (Eavesdropping / Man-in-the-Middle) ঠেকায়। কিন্তু ডেটা যখন সার্ভারে রিসিভ হয় তখন তা মেমোরি ও ডিস্কে প্লেইনটেক্সট থাকে।
- **Encryption At Rest** সার্ভারের ফিজিক্যাল ডিস্ক চুরি হওয়া, ক্লাউড স্ন্যাপশট এক্সপোজ হওয়া বা ডেটাবেস ব্যাকআপ ফাইল লিক হলেও ডেটা সম্পূর্ণ অপাঠ্য রাখা নিশ্চিত করে।

### Q: কী ম্যানেজমেন্টে (Key Management) হার্ডকোডিং এড়াতে কী করবেন?
**A**:
- সোর্স কোড বা কনফিগ ফাইলে কখনো কোনো সিক্রেট বা ক্রিপ্টোগ্রাফিক কি রাখা যাবে না।
- ক্লাউড নেটিভ KMS (AWS KMS, Google Cloud KMS) অথবা HashiCorp Vault ব্যবহার করে IAM রোলের মাধ্যমে রানটাইমে অথেনটিকেটেড হয়ে এনভেলপ এনক্রিপশন প্রয়োগ করতে হবে।

---

## ৭. ইন্টারভিউ ন্যারেটিভ (Interview Narrative)

> "আমাদের আর্কিটেকচারে ডিফেন্স-ইন-ডেপথ (Defense-in-Depth) নিশ্চিত করতে আমরা মাল্টি-টায়ার্ড এনক্রিপশন বাস্তবায়ন করব। ট্রানজিট লেয়ারে সমস্ত বাহ্যিক ট্র্যাফিকের জন্য HSTS সহ কঠোর TLS 1.3 কার্যকর থাকবে এবং অভ্যন্তরীণ মাইক্রোসার্ভিস চেইনে Istio সার্ভিস মেশের মাধ্যমে mTLS (Mutual TLS) জিরো-ট্রাস্ট এনক্রিপশন চলবে। ডেটাবেস ও স্টোরেজ স্তরে আমরা এনভেলপ এনক্রিপশন (Envelope Encryption) মডেল মেনে চলব: AES-256-GCM দিয়ে ফিল্ড-লেভেলে গ্রাহকের সংবেদনশীল ডেটা এনক্রিপ্ট করা হবে এবং ডেটা কি (DEK)-গুলো AWS KMS-এর মাস্টার কি দিয়ে সুরক্ষিত থাকবে। ক্লাউড KMS-এ প্রতি ৯০ দিনে স্বয়ংক্রিয় কি রোটেশন চালু থাকবে যাতে কোনো কি কম্প্রোমাইজ হলেও ব্যাকডেটেড ডেটার ক্ষতি ন্যূনতম হয়।"
