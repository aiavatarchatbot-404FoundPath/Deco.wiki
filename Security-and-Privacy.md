## Overview
This project is built with security and privacy as foundational principles. This document outlines our comprehensive approach to protecting user data, ensuring regulatory compliance and maintaining system integrity across our infrastructure stack including Supabase for data management and Vercel for hosting.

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