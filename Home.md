# Finora - System Design Document

## Executive Summary

Finora is an AI-driven SMB equipment financing platform that streamlines the application, review, and funding process for small and medium-sized businesses. The platform connects borrowers, equipment vendors, funders (lenders), and administrators in a secure, role-based workflow.

**Version:** 1.0
**Last Updated:** October 1, 2025
**Status:** Production Ready

---

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer (React)                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Borrower │  │  Vendor  │  │  Funder  │  │  Admin   │   │
│  │   SPA    │  │   SPA    │  │   SPA    │  │   SPA    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              Supabase Backend Services                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Authentication & Authorization              │  │
│  │              (Supabase Auth + RLS)                    │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         PostgreSQL Database (Row-Level Security)      │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Storage (Document Management)                 │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Edge Functions (Business Logic)               │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              External Integrations (Future)                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ DocuSign │  │  Plaid   │  │  Credit  │  │   OCR    │   │
│  │   API    │  │   API    │  │ Bureaus  │  │ Services │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

**Frontend:**
- React 18 with TypeScript
- React Router v7 for routing
- Tailwind CSS for styling
- Lucide React for icons
- Vite for build tooling

**Backend:**
- Supabase (PostgreSQL 15+)
- Supabase Auth (email/password authentication)
- Supabase Storage (document management)
- Supabase Edge Functions (Deno runtime)

**Infrastructure:**
- Hosting: Netlify/Vercel (static hosting)
- Database: Supabase Cloud
- CDN: Built-in with hosting provider

---

## 2. Database Architecture

### 2.1 Entity Relationship Diagram

```
┌──────────────┐        ┌──────────────┐        ┌──────────────┐
│   profiles   │◄──────┤ applications │──────►│   lenders    │
│              │        │              │        │              │
│ - id (PK)    │        │ - id (PK)    │        │ - id (PK)    │
│ - role       │        │ - borrower_id│        │ - name       │
│ - full_name  │        │ - vendor_id  │        │ - min_amount │
│ - phone      │        │ - status     │        │ - max_amount │
│ - created_at │        │ - business_* │        │ - active     │
└──────────────┘        │ - equipment_*│        └──────────────┘
       │                └──────────────┘               │
       │                       │                       │
       │                       ▼                       │
       │                ┌──────────────┐               │
       │                │  documents   │               │
       │                │              │               │
       │                │ - id (PK)    │               │
       │                │ - app_id (FK)│               │
       │                │ - type       │               │
       │                │ - file_url   │               │
       │                │ - status     │               │
       │                └──────────────┘               │
       │                       │                       │
       └───────────────────────┼───────────────────────┘
                               ▼
                        ┌──────────────┐
                        │   routing    │
                        │              │
                        │ - id (PK)    │
                        │ - app_id (FK)│
                        │ - lender_id  │
                        │ - status     │
                        │ - routed_by  │
                        └──────────────┘
                               │
                               ▼
                        ┌──────────────┐
                        │  decisions   │
                        │              │
                        │ - id (PK)    │
                        │ - app_id (FK)│
                        │ - routing_id │
                        │ - status     │
                        │ - amount     │
                        │ - rate       │
                        └──────────────┘
```

### 2.2 Core Tables

#### profiles
User accounts with role-based access control.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key (linked to auth.users) |
| role | user_role | borrower, vendor, admin, analyst, funder |
| full_name | text | User's full name |
| phone | text | Contact phone number |
| company_name | text | Company name (for vendors) |
| created_at | timestamptz | Account creation timestamp |

#### applications
Core application/deal records tracking financing requests.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| borrower_id | uuid | Reference to borrower profile (nullable) |
| vendor_id | uuid | Reference to vendor profile (nullable) |
| status | application_status | Current workflow status |
| business_name | text | Legal business name |
| ein | text | Employer Identification Number |
| business_address | text | Physical business address |
| time_in_business | integer | Years in operation |
| annual_revenue | numeric | Annual gross revenue |
| equipment_type | text | Type of equipment being financed |
| equipment_cost | numeric | Total equipment cost |
| equipment_description | text | Detailed equipment description |
| current_step | integer | Form wizard progress (1-4) |
| bank_name | text | Primary banking institution |
| bank_verified | boolean | Bank account verification status |
| submitted_at | timestamptz | Application submission timestamp |
| created_at | timestamptz | Record creation timestamp |

