# SUTRA - System Design Specification

## High-Level System Architecture

### Architecture Overview

SUTRA follows a **3-tier web application architecture** optimized for hackathon development speed while maintaining production-ready security and compliance standards.

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Data Layer    │
│   (React SPA)   │◄──►│   (Node.js)     │◄──►│   (PostgreSQL)  │
│                 │    │                 │    │                 │
│ • Query UI      │    │ • Auth Service  │    │ • User Data     │
│ • Results View  │    │ • AI Service    │    │ • Query History │
│ • Export Tools  │    │ • Export API    │    │ • Guidelines DB │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   External      │
                    │   Services      │
                    │                 │
                    │ • OpenAI API    │
                    │ • Guideline     │
                    │   Sources       │
                    └─────────────────┘
```

### Technology Stack Justification

**Frontend: React with TypeScript**
- **Rationale**: Rapid development, strong typing for healthcare data, excellent ecosystem
- **Benefits**: Component reusability, robust state management, accessibility support
- **Libraries**: Material-UI for clinical design patterns, React Query for API management

**Backend: Node.js with Express**
- **Rationale**: JavaScript consistency, fast development, excellent AI API integration
- **Benefits**: Rich ecosystem, JSON-native, strong async support for AI calls
- **Framework**: Express.js for simplicity, Helmet.js for security headers

**Database: PostgreSQL**
- **Rationale**: ACID compliance for healthcare data, JSON support, mature ecosystem
- **Benefits**: Strong consistency, audit logging capabilities, full-text search
- **Hosting**: Managed PostgreSQL on Indian cloud provider

**AI Service: OpenAI GPT-4 with Custom Prompting**
- **Rationale**: State-of-the-art reasoning, good instruction following, API reliability
- **Benefits**: Structured output support, citation capabilities, confidence scoring
- **Alternative**: Anthropic Claude for comparison during development

**Hosting: Indian Cloud Provider (AWS Mumbai/Jio Cloud)**
- **Rationale**: Data residency compliance, low latency, regulatory alignment
- **Benefits**: GDPR-compliant infrastructure, healthcare-grade security, local support

## Data Models

### Core Entities

**User Model**
```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  name: string;
  role: 'clinician' | 'researcher' | 'policy_analyst';
  organization?: string;
  createdAt: Date;
  lastLoginAt: Date;
  isActive: boolean;
  preferences: UserPreferences;
}

interface UserPreferences {
  defaultGuidelines: string[];
  exportFormat: 'pdf' | 'text';
  confidenceThreshold: number;
}
```

**Query Model**
```typescript
interface Query {
  id: string;
  userId: string;
  question: string;
  selectedGuidelines: string[];
  status: 'processing' | 'completed' | 'failed';
  createdAt: Date;
  processingTimeMs: number;
  tags: string[];
  isBookmarked: boolean;
}
```

**Response Model**
```typescript
interface QueryResponse {
  id: string;
  queryId: string;
  summary: string;
  confidence: 'high' | 'medium' | 'low';
  evidenceItems: EvidenceItem[];
  disclaimers: string[];
  generatedAt: Date;
  aiModel: string;
  processingMetadata: ProcessingMetadata;
}

interface EvidenceItem {
  sourceGuideline: string;
  citation: string;
  relevanceScore: number;
  excerpt: string;
  pageNumber?: number;
  sectionTitle?: string;
  evidenceLevel: string;
}
```

**Guideline Source Model**
```typescript
interface GuidelineSource {
  id: string;
  name: string;
  organization: string;
  version: string;
  publishedDate: Date;
  url: string;
  isActive: boolean;
  priority: number;
  categories: string[];
  lastIndexed: Date;
}
```

### Database Schema Design

**Key Design Principles**
- **Audit Trail**: All tables include created/updated timestamps and user tracking
- **Soft Deletes**: Critical data uses soft deletion for compliance
- **Indexing**: Optimized for query history searches and user lookups
- **Partitioning**: Query tables partitioned by date for performance

**Relationships**
- Users → Queries (1:N)
- Queries → Responses (1:1)
- Responses → Evidence Items (1:N)
- Users → Audit Logs (1:N)

## API Design

### Authentication Endpoints

```typescript
POST /api/auth/login
Body: { email: string, password: string }
Response: { token: string, user: User, expiresIn: number }

POST /api/auth/google
Body: { googleToken: string }
Response: { token: string, user: User, expiresIn: number }

POST /api/auth/logout
Headers: { Authorization: "Bearer <token>" }
Response: { success: boolean }
```

### Core Query Endpoints

```typescript
GET /api/guidelines
Response: { guidelines: GuidelineSource[] }

POST /api/queries
Headers: { Authorization: "Bearer <token>" }
Body: { 
  question: string, 
  selectedGuidelines: string[],
  tags?: string[]
}
Response: { queryId: string, status: string }

GET /api/queries/:id
Headers: { Authorization: "Bearer <token>" }
Response: { query: Query, response?: QueryResponse }

GET /api/queries
Headers: { Authorization: "Bearer <token>" }
Query: { page?: number, limit?: number, search?: string }
Response: { queries: Query[], total: number, page: number }
```

### Export Endpoints

```typescript
GET /api/queries/:id/export
Headers: { Authorization: "Bearer <token>" }
Query: { format: 'pdf' | 'text' }
Response: File download with appropriate headers

