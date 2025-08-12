# 🔐 Required Credentials & Information for Urban Assembly Project

## 📋 **What We Need from Client**

To fully deploy and run the Urban Assembly CounselorGPT project, please provide the following credentials and information:

---

## 🔑 **1. Google OAuth Credentials (REQUIRED)**

### **What we need:**

```
GOOGLE_CLIENT_ID=your-google-client-id-here
GOOGLE_CLIENT_SECRET=your-google-client-secret-here
```

### **How client can get these:**

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable **Google+ API** and **Google OAuth2 API**
4. Go to **Credentials** → **Create Credentials** → **OAuth 2.0 Client IDs**
5. Configure OAuth consent screen
6. Set authorized origins and redirect URIs:

   ```
   Authorized JavaScript origins:
   - http://localhost:3000 (for development)
   - https://your-production-domain.com (for production)

   Authorized redirect URIs:
   - http://localhost:3000/api/auth/callback/google (for development)
   - https://your-production-domain.com/api/auth/callback/google (for production)
   ```

**Priority**: ⭐⭐⭐ **CRITICAL** - Without this, users cannot log in

---

## 🤖 **2. OpenAI API Credentials (REQUIRED)**

### **What we need:**

```
OPENAI_API_KEY=sk-your-openai-api-key-here
GPT_KEY_UA=sk-your-openai-api-key-here  # Same as above, used in R server
```

### **How client can get these:**

1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Create account or log in
3. Go to **API Keys** section
4. Create new secret key
5. Set up billing (required for API usage)

**Priority**: ⭐⭐⭐ **CRITICAL** - Core AI functionality won't work without this

---

## 🔍 **3. Pinecone Vector Database Credentials (REQUIRED)**

### **What we need:**

```
PINECONE_API_KEY=your-pinecone-api-key-here
PINECONE_ENV=your-pinecone-environment-here
```

### **How client can get these:**

1. Go to [Pinecone](https://www.pinecone.io/)
2. Create account and project
3. Get API key from dashboard
4. Note the environment name (e.g., "us-west1-gcp")

**Priority**: ⭐⭐⭐ **CRITICAL** - School/career recommendations won't work without this

---

## 🗄️ **4. Production Database Credentials (REQUIRED for Production)**

### **What we need:**

```
POSTGRES_PRISMA_URL=postgresql://username:password@host:port/database
POSTGRES_URL_NON_POOLING=postgresql://username:password@host:port/database
```

### **Options for client:**

1. **Vercel Postgres** (Recommended - integrates with Next.js deployment)
2. **Neon** (Serverless PostgreSQL)
3. **AWS RDS**
4. **Google Cloud SQL**
5. **Existing PostgreSQL server**

**Priority**: ⭐⭐⭐ **CRITICAL** - App cannot store user data without database

---

## ☁️ **5. Cloud Infrastructure Information (REQUIRED for Full Deployment)**

### **Google Cloud Platform Setup:**

The middleware services need to be deployed on Google Cloud Functions. We need:

```
- Google Cloud Project ID
- Service account credentials (JSON file)
- Compute Engine VM details (for R server)
```

### **How client can provide:**

1. Create Google Cloud Project
2. Enable required APIs:
   - Cloud Functions API
   - Compute Engine API
   - Cloud Build API
3. Create service account with appropriate permissions
4. Download service account JSON file

**Priority**: ⭐⭐ **HIGH** - Required for middleware and R server deployment

---

## 🔒 **6. Security Configuration (RECOMMENDED)**

### **Custom Security Tokens:**

Replace hardcoded tokens with secure environment variables:

```
AI_API_TOKEN=generate-secure-random-token-here
AUTH_TOKEN=generate-secure-random-token-here
NEXTAUTH_SECRET=generate-secure-random-secret-here
```

### **How to generate:**

```bash
# Use openssl to generate secure tokens
openssl rand -base64 32
```

**Priority**: ⭐⭐ **HIGH** - Security best practice

---

## 📊 **7. Data Import (OPTIONAL but RECOMMENDED)**

### **School and Career Data:**

The system needs comprehensive data for recommendations:

1. **School Database**: University/college information
2. **Career Database**: Job market data, salary information
3. **Fields of Study**: Academic program data

### **What client should provide:**

- Access to existing educational databases
- Data sources for school information
- Career/job market data sources
- Or budget for data licensing

**Priority**: ⭐ **MEDIUM** - System works with sample data, but recommendations improve with real data

---

## 🚀 **8. Deployment Information**

### **Domain and Hosting:**

```
- Production domain name
- SSL certificate preferences
- CDN requirements
- Expected user load/traffic
```

### **Monitoring and Logging:**

```
- Error tracking preferences (Sentry, LogRocket, etc.)
- Analytics requirements (Google Analytics, etc.)
- Performance monitoring needs
```

**Priority**: ⭐ **MEDIUM** - Can be configured after core functionality

---

## 📧 **Information Request Template for Client**

```
Subject: Required Credentials for Urban Assembly CounselorGPT Deployment

Hi [Client Name],

To complete the setup and deployment of the Urban Assembly CounselorGPT project,
we need the following credentials and information:

CRITICAL (Required for basic functionality):
☐ Google OAuth Client ID and Secret
☐ OpenAI API Key
☐ Pinecone API Key and Environment
☐ Production Database Connection String

HIGH PRIORITY (Required for full deployment):
☐ Google Cloud Project details
☐ Custom security tokens
☐ Production domain information

OPTIONAL (Enhances functionality):
☐ Educational data sources
☐ Monitoring/analytics preferences

Please provide these at your earliest convenience. We can assist with setting up
any of these services if needed.

Best regards,
[Your Name]
```

---

## ⚡ **Quick Start Option**

If the client wants to see the system working immediately, we can start with:

1. **Free tier accounts** for all services
2. **Sample data** for schools/careers
3. **Local development setup** for testing
4. **Gradual production deployment** as credentials become available

This allows incremental setup while maintaining development momentum.

---

## 🛠️ **What We Can Set Up**

**With client credentials, we can handle:**

- Complete environment configuration
- Database setup and migrations
- API integrations
- Security implementation
- Deployment automation
- Testing and validation

**The client only needs to provide the credentials - we handle all technical implementation.**