**Application Status Workflow:**
1. `draft` - Initial state, being filled out
2. `submitted` - Submitted by vendor or borrower
3. `documents_pending` - Awaiting document upload
4. `documents_uploaded` - Documents uploaded by borrower
5. `in_review` - Under admin review
6. `routed` - Sent to funder(s)
7. `under_evaluation` - Being reviewed by funder
8. `approved` - Approved by funder
9. `declined` - Rejected by funder
10. `funded` - Funding disbursed

#### documents
Document uploads and metadata management.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| application_id | uuid | Reference to application |
| document_type | document_type | bank_statement, id, invoice, tax_return, vendor_quote, other |
| file_name | text | Original file name |
| file_url | text | Supabase Storage URL |
| file_size | bigint | File size in bytes |
| mime_type | text | MIME type |
| status | document_status | pending, verified, rejected |
| uploaded_by | uuid | User who uploaded |
| verified_by | uuid | User who verified |
| verified_at | timestamptz | Verification timestamp |
| rejection_reason | text | Reason if rejected |
| metadata | jsonb | Additional metadata |
| created_at | timestamptz | Upload timestamp |

#### lenders
Funding partners in the network.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| name | text | Lender name |
| description | text | Lender description |
| min_amount | numeric | Minimum loan amount |
| max_amount | numeric | Maximum loan amount |
| min_credit_score | integer | Minimum credit score requirement |
| active | boolean | Whether lender is accepting applications |
| created_at | timestamptz | Record creation timestamp |

#### routing
Application routing to lenders/funders.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| application_id | uuid | Reference to application |
| lender_id | uuid | Reference to lender/funder |
| status | routing_status | sent, reviewing, approved, declined |
| routed_by | uuid | Admin who routed |
| notes | text | Routing notes |
| sent_at | timestamptz | When application was sent |
| created_at | timestamptz | Record creation timestamp |

#### decisions
Final lending decisions with terms.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| application_id | uuid | Reference to application |
| routing_id | uuid | Reference to routing record |
| lender_id | uuid | Reference to lender |
| status | decision_status | approved, declined |
| approved_amount | numeric | Approved loan amount |
| interest_rate | numeric | Annual interest rate (%) |
| term_months | integer | Loan term in months |
| decline_reason | text | Reason if declined |
| decided_by | uuid | Funder who made decision |
| decided_at | timestamptz | Decision timestamp |
| created_at | timestamptz | Record creation timestamp |

#### notifications
In-app notification system.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| user_id | uuid | Recipient user |
| application_id | uuid | Related application (optional) |
| type | text | Notification type |
| title | text | Notification title |
| message | text | Notification message |
| read | boolean | Whether user has read notification |
| created_at | timestamptz | Notification timestamp |

#### invitations
Vendor-initiated borrower invitations.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| vendor_id | uuid | Vendor who sent invitation |
| borrower_email | text | Invited borrower email |
| full_name | text | Borrower full name |
| phone | text | Borrower phone number |
| application_id | uuid | Linked application |
| status | text | pending, accepted, expired, cancelled |
| token | text | Unique invitation token |
| invited_by | uuid | User who created invitation |
| expires_at | timestamptz | Invitation expiration |
| accepted_at | timestamptz | When invitation was accepted |
| created_at | timestamptz | Invitation creation timestamp |

#### Additional Supporting Tables:
- **document_checklists** - Document requirements per application
- **disclosures** - Legal disclosures and consent forms
- **esignatures** - Electronic signature tracking (DocuSign integration)
- **packages** - Document packages for lender submission
- **compliance_logs** - Audit trail for compliance
- **messages** - Internal messaging between roles

### 2.3 Row Level Security (RLS)