POST /api/queries/batch-export
Headers: { Authorization: "Bearer <token>" }
Body: { queryIds: string[], format: 'pdf' | 'text' }
Response: { downloadUrl: string, expiresAt: Date }
```

## UX Flow Descriptions

### 1. Authentication Flow

**Login Process**
1. User lands on login page with SUTRA branding
2. Options: Email/password or Google OAuth
3. Successful auth redirects to dashboard
4. Failed auth shows clear error messages
5. First-time users see onboarding tour

**Security Considerations**
- JWT tokens with 8-hour expiry
- Refresh token mechanism
- Rate limiting on auth endpoints
- Account lockout after failed attempts

### 2. Query Creation Flow

**Step 1: Guideline Selection**
- Checkbox interface for guideline sources
- Default selections based on user role
- Search/filter capabilities for large lists
- Clear indication of guideline currency/version

**Step 2: Question Input**
- Large text area with character counter
- Real-time validation and suggestions
- Template options for common query types
- Clear formatting guidelines

**Step 3: Processing Feedback**
- Progress indicator with estimated time
- Ability to cancel long-running queries
- Real-time status updates
- Error handling with retry options

### 3. Results & Explainability Flow

**Primary Results Display**
- Clean, scannable summary format
- Confidence indicator prominently displayed
- Clear medical disclaimers
- Action buttons (bookmark, export, refine)

**Explainability Panel**
- Expandable "Why this output?" section
- Source citations with direct links
- Evidence weighting visualization
- Confidence breakdown by source

**Evidence Deep Dive**
- Click-through to full source documents
- Highlighted relevant sections
- Cross-reference between sources
- Conflict identification and resolution

### 4. History & Export Flow

**Query History**
- Chronological list with search/filter
- Quick preview of questions and answers
- Bulk selection for batch operations
- Tagging and categorization options

**Export Process**
- Format selection (PDF/text)
- Citation style options
- Batch export for multiple queries
- Download progress tracking

## Security & Data Residency

### Security Architecture

**Authentication & Authorization**
- JWT-based stateless authentication
- Role-based access control (RBAC)
- API rate limiting and DDoS protection
- Input validation and sanitization

**Data Protection**
- AES-256 encryption at rest
- TLS 1.3 for data in transit
- Database connection encryption
- Secure key management (AWS KMS/equivalent)

**Privacy Controls**
- Data minimization principles
- User consent management
- Right to deletion implementation
- Audit logging for all data access

### Data Residency Compliance

**Infrastructure Requirements**
- All servers hosted in Indian data centers
- Database replication within India only
- CDN with Indian edge locations
- Backup storage in Indian jurisdiction

**Vendor Selection Criteria**
- Indian cloud providers preferred (Jio Cloud, Tata Communications)
- AWS Mumbai region as fallback
- Compliance certifications (ISO 27001, SOC 2)
- Data processing agreements (DPA) in place

**Cross-Border Data Restrictions**
- No user data transmitted outside India
- AI API calls anonymized and logged
- Third-party integrations audited for compliance
- Regular compliance monitoring and reporting

## Implementation Phases

### Phase 1: MVP (Hackathon - 48-72 hours)

**Core Features**
- Basic authentication (email/password)
- Simple query interface
- AI-powered response generation
- Basic explainability display
- Query history storage

**Technical Scope**
- Frontend: React with basic UI components
- Backend: Express API with OpenAI integration
- Database: PostgreSQL with core tables
- Hosting: Single-instance deployment

### Phase 2: Demo Enhancement (Post-Hackathon)

**Enhanced Features**
- Google OAuth integration
- Advanced explainability panel
- Export functionality (PDF/text)
- Improved UI/UX design
- Basic analytics dashboard

**Technical Improvements**
- Production-ready hosting setup
- Database optimization and indexing
- Security hardening
- Performance monitoring

### Phase 3: Production Readiness (Future)

**Enterprise Features**
- Advanced user management
- Comprehensive audit logging
- API rate limiting and monitoring
- Automated testing and CI/CD
- Disaster recovery procedures

**Scalability Improvements**
- Load balancing and auto-scaling
- Database clustering and replication
- Caching layer implementation
- CDN integration for static assets

## Risk Mitigation Strategies

### Technical Risks

**AI Reliability**
- Multiple AI model fallbacks
- Response validation against sources
- Confidence scoring and thresholds
- Human review workflows for edge cases

**System Performance**
- Caching strategies for common queries
- Database query optimization
- Async processing for long-running tasks
- Graceful degradation under load

### Compliance Risks

**Data Privacy**
- Privacy-by-design architecture
- Regular privacy impact assessments
- User consent management systems
- Data retention and deletion policies

**Healthcare Regulations**
- Clear scope limitations and disclaimers
- No patient data handling
- Decision-support only positioning
- Regular legal and compliance reviews

### Operational Risks

**Security Incidents**
- Comprehensive logging and monitoring
- Incident response procedures
- Regular security audits and penetration testing
- Staff security training and awareness

**Business Continuity**
- Automated backup and recovery systems
- Multi-region deployment capabilities
- Vendor diversification strategies
- Documentation and knowledge management