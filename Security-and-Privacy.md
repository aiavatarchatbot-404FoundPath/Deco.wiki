# Security & Privacy

## Overview
Deco is built with security and privacy as foundational principles. This document outlines our comprehensive approach to protecting user data, ensuring regulatory compliance, and maintaining system integrity across our infrastructure stack including Supabase for data management and Vercel for hosting.

## Authentication & Authorization

### Authentication Measures
- **Supabase Auth Integration**: All user authentication flows leverage Supabase's built-in authentication system
- **Multi-factor Authentication (MFA)**: Optional MFA support for enhanced account security
- **Session Management**: Secure JWT-based sessions with automatic expiration and refresh token rotation
- **Anonymous Mode**: Users can interact without creating accounts—no PII collected or stored

### Authorization Controls
- **Row-Level Security (RLS)**: All Supabase tables enforce RLS policies to ensure data isolation
- **Service Role Keys**: Reserved exclusively for server-side operations, never exposed to client
- **API Key Management**: Environment-based secrets rotation and secure storage in Vercel environment variables
- **Role-Based Access Control (RBAC)**: Granular permissions for different user roles and avatar ownership

## Data Security

### Encryption
- **Data at Rest**: All data stored in Supabase is encrypted using AES-256 encryption
- **Data in Transit**: TLS 1.3 enforced for all communications between client, Vercel edge functions, and Supabase
- **Secrets Management**: Environment variables and API keys stored using Vercel's encrypted environment variable system
- **Database Encryption**: Supabase provides automatic encryption for all PostgreSQL data

### Row-Level Security (RLS) Implementation
```sql
-- Example: Users can only access their own conversations
CREATE POLICY "Users can view own conversations"
ON conversations FOR SELECT
USING (auth.uid() = user_id);

-- Example: Avatar ownership enforcement
CREATE POLICY "Users manage own avatars"
ON avatars FOR ALL
USING (auth.uid() = owner_id);
```

### Data Isolation
- **Tenant Separation**: User data strictly isolated through Supabase RLS policies
- **Avatar Context Boundaries**: RAG pipeline respects avatar ownership and conversation scope
- **No Cross-User Data Leakage**: Database queries filtered by authenticated user ID at the database level

## Privacy Protections

### Data Minimization
- **Anonymous Chat Mode**: Full functionality without account creation or PII storage
- **Temporary Avatars**: Short-lived avatars automatically cleaned up if not promoted to permanent storage
- **Conversation Pruning**: Optional user-controlled conversation history management

### Sensitive Content Handling
- **Safety Pipeline**: Automatic detection of sensitive phrases triggers safety review without storing content
- **No Medical Outputs**: System designed to avoid providing medical diagnoses or advice
- **Content Filtering**: Harmful content detected and escalated, not persisted in logs

### User Rights & Data Control
- **Right to Access**: Users can export all their data via API endpoints
- **Right to Deletion**: Complete account and data deletion available through user settings
- **Right to Rectification**: Users can modify or correct their data at any time
- **Data Portability**: Export functionality provides JSON format for easy data transfer

## GDPR Compliance

### Legal Basis for Processing
- **Consent**: Explicit opt-in for data collection beyond essential functionality
- **Legitimate Interest**: Anonymous usage analytics for system improvement (no PII)
- **Contractual Necessity**: Account data processed only to provide requested services

### GDPR Rights Implementation
- **Transparency**: Clear privacy notices at account creation and in documentation
- **Data Subject Access Requests (DSAR)**: Automated tooling for data export within 30 days
- **Right to Erasure**: "Delete Account" feature removes all user data within 30 days
- **Data Breach Notification**: Incident response plan includes 72-hour notification requirement

### Data Retention
- **Active Accounts**: Data retained while account is active
- **Deleted Accounts**: 30-day soft delete period, then permanent removal
- **Backup Retention**: Encrypted backups retained for 90 days for disaster recovery
- **Logs**: Application logs anonymized and retained for 30 days maximum

## Infrastructure Security

### Vercel Hosting Security
- **Edge Network**: Global CDN with DDoS protection and automatic failover
- **Automatic HTTPS**: SSL/TLS certificates managed and renewed automatically
- **Preview Deployments**: Isolated environments for testing without production access
- **Environment Isolation**: Separate production, staging, and development environments

### Supabase Security Best Practices
- **Connection Pooling**: PgBouncer reduces connection overhead and prevents exhaustion attacks
- **Prepared Statements**: All queries use parameterized statements to prevent SQL injection
- **Database Backups**: Daily automated backups with point-in-time recovery capability
- **Network Security**: Supabase instances configured with IP allowlisting where applicable

### API Security
- **Rate Limiting**: API endpoints protected against abuse with configurable rate limits
- **Input Validation**: All user inputs sanitized and validated before processing
- **CORS Configuration**: Strict origin policies prevent unauthorized cross-origin requests
- **API Versioning**: Controlled deprecation and migration paths for breaking changes

## Disaster Recovery & Business Continuity

