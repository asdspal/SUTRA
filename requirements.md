# SUTRA - Requirements Specification

## Product Overview

**SUTRA** (Evidence-Grounded AI for Indian Clinical Guidelines) is an internal clinical decision-support and evidence summarization tool designed for healthcare professionals working with Indian and global medical guidelines. The system provides transparent, traceable, and auditable AI-powered evidence summaries to support clinical decision-making while maintaining strict regulatory compliance.

**Key Differentiator**: Unlike existing AI tools, SUTRA prioritizes explainability and evidence lineage over speed or creativity, making it suitable for regulated healthcare environments.

## User Personas

### Primary Users

**1. Clinical Practitioner**
- **Role**: Practicing physician in Indian healthcare system
- **Needs**: Quick access to evidence-based guidelines, clear rationale for recommendations
- **Pain Points**: Time constraints, fragmented guideline sources, medico-legal concerns
- **Usage Pattern**: Intermittent queries during patient consultations or case reviews

**2. Medical Researcher**
- **Role**: Academic or institutional researcher
- **Needs**: Comprehensive evidence synthesis, citation tracking, comparative analysis
- **Pain Points**: Manual literature review, inconsistent guideline interpretations
- **Usage Pattern**: Deep research sessions, batch queries, export functionality

**3. Policy Analyst**
- **Role**: Government or institutional policy development
- **Needs**: Cross-guideline analysis, evidence hierarchy understanding, audit trails
- **Pain Points**: Regulatory compliance, transparency requirements, stakeholder reporting
- **Usage Pattern**: Structured analysis, documentation export, historical query tracking

## Functional Requirements

### Must Have (P0)

**Authentication & Access Control**
- Email/password authentication system
- Google OAuth integration
- No anonymous access permitted
- Session management with appropriate timeouts

**Query Interface**
- Structured guideline source selection (ICMR, WHO, MoHFW, etc.)
- Free-text clinical question input with character limits
- Query validation and sanitization
- Support for complex clinical terminology

**Evidence-Grounded Response Generation**
- AI-powered answer synthesis using self-hosted, locally deployed models
- All AI inference performed within India-hosted infrastructure
- No user queries or intermediate reasoning steps sent to external third-party AI services
- Strict grounding in pre-indexed guideline sources only
- Outputs generated exclusively from retrieved evidence to prevent hallucinated citations
- Concise, structured output format
- Clear, professional medical language
- No speculative or creative content
- System must function in offline or air-gapped environments

**Explainability Panel**
- "Why this output?" transparency feature (core functional requirement)
- Source document citations with page/section references
- Evidence excerpts directly from retrieved sources
- Evidence weighting and hierarchy display with prioritization logic
- Confidence level indicators (High/Medium/Low)
- Rule-based justification for recommendations
- Complete AI reasoning step logging for internal audit
- Prevention of hallucinated citations through evidence-only generation

**Query Management**
- Query history storage and retrieval
- Search within historical queries
- Query categorization and tagging
- Export functionality (PDF/text format with citations)

### Should Have (P1)

**Enhanced Query Features**
- Query templates for common clinical scenarios
- Batch query processing capability
- Query refinement suggestions
- Advanced filtering options for guidelines

**Improved Evidence Display**
- Side-by-side guideline comparison
- Evidence conflict identification and resolution
- Timeline view for guideline updates
- Interactive citation exploration

**User Experience Enhancements**
- Personalized dashboard with recent queries
- Bookmark frequently used guidelines
- Custom query categories
- Basic analytics on query patterns

### Won't Have (Out of Scope)

**Patient-Facing Features**
- Direct patient recommendations
- Diagnosis or treatment decisions
- Patient data integration
- Consumer-friendly interfaces

**Enterprise Features**
- Real-time EHR integration
- Multi-tenant architecture
- Advanced user role management
- API access for external systems

**External Dependencies (V1)**
- External AI API dependencies (OpenAI, Anthropic, etc.)
- Third-party AI inference services
- Cloud-based AI model hosting outside India

**Clinical Decision Features**
- Patient-specific inference or recommendations
- Real-time clinical decision-making
- Diagnostic or treatment guidance

**Mobile & Advanced Interfaces**
- Mobile application
- Voice interface
- Real-time collaboration features
- Advanced visualization tools

## Non-Functional Requirements

### Security & Privacy

**Data Protection**
- All user data treated as PII under GDPR-style principles
- Data residency within India (mandatory) - all storage and processing
- All AI inference performed within Indian infrastructure
- No data transmission to external AI services or APIs
- Encryption at rest and in transit
- Regular security audits and vulnerability assessments