All tables have RLS enabled with role-based policies:

**Profiles Table:**
- Users can read their own profile
- Users can update their own profile
- Users can view borrower profiles (for vendor deal submission)

**Applications Table:**
- Borrowers can read/update their own applications
- Vendors can read/update applications they submitted
- Admins and analysts can read/update all applications
- Funders can read applications routed to them

**Documents Table:**
- Borrowers can upload documents to their applications
- Admins and funders can view/verify documents
- Users can only access documents for applications they're authorized to view

**Routing & Decisions:**
- Admins can create routing records
- Funders can view routing records for their lender
- Funders can create decisions for routed applications

**Notifications:**
- Users can only read their own notifications
- System can insert notifications for any user

---

## 3. Application Workflow

### 3.1 Complete User Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    VENDOR INITIATES                          │
└─────────────────────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 1. Vendor submits deal with borrower details │
    │    - Business information                     │
    │    - Equipment details                        │
    │    - Borrower contact info                    │
    └──────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 2. System creates application                 │
    │    - Status: submitted                        │
    │    - Creates invitation for borrower          │
    │    - Sends notification to borrower           │
    └──────────────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  BORROWER COMPLETES                          │
└─────────────────────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 3. Borrower signs up or logs in               │
    │    - Creates account with matching email      │
    │    - Auto-links to pending applications       │
    └──────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 4. Borrower uploads required documents        │
    │    - Bank statements                          │
    │    - Tax returns                              │
    │    - Business license                         │
    │    - Equipment quote                          │
    │    - ID verification                          │
    │    Status: documents_uploaded                 │
    └──────────────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                   ADMIN REVIEWS                              │
└─────────────────────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 5. Admin reviews application                  │
    │    - Verifies each document                   │
    │    - Checks business information              │
    │    - Validates equipment details              │
    │    Status: in_review                          │
    └──────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 6. Admin routes to funder(s)                  │
    │    - Selects appropriate funder               │
    │    - Adds routing notes                       │
    │    - Creates routing record                   │
    │    Status: routed                             │
    └──────────────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  FUNDER DECIDES                              │
└─────────────────────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 7. Funder evaluates application               │
    │    - Reviews all documents                    │
    │    - Assesses risk                            │
    │    - Determines terms                         │
    │    Status: under_evaluation                   │
    └──────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 8. Funder makes decision                      │
    │    APPROVED:                                  │
    │    - Approved amount                          │
    │    - Interest rate                            │
    │    - Term (months)                            │
    │    Status: approved                           │
    │                                               │
    │    DECLINED:                                  │
    │    - Decline reason                           │
    │    Status: declined                           │
    └──────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 9. All parties notified of decision           │
    │    - Borrower receives notification           │
    │    - Vendor receives notification             │
    │    - Admin receives notification              │
    └──────────────────────────────────────────────┘
                           ▼
    ┌──────────────────────────────────────────────┐
    │ 10. If approved: Generate documents           │
    │     - Loan agreement (future: DocuSign)       │
    │     - Disclosures                             │
    │     Status: funded (after signing)            │
    └──────────────────────────────────────────────┘