### Backup Strategy
- **Database Backups**: Automated daily backups retained for 30 days via Supabase
- **Point-in-Time Recovery**: Ability to restore database to any point within retention window
- **Configuration Backups**: Infrastructure-as-code stored in version control (GitHub)
- **Offsite Storage**: Backups stored in geographically distributed regions

### Recovery Procedures
- **RTO (Recovery Time Objective)**: 4 hours for full service restoration
- **RPO (Recovery Point Objective)**: Maximum 24 hours of data loss in catastrophic failure
- **Incident Response Plan**: Documented procedures for security incidents and data breaches
- **Failover Testing**: Quarterly disaster recovery drills validate backup restoration

### Monitoring & Alerting
- **Real-Time Monitoring**: Vercel Analytics and Supabase Dashboard for system health
- **Error Tracking**: Automated alerts for critical errors or security events
- **Uptime Monitoring**: External monitoring services track availability
- **Security Scanning**: Automated dependency scanning for vulnerabilities via GitHub Dependabot

## Threat Modeling

### STRIDE Analysis

#### Spoofing
- **Threat**: Attacker impersonates legitimate user
- **Mitigation**: Supabase Auth JWT validation, MFA support, session timeout

#### Tampering
- **Threat**: Unauthorized data modification
- **Mitigation**: RLS policies, audit logging, prepared statements

#### Repudiation
- **Threat**: User denies performing action
- **Mitigation**: Audit logs with timestamps, conversation history tracking

#### Information Disclosure
- **Threat**: Unauthorized access to sensitive data
- **Mitigation**: Encryption at rest/transit, RLS enforcement, minimal logging of PII

#### Denial of Service
- **Threat**: Service disruption through resource exhaustion
- **Mitigation**: Rate limiting, Vercel DDoS protection, connection pooling

#### Elevation of Privilege
- **Threat**: User gains unauthorized permissions
- **Mitigation**: RBAC enforcement, service-role key isolation, principle of least privilege

### Attack Vectors & Mitigations

| Attack Vector | Risk Level | Mitigation |
|--------------|------------|------------|
| SQL Injection | High | Parameterized queries, Supabase RLS |
| XSS (Cross-Site Scripting) | Medium | Input sanitization, Content Security Policy |
| CSRF (Cross-Site Request Forgery) | Medium | SameSite cookies, CSRF tokens |
| API Abuse | Medium | Rate limiting, authentication required |
| Credential Stuffing | High | Password strength requirements, MFA |
| Data Breach | Critical | Encryption, RLS, minimal data retention |

### Security Assumptions
- **Trusted Administrators**: Team members with production access follow security best practices
- **Supabase Security**: We rely on Supabase's platform security for database infrastructure
- **Vercel Security**: We rely on Vercel's platform security for hosting and edge functions
- **User Responsibility**: Users maintain security of their own devices and credentials

## Incident Response

### Response Phases
1. **Detection**: Automated monitoring and manual reporting channels
2. **Containment**: Isolate affected systems, revoke compromised credentials
3. **Eradication**: Remove threat, patch vulnerabilities
4. **Recovery**: Restore services, validate data integrity
5. **Lessons Learned**: Post-incident review and documentation

### Communication Plan
- **Internal**: Immediate notification to security team and stakeholders
- **External**: User notification within 72 hours if data breach affects PII (GDPR requirement)
- **Regulatory**: Compliance with applicable data protection authority notification requirements

## Security Audits & Testing

### Regular Security Reviews
- **Code Reviews**: All PRs reviewed for security implications before merge
- **Dependency Scanning**: Automated alerts for vulnerable dependencies via Dependabot
- **Penetration Testing**: Annual third-party security assessments (recommended)
- **Security Training**: Regular team training on secure coding practices

### Vulnerability Disclosure
- **Responsible Disclosure Policy**: Security researchers encouraged to report vulnerabilities privately
- **Response SLA**: Acknowledge reports within 48 hours, resolve critical issues within 30 days
- **Contact**: security@[domain] or via GitHub Security Advisories

## Compliance & Standards

### Standards Adherence
- **OWASP Top 10**: Protections implemented for all major web application vulnerabilities
- **GDPR**: Full compliance for EU user data processing
- **SOC 2**: Leveraging Supabase and Vercel SOC 2 Type II certifications
- **ISO 27001**: Following information security management best practices

### Third-Party Security
- **Supabase**: SOC 2 Type II certified, ISO 27001 certified
- **Vercel**: SOC 2 Type II certified, GDPR compliant
- **Dependencies**: Regular updates and security patches via automated tooling

## Contact & Reporting

**Security Issues**: Report vulnerabilities via GitHub Security Advisories or contact the security team directly.

**Privacy Concerns**: For data privacy questions, contact via GitHub Issues or project maintainers.

**Incident Reporting**: Suspected security incidents should be reported immediately to project administrators.

---

*Last Updated: October 2025*  
*This document is maintained by the Deco security team and reviewed quarterly.*