**AI Model Security**
- Self-hosted AI models with controlled access
- Model inference logging for audit purposes
- No external AI API dependencies
- Air-gapped deployment capability for sensitive environments

**Access Control**
- Role-based access control (RBAC)
- Audit logging for all user actions and AI reasoning steps
- Session security with appropriate timeouts
- Multi-factor authentication capability

### Performance

**Response Times**
- Query processing: < 10 seconds for standard queries
- Page load times: < 3 seconds
- Export generation: < 30 seconds
- System availability: 99.5% uptime

**Scalability**
- Support for ≤10 concurrent users (demo scale)
- Database capacity for 10,000+ queries
- Graceful degradation under load
- Horizontal scaling capability for future growth

### Compliance & Regulatory

**Healthcare Compliance**
- No patient data storage or processing
- Decision-support only (not diagnostic)
- Clear disclaimers about AI limitations
- Audit trail maintenance for regulatory review
- AI reasoning step logging for internal compliance review

**Data Sovereignty**
- All AI inference within Indian jurisdiction
- No external AI service dependencies
- Complete data processing transparency
- Auditability of AI model decisions and reasoning
- Offline operation capability for air-gapped environments

**Data Governance**
- Clear data retention policies
- User consent management
- Data export/deletion capabilities
- Transparent privacy policy
- AI model governance and version control

### Usability

**User Experience**
- Desktop-first responsive design
- Accessibility compliance (WCAG 2.1 AA)
- Professional, clinical interface design
- Minimal learning curve for healthcare professionals

**Reliability**
- Consistent AI output quality
- Error handling with clear user feedback
- Graceful fallback for system failures
- Regular backup and recovery procedures

## Success Criteria

### Primary Metrics

**User Adoption**
- 80% of target users complete onboarding within first session
- Average of 5+ queries per active user per week
- 70% user retention after 30 days

**Quality & Trust**
- 90% of responses include proper source citations from retrieved evidence only
- Zero hallucinated citations through evidence-restricted generation
- User confidence rating >4/5 for evidence transparency
- Zero incidents of unsupported medical claims
- Complete AI reasoning auditability for internal review

**System Performance**
- 95% of queries processed within SLA timeframes
- System uptime >99% during business hours
- Export success rate >98%

### Secondary Metrics

**Engagement**
- Average session duration >10 minutes
- Query history utilization >60%
- Export feature usage >30% of active users

**Quality Assurance**
- Manual review confirms 95% accuracy of citations from source materials
- Evidence grounding validation >90% with no external content
- User feedback sentiment >4/5
- AI reasoning step validation and audit capability

## Assumptions & Constraints

### Technical Assumptions
- Stable internet connectivity for users (external guidelines access during indexing)
- Modern web browser support (Chrome, Firefox, Safari, Edge)
- Cloud hosting infrastructure available in India with AI model hosting capability
- Access to public medical guideline databases for pre-indexing
- Sufficient computational resources for local AI model inference
- Open-source or licensable AI models suitable for healthcare applications

### Business Constraints
- Hackathon timeline: 48-72 hours for MVP
- Budget limitations for cloud services and AI APIs
- Small development team (2-4 developers)
- Demo-scale user base (≤10 users)

### Regulatory Constraints
- No patient data handling permitted
- All outputs must include appropriate medical disclaimers
- All data and AI processing must remain within Indian jurisdiction
- No external AI service dependencies permitted
- Compliance with applicable healthcare regulations
- AI model decisions must be auditable and explainable

### Content Constraints
- Limited to public, authoritative medical guidelines
- No proprietary or copyrighted medical content
- Synthetic examples only for demonstration
- English language support initially

## Risk Mitigation

### High-Risk Areas
- **AI Hallucination**: Strict evidence-only generation mechanisms and confidence indicators
- **Data Privacy**: Comprehensive privacy controls and audit logging
- **Regulatory Compliance**: Clear scope limitations and appropriate disclaimers
- **System Reliability**: Robust error handling and fallback mechanisms
- **AI Model Performance**: Local model limitations compared to frontier models
- **Data Sovereignty**: Ensuring no data leakage to external services

### Mitigation Strategies
- Evidence-restricted AI generation with no external content synthesis
- Privacy-by-design architecture with local AI inference
- Legal review of all user-facing content and disclaimers
- Comprehensive testing and monitoring systems
- AI model validation against healthcare-specific benchmarks
- Regular audit of AI reasoning steps and decision pathways