```

### 3.2 User Roles and Permissions

#### Borrower Role
**Access:**
- View own applications
- Create new applications
- Upload documents
- View notifications
- Track application status

**Cannot:**
- View other borrowers' data
- Access admin functions
- Route applications
- Make funding decisions

#### Vendor Role
**Access:**
- Submit deals on behalf of customers
- View submitted deals in pipeline
- Track deal statuses
- View performance metrics
- Communicate with admin

**Cannot:**
- View other vendors' deals
- Access borrower financial data
- Route applications
- Make funding decisions

#### Admin/Analyst Role
**Access:**
- View all applications
- Review and verify documents
- Route applications to funders
- Communicate with all parties
- View compliance logs
- Manage lenders

**Cannot:**
- Make final funding decisions (funders only)
- Approve/decline without routing

#### Funder Role
**Access:**
- View applications routed to them
- Review all documents
- Make funding decisions (approve/decline)
- Set loan terms
- View their decision history

**Cannot:**
- View applications not routed to them
- Route applications
- Access other funders' data

---

## 4. Security Architecture

### 4.1 Authentication

**Method:** Supabase Auth with email/password

**Features:**
- JWT-based session management
- Secure password hashing (bcrypt)
- Session timeout and refresh tokens
- Protected routes on frontend

**User Registration Flow:**
1. User submits email, password, full name, and role
2. Supabase creates auth.users record
3. Database trigger creates profiles record
4. User receives session token
5. Frontend redirects to role-specific dashboard

### 4.2 Authorization

**Row Level Security (RLS):**
- Every table has RLS enabled
- Policies check auth.uid() for ownership
- Role-based access through profile.role
- Data isolation between users

**Policy Examples:**
```sql
-- Users can read their own profile
CREATE POLICY "Users can read own profile"
  ON profiles FOR SELECT
  TO authenticated
  USING (auth.uid() = id);

-- Borrowers can only see their applications
CREATE POLICY "Borrowers view own applications"
  ON applications FOR SELECT
  TO authenticated
  USING (borrower_id = auth.uid());

-- Admins can view all applications
CREATE POLICY "Admins view all applications"
  ON applications FOR SELECT
  TO authenticated
  USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid()
      AND role IN ('admin', 'analyst')
    )
  );
```

### 4.3 Data Security

**Encryption:**
- Data in transit: TLS 1.3
- Data at rest: AES-256 encryption (Supabase default)
- Passwords: bcrypt hashing

**Document Storage:**
- Files stored in Supabase Storage
- Private bucket with access control
- Pre-signed URLs for temporary access
- File type and size validation

**Sensitive Data:**
- EIN (Employer Identification Number) stored encrypted
- Bank account information (when added) encrypted
- PII (Personally Identifiable Information) access logged

### 4.4 Compliance

**Audit Trail:**
- All critical actions logged in compliance_logs table
- IP address and timestamp captured
- User actions tracked
- Immutable log records

**Data Retention:**
- Applications: 7 years (financial record requirement)
- Documents: 7 years
- Audit logs: 10 years
- Soft delete for user data (GDPR compliance)

---

## 5. Frontend Architecture

### 5.1 Component Structure

```
src/
├── components/
│   ├── ui/                    # Reusable UI components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Card.tsx
│   │   ├── StatusBadge.tsx
│   │   ├── ProgressIndicator.tsx
│   │   └── Header.tsx
│   ├── documents/             # Document management
│   │   ├── DocumentUpload.tsx
│   │   ├── DocumentList.tsx
│   │   ├── DocumentChecklist.tsx
│   │   └── AdminDocumentVerification.tsx
│   ├── notifications/         # Notification system
│   │   ├── NotificationBell.tsx
│   │   └── NotificationList.tsx
│   ├── admin/                 # Admin-specific components
│   │   └── RoutingInterface.tsx
│   └── ProtectedRoute.tsx     # Route protection
├── contexts/
│   └── AuthContext.tsx        # Authentication state
├── lib/
│   ├── supabase.ts            # Supabase client
│   ├── documents.ts           # Document utilities
│   └── notifications.ts       # Notification utilities
├── pages/
│   ├── auth/                  # Authentication pages
│   │   ├── Login.tsx
│   │   └── Register.tsx
│   ├── borrower/              # Borrower pages
│   │   ├── BorrowerDashboard.tsx
│   │   ├── ApplicationForm.tsx
│   │   ├── ApplicationView.tsx
│   │   └── Documents.tsx
│   ├── vendor/                # Vendor pages
│   │   ├── VendorDashboard.tsx
│   │   ├── SubmitDeal.tsx
│   │   └── DealView.tsx
│   ├── admin/                 # Admin pages
│   │   ├── AdminDashboard.tsx
│   │   └── ApplicationReview.tsx
│   └── funder/                # Funder pages
│       ├── FunderDashboard.tsx
│       └── FunderApplicationView.tsx
├── App.tsx                    # Main app with routing
└── main.tsx                   # Entry point
```

### 5.2 State Management

**Authentication State:**
- Managed by AuthContext
- Provides: user, profile, signIn, signUp, signOut
- Persisted via Supabase session

**Local State:**
- React useState for form inputs
- Component-level state for UI
- No global state management library needed

**Server State:**
- Fetched directly from Supabase
- Real-time updates via Supabase subscriptions (future)
- Optimistic updates for better UX

### 5.3 Routing

**Protected Routes:**
- `/borrower/*` - Requires borrower role
- `/vendor/*` - Requires vendor role
- `/admin/*` - Requires admin or analyst role
- `/funder/*` - Requires funder role

**Public Routes:**
- `/login`
- `/register`
- `/setup` (one-time setup)

**Route Guards:**
- Check authentication status
- Verify user role
- Redirect unauthorized access to login

---

## 6. Design System

### 6.1 Color Palette

**Primary Colors:**
- Blue 600: `#2563EB` (Primary actions, headers)
- Blue 700: `#1D4ED8` (Hover states)
- Blue 50: `#EFF6FF` (Light backgrounds)

**Status Colors:**
- Green 600: `#16A34A` (Success, approved)
- Yellow 500: `#EAB308` (Warning, pending)
- Red 600: `#DC2626` (Danger, declined)
- Gray 600: `#4B5563` (Neutral, info)

**Neutral Colors:**
- Gray 50-900 scale for text, borders, backgrounds

### 6.2 Typography

**Font Family:** Inter (system fallback)

**Font Sizes:**
- Headings: 2.25rem, 1.875rem, 1.5rem, 1.25rem
- Body: 1rem (16px)
- Small: 0.875rem (14px)
- Tiny: 0.75rem (12px)

**Font Weights:**
- Regular: 400
- Medium: 500
- Semibold: 600
- Bold: 700

### 6.3 Spacing System

**8px Base Grid:**
- xs: 0.5rem (8px)
- sm: 1rem (16px)
- md: 1.5rem (24px)
- lg: 2rem (32px)
- xl: 3rem (48px)

### 6.4 Components

**Button Variants:**
- Primary: Blue background, white text
- Secondary: White background, blue text, blue border
- Success: Green background, white text
- Danger: Red background, white text
- Ghost: Transparent, hover effect

**Status Badges:**
- Draft: Gray
- Submitted: Blue
- In Review: Yellow
- Approved: Green
- Declined: Red
- Funded: Green with checkmark

**Cards:**
- White background
- Shadow: 0 1px 3px rgba(0,0,0,0.1)
- Border radius: 0.5rem
- Padding: 1.5rem

---

## 7. API Design

### 7.1 Supabase Client Operations

**Authentication:**
```typescript
// Sign up
const { error } = await supabase.auth.signUp({
  email, password,
  options: { data: { full_name, role } }
});

// Sign in
const { error } = await supabase.auth.signInWithPassword({
  email, password
});

// Sign out
await supabase.auth.signOut();
```

**Database Operations:**
```typescript
// Fetch applications (RLS enforced)
const { data, error } = await supabase
  .from('applications')
  .select('*')
  .order('created_at', { ascending: false });

// Insert application
const { data, error } = await supabase
  .from('applications')
  .insert({
    borrower_id,
    vendor_id,
    business_name,
    equipment_type,
    equipment_cost,
    status: 'submitted'
  })
  .select()
  .single();

// Update application
const { error } = await supabase
  .from('applications')
  .update({ status: 'in_review' })
  .eq('id', applicationId);
```

**File Upload:**
```typescript
// Upload document
const { data, error } = await supabase.storage
  .from('documents')
  .upload(`${applicationId}/${fileName}`, file);

// Get public URL
const { data } = supabase.storage
  .from('documents')
  .getPublicUrl(filePath);
```

### 7.2 Edge Functions

**Current Functions:**
- `docusign-send` - Send documents for e-signature
- `docusign-webhook` - Handle DocuSign webhook events

**Future Functions:**
- Credit bureau integration
- Bank verification (Plaid)
- OCR document processing
- Automated risk scoring

---

## 8. Performance Optimization

### 8.1 Frontend Performance

**Code Splitting:**
- Route-based code splitting via React.lazy()
- Lazy load heavy components
- Separate vendor bundle

**Image Optimization:**
- Use appropriate image formats (WebP)
- Lazy load images below fold
- Compress images before upload

**Caching Strategy:**
- Service worker for offline support (future)
- Cache API responses in browser
- Use SWR pattern for data fetching

### 8.2 Database Performance

**Indexes:**
```sql
-- Application lookups
CREATE INDEX idx_applications_borrower ON applications(borrower_id);
CREATE INDEX idx_applications_vendor ON applications(vendor_id);
CREATE INDEX idx_applications_status ON applications(status);

-- Document lookups
CREATE INDEX idx_documents_application ON documents(application_id);

-- Routing lookups
CREATE INDEX idx_routing_application ON routing(application_id);
CREATE INDEX idx_routing_lender ON routing(lender_id);
```

**Query Optimization:**
- Use `maybeSingle()` instead of `single()` to avoid errors
- Select only needed columns
- Use compound indexes for complex queries
- Implement pagination for large datasets

---

## 9. Monitoring and Observability

### 9.1 Logging

**Application Logs:**
- Frontend: Console logs (development), error tracking (production)
- Backend: Supabase logs
- Compliance: compliance_logs table

**Error Tracking:**
- Frontend errors captured and logged
- Network errors with retry logic
- User-friendly error messages

### 9.2 Metrics

**Business Metrics:**
- Number of applications by status
- Average time to funding
- Approval rate by funder
- Document verification time

**Technical Metrics:**
- API response times
- Database query performance
- Storage usage
- Authentication success rate

---

## 10. Deployment Architecture

### 10.1 Environment Setup

**Development:**
- Local Vite dev server: `npm run dev`
- Supabase local development (optional)
- Environment variables in `.env`

**Staging:**
- Netlify/Vercel preview deployment
- Separate Supabase project
- Environment variables in platform

**Production:**
- Netlify/Vercel production deployment
- Production Supabase project
- Environment variables in platform
- Custom domain

### 10.2 CI/CD Pipeline

**Build Process:**
1. Run TypeScript type checking: `npm run typecheck`
2. Run linter: `npm run lint`
3. Build production bundle: `npm run build`
4. Deploy to hosting platform

**Database Migrations:**
1. Write migration in `supabase/migrations/`
2. Test locally
3. Apply to staging
4. Apply to production (after verification)

### 10.3 Environment Variables

```bash
# Supabase Configuration
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

---

## 11. Future Enhancements

### 11.1 Phase 2 Features

**AI-Powered Routing:**
- Machine learning model for optimal lender matching
- Automated risk scoring
- Predictive approval rates

**Enhanced Integrations:**
- DocuSign for e-signatures (infrastructure ready)
- Plaid for bank verification
- Credit bureau APIs (Experian, Equifax, TransUnion)
- OCR for document verification

**Borrower Invitation UI:**
- Email notifications with invitation links
- Invitation acceptance workflow
- Invitation expiry handling

### 11.2 Phase 3 Features

**Mobile Application:**
- React Native mobile app
- Push notifications
- Mobile document scanning

**Advanced Analytics:**
- Interactive dashboards
- Predictive analytics
- Performance reporting

**Multi-State Compliance:**
- State-specific disclosures
- Automated compliance checking
- Regulatory reporting

---

## 12. Security Considerations

### 12.1 OWASP Top 10 Mitigation

**Injection Attacks:**
- Parameterized queries via Supabase
- Input validation on frontend and backend
- SQL injection prevented by RLS

**Broken Authentication:**
- Secure password requirements
- JWT token expiration
- Session management via Supabase

**Sensitive Data Exposure:**
- Encrypted data at rest and in transit
- RLS prevents unauthorized data access
- PII logged for compliance

**XML External Entities (XXE):**
- No XML parsing in application
- JSON for all API communication

**Broken Access Control:**
- RLS on all tables
- Role-based access control
- Frontend route protection

**Security Misconfiguration:**
- Environment variables for secrets
- No exposed API keys
- Secure headers configured

**Cross-Site Scripting (XSS):**
- React escapes output by default
- Content Security Policy headers
- Input sanitization

**Insecure Deserialization:**
- No serialized object handling
- JSON parsing only

**Using Components with Known Vulnerabilities:**
- Regular dependency updates
- Automated security scanning
- npm audit checks

**Insufficient Logging & Monitoring:**
- Comprehensive audit logging
- Error tracking
- User action monitoring

### 12.2 Data Privacy

**GDPR Compliance:**
- Data minimization
- Right to access
- Right to deletion
- Data portability
- Privacy by design

**CCPA Compliance:**
- Data disclosure
- Opt-out rights
- Non-discrimination

---

## 13. Support and Maintenance

### 13.1 Backup Strategy

**Database Backups:**
- Automated daily backups (Supabase)
- Point-in-time recovery
- 30-day retention

**Document Storage:**
- Automated backups (Supabase Storage)
- Geo-redundant storage
- Version control

### 13.2 Disaster Recovery

**RTO (Recovery Time Objective):** 4 hours
**RPO (Recovery Point Objective):** 1 hour

**Recovery Procedures:**
1. Restore database from backup
2. Restore storage from backup
3. Deploy last known good application version
4. Verify data integrity
5. Resume operations

---

## 14. Glossary

**Terms:**
- **Borrower:** Business owner seeking equipment financing
- **Vendor:** Equipment dealer submitting deals on behalf of customers
- **Funder:** Lending partner who provides financing
- **Admin/Analyst:** Back-office staff managing applications
- **Application:** Financing request record
- **Deal:** Vendor-submitted financing opportunity
- **Routing:** Process of sending application to funder
- **RLS:** Row Level Security (database security feature)
- **JWT:** JSON Web Token (authentication token)
- **EIN:** Employer Identification Number

---

## 15. Appendix

### 15.1 Database Enums

```sql
-- User roles
CREATE TYPE user_role AS ENUM (
  'borrower', 'vendor', 'admin', 'analyst', 'funder'
);

-- Application status
CREATE TYPE application_status AS ENUM (
  'draft', 'submitted', 'in_review', 'approved',
  'declined', 'funded', 'documents_pending',
  'documents_uploaded', 'routed', 'under_evaluation'
);

-- Document types
CREATE TYPE document_type AS ENUM (
  'bank_statement', 'id', 'invoice',
  'tax_return', 'vendor_quote', 'other'
);

-- Document status
CREATE TYPE document_status AS ENUM (
  'pending', 'verified', 'rejected'
);

-- Routing status
CREATE TYPE routing_status AS ENUM (
  'sent', 'reviewing', 'approved', 'declined'
);

-- Decision status
CREATE TYPE decision_status AS ENUM (
  'approved', 'declined'
);
```

### 15.2 API Endpoints Summary

**Authentication:**
- POST `/auth/v1/signup` - User registration
- POST `/auth/v1/token?grant_type=password` - Login
- POST `/auth/v1/logout` - Logout

**Database REST API:**
- GET `/rest/v1/applications` - List applications
- POST `/rest/v1/applications` - Create application
- PATCH `/rest/v1/applications?id=eq.{id}` - Update application
- GET `/rest/v1/documents` - List documents
- POST `/rest/v1/documents` - Create document record
- ... (all tables accessible via REST)

**Storage:**
- POST `/storage/v1/object/documents/{path}` - Upload file
- GET `/storage/v1/object/public/documents/{path}` - Download file

**Edge Functions:**
- POST `/functions/v1/docusign-send` - Send DocuSign envelope
- POST `/functions/v1/docusign-webhook` - DocuSign webhook handler

---

**Document Version:** 1.0
**Last Updated:** October 1, 2025
**Status:** Production Ready
