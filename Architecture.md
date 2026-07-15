# Olympus System Architecture

**Complete Technical Blueprint for "The New Age of Marketing"**

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Frontend Architecture](#frontend-architecture)
3. [Backend Architecture](#backend-architecture)
4. [Database Architecture](#database-architecture)
5. [Services Architecture](#services-architecture)
6. [AI/ML Layer](#aiml-layer)
7. [API Layer](#api-layer)
8. [Authentication & Authorization](#authentication--authorization)
9. [Automation Engine](#automation-engine)
10. [Infrastructure](#infrastructure)
11. [Scaling Strategy](#scaling-strategy)
12. [Inter-Service Communication](#inter-service-communication)
13. [Data Flow](#data-flow)
14. [Security Architecture](#security-architecture)
15. [Deployment Architecture](#deployment-architecture)

---

## Architecture Overview

### System Philosophy

Olympus is designed as a **distributed, event-driven, multi-tenant SaaS platform** that prioritizes:

- **Scalability**: Horizontal scaling across all components
- **Resilience**: Fault tolerance and graceful degradation
- **Real-time Processing**: Event streaming and immediate feedback
- **Data-Driven**: First-class support for analytics and insights
- **AI-Native**: Machine learning embedded throughout
- **Security**: Defense-in-depth with zero-trust principles
- **Extensibility**: Plug-and-play integrations and customizations

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                              │
│  ┌──────────────┬──────────────┬──────────────┐             │
│  │  Web App     │  Mobile Apps │  Native CLI  │             │
│  │  (React)     │  (React Native)│             │             │
│  └──────────────┴──────────────┴──────────────┘             │
└─────────────────────────────────────────────────────────────┘
                          │
                    ┌─────▼─────┐
                    │ CDN/Cache  │
                    └─────┬─────┘
                          │
┌─────────────────────────────────────────────────────────────┐
│                   API GATEWAY LAYER                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  API Gateway (Kong/AWS API Gateway)                 │   │
│  │  - Rate Limiting, Routing, Auth                     │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
┌───────▼────────┐ ┌──────▼──────┐ ┌───────▼────────┐
│ MICROSERVICES  │ │ EVENT STREAM│ │ ASYNC WORKERS  │
│                │ │             │ │                │
│ - User Service │ │ Kafka/Pub   │ │ - Campaign     │
│ - Campaign Svc │ │ Sub         │ │ - Email Send   │
│ - Segment Svc  │ │             │ │ - Data Process │
│ - Workflow Svc │ │ Real-time   │ │ - ML Training  │
│ - Analytics    │ │ streaming   │ │                │
│ - Automation   │ │             │ │                │
└────────────────┘ └─────────────┘ └────────────────┘
        │                                   │
        └──────────────┬────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼────────┐ ┌──▼─────┐ ┌─────▼───────┐
│  AI/ML LAYER   │ │CACHE   │ │  DATABASE   │
│                │ │        │ │             │
│ - Models       │ │Redis   │ │ PostgreSQL  │
│ - Predictions  │ │Memcached
│ - Optimization │ │        │ │ TimescaleDB │
│ - NLG          │ │        │ │ MongoDB     │
└────────────────┘ └────────┘ └─────────────┘
        │                              │
        └──────────────┬───────────────┘
                       │
        ┌──────────────▼──────────────┐
        │    DATA WAREHOUSE/LAKE      │
        │                             │
        │ - BigQuery/Snowflake        │
        │ - Data aggregation          │
        │ - Historical analytics      │
        └─────────────────────────────┘
```

---

## Frontend Architecture

### Technology Stack

**Primary Technologies:**
- **Framework**: React 18+ with TypeScript
- **State Management**: Redux Toolkit + Redux Saga
- **UI Components**: Material-UI (MUI) or custom design system
- **Charts/Visualization**: D3.js, Recharts, Plotly
- **Forms**: React Hook Form + Zod validation
- **Real-time Updates**: Socket.io or WebSocket
- **Build Tool**: Vite
- **Testing**: Vitest, React Testing Library
- **CSS**: Tailwind CSS + CSS Modules

### Frontend Layers

#### 1. **Presentation Layer**
- Reusable UI components (buttons, cards, modals, forms)
- Page/screen components
- Layout components (navigation, sidebars, headers)
- Shared styles and design tokens
- Responsive design system

#### 2. **Container/Smart Component Layer**
- Redux-connected components
- Data fetching logic
- Complex business logic
- State subscriptions

#### 3. **Application Shell**
- Routing configuration (React Router)
- Authentication guards
- Layout wrapper
- Error boundaries
- Global notifications/toasts
- Loading states

### Key Frontend Features

**Campaign Builder**
- Drag-and-drop interface for campaign creation
- Real-time preview of emails/content
- Template selection and customization
- Visual workflow builder for automation
- Step-by-step wizard for complex workflows

**Analytics Dashboard**
- Real-time metrics visualization
- Customizable chart components
- Data export functionality
- Report scheduling UI
- KPI cards and widgets

**Audience Segmentation**
- Visual segment builder with nested conditions
- Segment preview with audience size estimation
- Drag-and-drop segment definition
- Save and reuse segment templates
- Segment performance tracking

**Settings & Configuration**
- User profile management
- Workspace settings
- Team member management
- Integrations marketplace
- API key generation
- Billing and subscription management

### Frontend State Management

**Redux Structure:**
```
- Auth (user, tokens, permissions)
- UI (modals, notifications, loading states)
- Workspace (current workspace, settings)
- Campaigns (campaign list, current campaign)
- Segments (segment definitions, cache)
- Reports (report configurations, cached reports)
- Notifications (real-time updates, websocket status)
```

### Frontend Performance Optimization

- **Code Splitting**: Route-based lazy loading
- **Bundle Optimization**: Dynamic imports for large libraries
- **Image Optimization**: Responsive images, webp format
- **Caching**: Service workers for offline capability, HTTP caching
- **Monitoring**: Sentry for error tracking, Datadog for performance

---

## Backend Architecture

### Microservices Structure

Olympus uses a **microservices architecture** with the following services:

#### 1. **API Gateway Service**
**Purpose**: Single entry point for all client requests

- Request routing to appropriate microservices
- Authentication token validation
- Rate limiting and request throttling
- Request/response transformation
- API versioning (v1, v2, etc.)
- Request logging and tracing
- API documentation and schema validation

**Technologies**: Kong, AWS API Gateway, or custom Node.js/Go service

#### 2. **User & Authentication Service**
**Purpose**: Manage user accounts, authentication, and authorization

**Responsibilities:**
- User registration and email verification
- Login/logout with JWT token generation
- Password management and recovery
- MFA/2FA support (TOTP, SMS)
- OAuth2/OpenID Connect provider integration
- User profile management
- Session management
- Permission and role management
- API key generation and revocation
- Audit logging for auth events

**Database**: PostgreSQL (primary user data)
**Cache**: Redis (session storage, token blacklist)

#### 3. **Workspace & Team Service**
**Purpose**: Manage workspaces, teams, and permissions

**Responsibilities:**
- Workspace creation and management
- Team member management and invitations
- Role-based access control (RBAC)
- Permission matrix enforcement
- Workspace settings management
- Billing and subscription integration
- Usage metrics per workspace

**Database**: PostgreSQL
**Cache**: Redis (permission cache)

#### 4. **Campaign Management Service**
**Purpose**: Handle campaign lifecycle management

**Responsibilities:**
- Campaign creation, editing, deletion
- Campaign templates and cloning
- Campaign scheduling and execution
- Campaign status tracking (draft, scheduled, active, completed)
- Campaign performance metrics collection
- Campaign versioning and rollback
- Campaign pause/resume/stop controls
- Multi-channel campaign orchestration

**Database**: PostgreSQL (campaign metadata), TimescaleDB (campaign metrics)
**Cache**: Redis (campaign state)
**Message Queue**: Kafka (campaign execution events)

#### 5. **Audience & Segmentation Service**
**Purpose**: Manage audience targeting and segmentation

**Responsibilities:**
- Segment definition and management
- Dynamic segment evaluation
- Audience targeting logic
- Segment overlap analysis
- Audience size estimation
- Lookalike audience generation
- Audience export functionality
- Privacy compliance enforcement (GDPR/CCPA)
- First-party data collection

**Database**: PostgreSQL (segment definitions), MongoDB (user behavioral data)
**Data Processing**: Apache Spark (segment computation), Flink (streaming updates)
**Cache**: Redis (computed segments, user tags)

#### 6. **Workflow Automation Service**
**Purpose**: Execute marketing automation workflows

**Responsibilities:**
- Workflow definition and storage
- Trigger evaluation
- Action execution
- Conditional branching
- Wait and delay handling
- Lead scoring calculations
- Personalization token resolution
- Workflow versioning
- Performance analytics per workflow

**Workflow Engine**: Apache Temporal or Airflow
**Event Processing**: Kafka for trigger events
**Database**: PostgreSQL (workflow definitions), MongoDB (workflow execution history)

#### 7. **Email Service**
**Purpose**: Handle email campaign execution and tracking

**Responsibilities:**
- Email template rendering
- Email scheduling and sending
- Email tracking (opens, clicks)
- Bounce handling
- Unsubscribe management
- Email deliverability optimization
- Email preview and testing
- DKIM/SPF/DMARC configuration

**Provider Integration**: SendGrid, AWS SES, Mailgun
**Database**: PostgreSQL (email logs, tracking)
**Message Queue**: RabbitMQ/Kafka (email sending queue)

#### 8. **SMS & Push Notification Service**
**Purpose**: Handle SMS and push notification delivery

**Responsibilities:**
- SMS sending and tracking
- Push notification delivery
- Notification scheduling
- Delivery status tracking
- Provider integration (Twilio, Firebase)
- Rate limiting and throttling
- Unsubscribe management

**Providers**: Twilio (SMS), Firebase Cloud Messaging (Push)
**Database**: PostgreSQL (delivery logs)
**Message Queue**: Kafka (notification queue)

#### 9. **Analytics & Reporting Service**
**Purpose**: Aggregation, reporting, and dashboard data

**Responsibilities:**
- Real-time metric aggregation
- Report generation and caching
- Dashboard data provisioning
- Custom metric calculations
- Attribution modeling
- Cohort analysis
- Performance tracking
- Export functionality (CSV, Excel)

**Data Source**: BigQuery/Snowflake (analytical queries)
**Cache**: Redis (dashboard data cache)
**Database**: PostgreSQL (report definitions), TimescaleDB (metrics)

#### 10. **Integration Service**
**Purpose**: Manage external integrations and webhooks

**Responsibilities:**
- Third-party API integrations (Slack, Salesforce, HubSpot)
- Webhook management
- Data sync between systems
- Integration error handling and retry logic
- OAuth token management
- Rate limit handling

**Database**: PostgreSQL (integration configurations)
**Cache**: Redis (OAuth tokens, sync state)
**Message Queue**: Kafka (integration events)

#### 11. **AI/ML Service**
**Purpose**: Model serving and ML operations

**Responsibilities:**
- Model inference (predictions)
- Subject line optimization
- Send time optimization
- Churn prediction
- Conversion prediction
- Personalization recommendations
- Content optimization suggestions
- Model retraining orchestration

**Model Serving**: TensorFlow Serving, MLflow, Seldon Core
**Feature Store**: Feast or Tecton
**Database**: PostgreSQL (model metadata), MongoDB (model versions)

#### 12. **Data Processing & ETL Service**
**Purpose**: Background data processing and ETL tasks

**Responsibilities:**
- Data ingestion and validation
- ETL pipeline orchestration
- Data transformation
- Duplicate detection and deduplication
- Data quality checks
- Historical data aggregation
- Cleanup and archival

**Processing Engine**: Apache Spark, Airflow
**Data Storage**: HDFS, S3, GCS
**Database**: PostgreSQL (pipeline definitions)

### Service Communication Patterns

**Synchronous Communication** (REST/gRPC):
- Authentication/authorization calls
- User profile lookups
- Permission checks
- Configuration reads

**Asynchronous Communication** (Message Queues):
- Campaign execution events
- Email/SMS sending
- Workflow triggers
- Analytics events
- User activity events

**Real-time Streaming**:
- Campaign metrics updates
- Workflow status updates
- Real-time notifications
- Performance tracking

---

## Database Architecture

### Database Selection Strategy

**PostgreSQL (Primary OLTP)**
- User and authentication data
- Campaign metadata
- Workspace and team data
- Segment definitions
- Workflow definitions
- Integration configurations
- Audit logs

**TimescaleDB (Time-Series Data)**
- Campaign performance metrics
- Email open/click events
- SMS delivery status
- User activity logs
- Funnel events
- Attribution events

**MongoDB (Flexible/Document Storage)**
- User behavioral data (flexible schema)
- Campaign execution history
- Workflow execution details
- Dynamic content storage
- User preferences and settings
- Behavioral tracking data

**Redis (Cache & Real-time)**
- Session storage
- Campaign state (in-flight campaigns)
- Computed segments (user tags)
- Rate limiting counters
- Real-time metrics aggregation
- Message queues (Redis Streams)
- Leaderboards and rankings

**BigQuery/Snowflake (Data Warehouse)**
- Historical campaign data
- Customer analytics
- Predictive model training data
- Business intelligence queries
- Long-term archival
- Cross-tenant analytics

### Data Schema Patterns

**Multi-tenancy Approach:**
- All tables include `workspace_id` or `tenant_id`
- Row-level security using `workspace_id` filters
- Indexes on `(workspace_id, id)` for fast queries
- Data isolation at database level

**Event Sourcing** (for auditing):
- All state changes captured as events
- Event log stores all historical changes
- Current state rebuilt from events
- Supports complete audit trail

**Time-series Optimization:**
- Partitioning by time period (daily, monthly)
- Compression of old data
- Rollup tables for aggregated metrics
- Retention policies for old data

### Database Scaling Strategy

**Horizontal Scaling:**
- Read replicas for read-heavy workloads
- Sharding by `workspace_id` for large deployments
- Separate databases per data domain (campaign, analytics, etc.)

**Vertical Scaling:**
- Connection pooling (PgBouncer)
- Query optimization and indexing
- Materialized views for complex queries
- Query caching

**Data Archival:**
- Move cold data to separate archive databases
- Compress and store in object storage (S3)
- Separate analytics database for historical data

---

## Services Architecture

### Service Lifecycle

**Service Startup:**
1. Load configuration from environment/config server
2. Connect to databases and initialize connection pools
3. Connect to message brokers and subscribe to topics
4. Initialize caches
5. Register service with service discovery
6. Perform health checks
7. Ready for traffic

**Service Shutdown:**
1. Stop accepting new requests
2. Allow in-flight requests to complete (graceful shutdown timeout)
3. Unsubscribe from message topics
4. Flush pending events
5. Deregister from service discovery
6. Close database connections

### Service Discovery

**Kubernetes-native** (for K8s deployments):
- Services discovered via DNS
- Environment variables for service endpoints
- Load balancing built-in

**Consul or Eureka** (for traditional deployments):
- Service registration on startup
- Health checks every 10 seconds
- Load balancing and failover
- Service discovery client libraries

### Service Health & Monitoring

**Health Check Endpoints:**
- `/health` - Basic liveness check
- `/ready` - Readiness check (dependencies available)
- `/metrics` - Prometheus metrics

**Monitoring Metrics:**
- Request count and latency (p50, p95, p99)
- Error rates (4xx, 5xx)
- Database connection pool utilization
- Cache hit/miss rates
- Message queue lag
- CPU and memory usage
- Disk I/O

**Alerting:**
- High error rates (>1% 5xx errors)
- High latency (p99 > threshold)
- Service down or slow to respond
- Database connection pool exhaustion
- Disk space running low
- Message queue lag > threshold

---

## AI/ML Layer

### Architecture Overview

**Three-tier ML architecture:**

#### 1. **Feature Engineering & Data Preparation**
- Feature computation from raw events
- Feature normalization and scaling
- Feature store (Feast) for sharing features across models
- Training data pipeline
- Batch and real-time feature computation

#### 2. **Model Training & Management**
- Model training pipeline (Airflow/Kubeflow)
- Experiment tracking (MLflow)
- Model versioning and registry
- Hyperparameter tuning
- Cross-validation and evaluation
- A/B testing of model versions
- Model performance monitoring

#### 3. **Model Serving & Inference**
- Real-time inference API
- Batch prediction jobs
- Model serving infrastructure (TensorFlow Serving, MLflow)
- Fallback and graceful degradation
- Inference caching
- Model monitoring and alerts

### ML Models & Use Cases

#### **1. Send Time Optimization**
- **Input**: User historical data, campaign type, day of week, user timezone
- **Output**: Optimal send time for each user
- **Model Type**: Classification/Ranking model
- **Inference Latency**: <100ms per user
- **Retraining**: Daily/Weekly
- **Success Metric**: 10%+ improvement in open rates

#### **2. Subject Line Optimization**
- **Input**: Historical subject lines, opens, clicks, user segments
- **Output**: Optimized subject line suggestions
- **Model Type**: Generative model (LSTM, Transformer)
- **Inference Latency**: <500ms per subject
- **Retraining**: Weekly
- **Success Metric**: 10%+ improvement in open rates

#### **3. Churn Prediction**
- **Input**: User activity, engagement metrics, campaign history, purchase data
- **Output**: Probability of user churning in next 30/60/90 days
- **Model Type**: Binary classification (XGBoost, LightGBM)
- **Inference Latency**: <100ms per user
- **Retraining**: Weekly
- **Success Metric**: 80%+ accuracy, 70%+ precision

#### **4. Conversion Prediction**
- **Input**: User profile, campaign content, historical conversions, engagement
- **Output**: Probability of conversion
- **Model Type**: Binary classification
- **Inference Latency**: <100ms
- **Retraining**: Weekly
- **Success Metric**: 75%+ accuracy

#### **5. Next Best Action Recommendation**
- **Input**: User profile, campaign history, content preferences, segment
- **Output**: Recommended next action (email, SMS, content, wait)
- **Model Type**: Ranking/Recommendation model
- **Inference Latency**: <200ms
- **Retraining**: Daily
- **Success Metric**: 20%+ improvement in engagement

#### **6. Engagement Prediction**
- **Input**: User activity, content type, channel, time of day
- **Output**: Expected engagement rate
- **Model Type**: Regression (engagement score)
- **Inference Latency**: <100ms
- **Retraining**: Weekly
- **Success Metric**: Improves campaign selection accuracy

#### **7. Content Recommendation**
- **Input**: User interests, historical preferences, content metadata
- **Output**: Ranked list of recommended content
- **Model Type**: Collaborative filtering, Content-based filtering
- **Inference Latency**: <300ms
- **Retraining**: Daily
- **Success Metric**: 15%+ improvement in CTR

#### **8. Sentiment Analysis**
- **Input**: User-generated content, email text, feedback
- **Output**: Sentiment score (positive, negative, neutral)
- **Model Type**: NLP classification
- **Inference Latency**: <200ms
- **Retraining**: Continuous
- **Success Metric**: >85% accuracy

### Feature Store Architecture

**Feast Feature Store:**
- **Online Store**: Redis (for real-time feature lookups)
- **Offline Store**: BigQuery (for training data)
- **Features**:
  - User behavioral features (activity count, last activity date)
  - Campaign engagement features (opens, clicks, conversions)
  - Segment membership features
  - Purchase history features
  - Temporal features (day of week, time of day)

### Model Serving Infrastructure

**TensorFlow Serving / MLflow:**
- Load multiple model versions simultaneously
- A/B test models in production
- Auto-scaling based on request volume
- Model versioning and rollback
- Request batching for optimization
- Fallback to previous version on errors

**Inference Pipeline:**
1. Request arrives at inference endpoint
2. Extract user ID and context
3. Look up features from Feature Store
4. Run prediction through model
5. Apply business rules and constraints
6. Return prediction with confidence score
7. Log prediction for monitoring

### Model Monitoring & Retraining

**Model Performance Monitoring:**
- Track prediction accuracy vs actual outcomes
- Detect data drift (input distribution changes)
- Detect model drift (prediction distribution changes)
- Alert on performance degradation
- Compare model versions in production

**Automated Retraining Pipeline:**
1. Schedule training job (daily/weekly)
2. Fetch training data from data warehouse
3. Feature engineering and preparation
4. Model training and validation
5. Evaluate model performance
6. If performance > current model: deploy new version
7. If performance < threshold: alert data science team

---

## API Layer

### API Gateway Architecture

**API Gateway Responsibilities:**
- Request routing to microservices
- Authentication and authorization
- Rate limiting and throttling
- Request/response logging
- API versioning
- Schema validation
- Request transformation
- Response formatting
- Error handling and standardization

**Technologies:**
- Kong (on-premise/cloud)
- AWS API Gateway (if AWS)
- Custom Node.js/Go service (for control)

### REST API Design

**API Structure:**
```
GET    /api/v1/workspaces/{id}/campaigns
GET    /api/v1/workspaces/{id}/campaigns/{campaignId}
POST   /api/v1/workspaces/{id}/campaigns
PUT    /api/v1/workspaces/{id}/campaigns/{campaignId}
DELETE /api/v1/workspaces/{id}/campaigns/{campaignId}

GET    /api/v1/workspaces/{id}/segments
GET    /api/v1/workspaces/{id}/audiences
GET    /api/v1/workspaces/{id}/workflows
GET    /api/v1/workspaces/{id}/reports
```

**Response Format:**
```json
{
  "status": "success|error",
  "data": { /* payload */ },
  "error": { "code": "...", "message": "..." },
  "meta": { "timestamp": "...", "version": "v1" }
}
```

### GraphQL API (Optional)

For complex queries and real-time subscriptions:
- Schema definition for campaigns, segments, reports
- Query resolvers connecting to microservices
- Mutation resolvers for mutations
- Subscription resolvers using WebSocket
- Schema stitching across service domains

### WebSocket API

Real-time updates for:
- Campaign status changes
- Workflow execution updates
- Real-time metrics/analytics
- Notifications and alerts
- Collaborative editing (workflow builder)

**Connection Management:**
- JWT token in connection URL
- Heartbeat every 30 seconds
- Automatic reconnection with exponential backoff
- Message compression for large payloads

### API Versioning Strategy

**URL-based versioning** (`/api/v1/`, `/api/v2/`):
- Breaking changes create new version
- Sunset old versions with 6-month notice
- Support 2-3 versions simultaneously
- Gradual migration path for clients

### Rate Limiting

**Per-workspace rate limits:**
- 1,000 requests per minute (standard tier)
- 5,000 requests per minute (professional)
- 10,000 requests per minute (enterprise)
- Burst capacity: 2x rate limit

**By endpoint:**
- Campaign creation: 100/minute
- Segment evaluation: 500/minute
- Report generation: 50/minute
- Data export: 10/minute

---

## Authentication & Authorization

### Authentication Flow

#### **1. User Registration**
1. User submits email and password
2. Validate email format and password strength
3. Hash password with bcrypt (12 salt rounds)
4. Create user record in PostgreSQL
5. Send verification email with token
6. User clicks verification link
7. Mark email as verified
8. User can now login

#### **2. Login Flow**
1. User submits email and password
2. Fetch user from database
3. Compare password hash (bcrypt.compare)
4. If invalid: return error, log attempt
5. Check if MFA enabled
6. If MFA enabled: send MFA code (TOTP/SMS)
7. If MFA disabled: skip MFA
8. Generate JWT tokens (access + refresh)
9. Store refresh token in Redis
10. Return tokens to client

#### **3. Token Management**
- **Access Token**:
  - Lifetime: 15 minutes
  - Claim: `{ userId, workspaceId, roles, permissions }`
  - Signed with RS256 (asymmetric)
  
- **Refresh Token**:
  - Lifetime: 7 days
  - Stored in Redis with user ID
  - Can be revoked (logout)
  - Single-use or multi-use with rotation

#### **4. Token Refresh**
1. Client sends refresh token
2. Verify token signature
3. Check token still in Redis
4. Generate new access token
5. Optionally rotate refresh token
6. Return new access token

#### **5. Logout**
1. Client sends access token + refresh token
2. Invalidate refresh token in Redis (TTL)
3. Add access token to blacklist (TTL = expiry time)
4. Client discards tokens

### OAuth2 / OpenID Connect Integration

**Supported Providers:**
- Google
- Microsoft
- LinkedIn
- GitHub

**OAuth2 Flow:**
1. Frontend redirects to `/oauth/authorize?provider=google`
2. Backend redirects to provider's auth endpoint
3. User authenticates with provider
4. Provider redirects to backend callback with code
5. Backend exchanges code for access token
6. Backend fetches user info from provider
7. Create/update user in database
8. Generate application JWT tokens
9. Redirect frontend to app with tokens

**Token Storage:**
- Provider access tokens stored encrypted in database
- Refresh tokens stored encrypted in database
- Used for integrations requiring provider API access

### Multi-Factor Authentication (MFA)

**TOTP (Time-based One-Time Password):**
1. User enables TOTP in settings
2. Backend generates shared secret
3. Frontend displays QR code for authenticator app
4. User scans QR code with Authenticator app
5. On login, user enters 6-digit code
6. Backend verifies code using TOTP algorithm
7. Accept or reject login

**SMS-based OTP:**
1. User enables SMS MFA
2. Add phone number
3. On login, backend generates 6-digit OTP
4. Send via Twilio
5. User enters code
6. Backend verifies code
7. Accept or reject login

**Backup Codes:**
- Generate 10 single-use backup codes
- User stores securely
- Can use if authenticator app lost

### Authorization & RBAC

**Role Hierarchy:**
```
Admin
├─ Manager
│  ├─ User
│  │  └─ Viewer
```

**Roles & Permissions:**

| Role | Permissions |
|------|-------------|
| Admin | All actions: create, read, update, delete workspaces/teams/campaigns |
| Manager | Create/edit/delete campaigns, segments, workflows; manage team members |
| User | Create/edit own campaigns; view reports; create segments |
| Viewer | View-only access to campaigns, reports, dashboards |

**Custom Roles (Enterprise):**
- Create custom roles with specific permission sets
- Delegate specific workflows (approval, review)
- Restrict by resource type (campaigns only, segments only)

**Permission Enforcement:**
- Check permissions on every API request
- Policy-based access control (PBAC)
- Attribute-based access control (ABAC) for advanced cases
- Row-level security (users only see their workspace data)

### API Key Authentication

**API Key Generation:**
1. User generates API key in settings
2. Backend generates random 32-byte key
3. Hash key with SHA256
4. Store hash in database with creation date, workspace ID
5. Return unhashed key to user (only once)
6. User stores in environment

**API Key Usage:**
1. Client sends HTTP header: `Authorization: Bearer {api-key}`
2. Backend hashes key and looks up in database
3. Verify key hasn't expired
4. Verify workspace and permissions
5. Process request

**API Key Rotation:**
- Manual rotation: user generates new key, deletes old
- Automatic rotation: system rotates old keys after 90 days
- Expiration: configurable (default 1 year)

### Session Security

**Session Storage (Redis):**
- Session ID → `{ userId, workspaceId, createdAt, lastActivityAt, userAgent, ipAddress }`
- TTL: 24 hours from last activity
- Automatic cleanup of expired sessions

**Session Validation:**
- Check session exists in Redis
- Verify IP address hasn't changed dramatically
- Verify user agent consistency
- Detect concurrent logins from different IPs

**Session Invalidation:**
- Logout: explicit invalidation
- Timeout: 30 minutes of inactivity
- Password change: invalidate all sessions
- Admin action: force logout user

---

## Automation Engine

### Workflow Architecture

The automation engine is the core of campaign orchestration and marketing automation.

### Workflow Definition

**Workflow Structure:**
```json
{
  "id": "workflow-123",
  "name": "Welcome Series",
  "workspaceId": "workspace-1",
  "enabled": true,
  "triggers": [
    {
      "type": "segment_entry",
      "segmentId": "segment-1",
      "description": "When user enters segment"
    }
  ],
  "nodes": [
    {
      "id": "node-1",
      "type": "wait",
      "params": { "duration": 3600 }
    },
    {
      "id": "node-2",
      "type": "send_email",
      "params": { "templateId": "template-1" }
    },
    {
      "id": "node-3",
      "type": "decision",
      "rules": [
        { "condition": "email_opened", "trueBranch": "node-4" },
        { "condition": "email_not_opened", "falseBranch": "node-5" }
      ]
    }
  ]
}
```

### Trigger Types

**User Action Triggers:**
- User joins segment
- User leaves segment
- Email opened/clicked
- Link clicked
- Form submitted
- Purchase completed
- Custom event

**Time-based Triggers:**
- On a specific date/time
- Every day at specific time
- On recurring schedule (weekly, monthly)
- N days after user joined

**External Triggers:**
- Webhook received
- CRM event (lead creation, deal won)
- Calendar date

### Workflow Execution

**Execution Flow:**
1. Trigger evaluates and matches users
2. For each matched user:
   - Create workflow execution instance
   - Execute nodes sequentially
   - Process decisions and branching
   - Execute actions (send email, etc.)
   - Wait nodes pause execution
   - Mark execution complete

**State Management:**
- Workflow execution state stored in database
- In-flight executions tracked in cache
- Supports pause/resume of workflows
- Supports branching and re-entry

**Execution Engine (Apache Temporal):**
- Distributed workflow execution
- Durability and recovery
- Retry logic and exponential backoff
- Long-running workflow support
- Visibility into execution history

### Workflow Actions

**Communication Actions:**
- Send Email (template rendering, personalization)
- Send SMS (character limit checking)
- Send Push Notification
- Create In-app Message

**Data Actions:**
- Update User Property (set custom attribute)
- Add to Segment (dynamic segment update)
- Remove from Segment
- Increment Counter
- Append to List

**Integration Actions:**
- Call Webhook (custom HTTP call)
- Create Salesforce Lead/Opportunity
- Update HubSpot Contact
- Trigger Zapier/Make workflow

**Automation Actions:**
- Trigger Another Workflow
- Wait N seconds/minutes/days
- Wait for Condition
- Decision/Branching
- Go to Node (loop control)

### Personalization in Workflows

**Personalization Tokens:**
- `{{user.firstName}}` - User first name
- `{{user.email}}` - User email
- `{{user.customProperty}}` - Custom attributes
- `{{campaign.name}}` - Campaign name
- `{{segment.name}}` - Segment name
- `{{date.today}}` - Current date

**Dynamic Content Blocks:**
- Different content based on user segment
- Different content based on user properties
- A/B tested variants
- Conditional blocks

**Performance Optimization:**
- Pre-compute personalization tokens
- Cache computed content
- Batch personalization for large audiences

### Workflow Scheduling

**Batch Processing:**
- Queue users for workflow entry
- Process in batches (1000 users/batch)
- Distribute across workers
- Rate limit to avoid overwhelming email service

**Real-time Processing:**
- Immediate workflow entry for real-time triggers
- <5 second execution latency target
- High-concurrency worker pool

### Error Handling & Retry

**Failure Types:**
- Transient: email service timeout, network error
- Permanent: invalid email address, user not found
- Business rule: user unsubscribed, frequency capped

**Retry Strategy:**
- Transient errors: exponential backoff (1s, 2s, 4s, 8s, 16s, 32s)
- Permanent errors: skip and log
- Max retries: 5

**Dead Letter Queue:**
- Failed workflow executions moved to DLQ
- Manual review and retry
- Alerting for DLQ buildup

---

## Infrastructure

### Cloud Architecture

**Multi-cloud capable:**
- AWS, Google Cloud, Azure
- Hybrid cloud support
- Self-hosted option

### Kubernetes Deployment

**Cluster Architecture:**
```
Master Nodes (3)
├─ API Server
├─ Controller Manager
├─ Scheduler
├─ etcd

Worker Nodes (10-100+, auto-scaling)
├─ API Gateway (Pods)
├─ Microservices (Pods)
├─ Async Workers (Pods)
├─ AI/ML Services (Pods)
└─ Data Processing (Pods)

Persistent Storage
├─ PostgreSQL (StatefulSet)
├─ Redis (StatefulSet)
├─ MongoDB (StatefulSet)
└─ Distributed Volumes (EBS, PD)

Networking
├─ Service mesh (Istio/Linkerd)
├─ Ingress controller
├─ Network policies
└─ Service discovery

Monitoring & Logging
├─ Prometheus (metrics)
├─ Grafana (dashboards)
├─ ELK/DataDog (logs)
└─ Jaeger (tracing)
```

### Container Architecture

**Docker Images:**
- Node.js base image (Alpine Linux)
- Single responsibility per image
- Multi-stage builds for optimization
- Image scanning for vulnerabilities
- Registry: Docker Hub, ECR, GCR

**Image Layers:**
```
FROM node:18-alpine
RUN npm install -g pnpm
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --prod
COPY . .
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### Service Mesh (Istio)

**Features:**
- Automatic load balancing
- Circuit breaking and retry logic
- Request routing based on rules
- Mutual TLS for service-to-service communication
- Distributed tracing
- Rate limiting

### Persistent Storage

**Database Persistence:**
- Volume snapshots for backups
- Replication for HA
- Point-in-time recovery capability
- Encryption at rest

**Distributed Storage (S3/GCS):**
- Campaign files (templates, attachments)
- Report exports
- Backup files
- Media files

### Network Architecture

**Networking Layers:**
1. **Ingress Layer**: Load balancer, SSL/TLS termination, rate limiting
2. **Service Mesh Layer**: Service-to-service communication, mTLS
3. **Pod Network**: CNI plugin (Calico, Weave)
4. **Internal DNS**: Kubernetes DNS for service discovery

**Network Policies:**
- Deny all ingress by default
- Allow only necessary traffic between services
- Isolate workspaces/tenants at network level
- Egress control (limit external calls)

### Secrets Management

**Secrets Storage:**
- HashiCorp Vault (recommended)
- AWS Secrets Manager
- Kubernetes Secrets (encrypted at rest)

**Secret Types:**
- Database credentials
- API keys for external services
- OAuth tokens
- Encryption keys
- TLS certificates

**Rotation:**
- Database credentials: 90 days
- API keys: 6 months
- OAuth tokens: per provider (1 year)
- TLS certificates: 90 days

---

## Scaling Strategy

### Horizontal Scaling

#### **Frontend Scaling**
- Serve from CDN (CloudFlare, Akamai)
- Multiple frontend deployments
- Geographic distribution
- Edge computing for reduced latency

#### **API Gateway Scaling**
- Multiple gateway instances (min 3 for HA)
- Load balancing (round-robin, least connections)
- Auto-scaling based on request count
- Target: keep response time <100ms

#### **Microservices Scaling**
- Individual service scaling based on demand
- CPU-based scaling (target 70% utilization)
- Memory-based scaling (target 80% utilization)
- Custom metrics-based scaling
- Minimum 2 replicas for HA

**Auto-scaling Rules:**
- Campaign Service: 3-50 replicas
- Email Service: 5-100 replicas (peak demand)
- Analytics Service: 2-20 replicas
- Workflow Service: 3-50 replicas

#### **Database Scaling**
- Read replicas for read-heavy queries
- Sharding for write-heavy workloads
- Connection pooling to reduce overhead
- Query optimization and caching

#### **Cache Scaling**
- Redis cluster for distributed caching
- Partition cache by workspace ID
- Cache warming strategies
- TTL policies for cache invalidation

#### **Message Queue Scaling**
- Kafka partitions based on throughput
- Multiple consumer groups
- Parallel consumption
- Rebalancing for load distribution

### Vertical Scaling

- Increase CPU/memory for resource-constrained services
- Optimize database indexes
- Improve query performance
- Reduce memory footprint of services

### Load Distribution

**Request Routing:**
- Geographic routing: direct users to nearest datacenter
- Weighted routing: gradual rollout of new versions
- Canary releases: 5% → 25% → 50% → 100%
- Blue-green deployments: instant cutover

**Capacity Planning:**
- Peak hour capacity: 10x average load
- Burst capacity: 20x average load
- Growth projection: 50% YoY
- Spare capacity: 30% headroom

### Performance Optimization

**Caching Strategy:**
- L1: Browser cache (static assets, 1 year)
- L2: CDN cache (API responses, 1 minute)
- L3: Application cache (Redis, 5-60 minutes)
- L4: Database cache (query results, 1-10 minutes)

**Database Query Optimization:**
- Minimize query count per request
- Use database indexes efficiently
- Denormalize for read performance
- Aggregate offline (batch)

**API Response Optimization:**
- Paginate large result sets (1000 items/page)
- Lazy load related data
- Return only requested fields
- Compress responses (gzip, brotli)

---

## Inter-Service Communication

### Communication Patterns

#### **1. Synchronous REST/HTTP**
**Use Cases:** Data lookups, permission checks, immediate responses

**Example:**
```
Campaign Service → User Service
GET /api/users/{userId}/permissions?workspace={workspaceId}
```

**Characteristics:**
- Request/response model
- Blocking (caller waits)
- Real-time feedback
- Limited to <5s timeouts
- Requires both services online

**Error Handling:**
- Timeout: fallback to cache or default
- 5xx error: retry with exponential backoff
- 4xx error: propagate to client

#### **2. Asynchronous Message Queue**
**Use Cases:** Background tasks, eventual consistency, decoupling

**Example:**
```
Campaign Service → Kafka topic "campaign.execute"
→ Email Service consumes and sends emails

Message:
{
  "campaignId": "campaign-1",
  "userId": "user-1",
  "templateId": "template-1",
  "personalization": { ... }
}
```

**Characteristics:**
- Fire-and-forget
- Non-blocking
- Eventual consistency
- Scales to millions of messages
- Services can be offline

**Message Ordering:**
- Same user: ordered (partition key = userId)
- Different users: unordered
- Exactly-once semantics using idempotency keys

#### **3. Event Streaming**
**Use Cases:** Real-time updates, analytics, data pipeline

**Example:**
```
Email Service → Kafka topic "email.events"
Event: { type: "email.opened", userId, campaignId, timestamp }

Analytics Service consumes in real-time
Dashboard receives updates via WebSocket
```

**Characteristics:**
- Event log with replay capability
- Multiple consumers per topic
- Exactly-once processing guarantees
- Long retention (7-30 days)

#### **4. Service-to-Service RPC (gRPC)**
**Use Cases:** High-performance communication, streaming

**Example:**
```
Campaign Service → Segment Service
rpc ComputeSegment(request) returns (response) {}

Streaming:
rpc StreamSegmentMembers(request) returns (stream members) {}
```

**Characteristics:**
- Protocol Buffers for schema
- HTTP/2 multiplexing
- Binary format (faster than JSON)
- Bi-directional streaming
- Connection pooling
- Load balancing built-in

### Communication Failure Patterns

**Circuit Breaker Pattern:**
- Track failure rate per downstream service
- If failure rate > threshold (50%): open circuit
- Stop sending requests (fail fast)
- After timeout: try half-open state
- If success: close circuit
- If failure: reopen circuit

```
Closed (normal) 
  → Open (stop requests after failures)
  → Half-open (test if service recovered)
  → Closed (resume normal)
```

**Retry Policy:**
```
Retry with exponential backoff:
Attempt 1: immediate
Attempt 2: wait 1s
Attempt 3: wait 2s
Attempt 4: wait 4s
Attempt 5: wait 8s
Max attempts: 5
Jitter: random 0-1s to prevent thundering herd
```

**Fallback Strategies:**
- Return cached data from last successful call
- Return default/empty response
- Queue for retry later
- Degrade functionality gracefully

### Service Mesh (Istio)

**Istiod Control Plane:**
- Configuration management
- Certificate generation (mTLS)
- Policy enforcement
- Telemetry collection

**Envoy Sidecar Proxies:**
- Deployed alongside every service
- Intercept all traffic (inbound/outbound)
- Service discovery
- Load balancing
- Retry logic
- Circuit breaking
- Tracing integration
- Metrics collection

**Service-to-Service Communication Flow:**
```
Service A
  ↓
Envoy Sidecar (mTLS client)
  ↓ (encrypted)
Network
  ↓ (encrypted)
Envoy Sidecar (mTLS server)
  ↓
Service B
```

### Request Tracing

**Distributed Tracing (Jaeger):**
- Trace ID propagated across service calls
- Span per service processing step
- Timestamps for latency analysis
- Error tracking across services
- Performance bottleneck identification

**Trace Structure:**
```
Trace: user_login (total: 250ms)
├─ Frontend (10ms): prepare request
├─ API Gateway (5ms): route and auth
├─ User Service (50ms): lookup user
│  ├─ DB Query (40ms)
│  └─ Redis Cache Check (5ms)
├─ Auth Service (30ms): validate password
├─ Token Service (25ms): generate JWT
│  ├─ DB Query (10ms)
│  └─ Redis Store (5ms)
└─ Frontend (130ms): receive and render
```

---

## Data Flow

### Campaign Execution Data Flow

```
1. User creates campaign
   Frontend → API Gateway → Campaign Service → PostgreSQL

2. User schedules campaign
   Campaign Service → Scheduler → Kafka topic "campaign.scheduled"

3. At scheduled time
   Scheduler → Kafka topic "campaign.execute"
   
4. Campaign Execution begins
   Campaign Service (consumer) 
   → Fetch segment members from Segment Service
   → Fetch personalization data
   → Queue email jobs to message broker
   
5. Email sending
   Email Service (worker) consumes from queue
   → Render email template (personalization)
   → Call SendGrid API
   → Store delivery status in PostgreSQL
   → Emit "email.sent" event to Kafka
   
6. Email tracking
   Email Service receives webhook from SendGrid
   → "email.opened" event
   → Store in TimescaleDB
   → Emit Kafka event
   
7. Real-time metrics
   Analytics Service consumes "email.sent" and "email.opened"
   → Aggregate metrics
   → Update Redis cache
   → Emit WebSocket update to Dashboard
   
8. Dashboard displays
   Frontend WebSocket receives update
   → Re-render dashboard with new metrics
```

### Workflow Automation Data Flow

```
1. Workflow trigger fires
   Event (e.g., "user.segment_entry") → Kafka topic "workflow.triggers"

2. Workflow engine processes
   Temporal Worker consumes trigger
   → Evaluate trigger conditions
   → Find matching users
   
3. For each user
   → Fetch user profile (cache/DB)
   → Execute workflow nodes
   → If email node: call Email Service
   → If decision node: evaluate conditions
   → If wait node: schedule continuation
   
4. Workflow state persisted
   → Database stores execution state
   → Durability for recovery
   
5. User action triggers next step
   → User opens email → "email.opened" event
   → Analytics checks decision conditions
   → Continues workflow to next branch
```

### Analytics Data Pipeline

```
1. Events captured
   Frontend/Services emit events
   → Email opened, click, conversion, user activity
   → Kafka topic "analytics.events"

2. Stream processing (Kafka Streams/Flink)
   → Filter, enrich, aggregate events
   → Join with user/campaign data
   → Compute metrics

3. Time-windowed aggregation
   → 1-minute windows: real-time dashboard
   → 1-hour windows: analytics
   → 1-day windows: reports
   
4. Store aggregations
   → Redis: real-time (1-minute data)
   → TimescaleDB: historical (hourly rollups)
   → BigQuery: long-term storage (daily snapshots)

5. Dashboards query data
   → Real-time: Redis
   → Historical: TimescaleDB
   → Deep analytics: BigQuery
```

---

## Security Architecture

### Defense-in-Depth Layers

**Layer 1: Network Security**
- Web Application Firewall (WAF)
- DDoS protection
- IP whitelisting
- VPC isolation
- Private subnets for databases

**Layer 2: API Security**
- Rate limiting
- Request validation
- API key authentication
- JWT token validation
- CORS policy enforcement

**Layer 3: Application Security**
- Input validation and sanitization
- SQL injection prevention (parameterized queries)
- XSS prevention (HTML escaping)
- CSRF token validation
- Secure session management

**Layer 4: Data Security**
- Encryption in transit (TLS 1.3)
- Encryption at rest (AES-256)
- Field-level encryption for sensitive data
- Key rotation
- Secure key management (Vault)

**Layer 5: Infrastructure Security**
- Container image scanning
- Pod security policies
- RBAC for K8s access
- Network policies
- Audit logging

### Data Encryption

**In Transit:**
- TLS 1.3 for all HTTP/HTTPS
- mTLS for service-to-service
- Encrypted database connections
- VPN for external integrations

**At Rest:**
- Database encryption (transparent encryption)
- Object storage encryption (S3 SSE)
- Backup encryption
- Disk encryption on servers

**Application-Level:**
- OAuth tokens encrypted in database
- Passwords hashed with bcrypt (12 rounds)
- Credit card data: never stored (PCI-DSS compliant)
- Sensitive data: field-level encryption

### Secrets Management

**Secret Rotation:**
- Database passwords: 90-day rotation
- API keys: 180-day rotation
- TLS certificates: 90-day rotation
- OAuth tokens: per-provider policies

**Secret Access Audit:**
- All secret access logged
- Who accessed which secret
- When and from where
- Failed access attempts

### Compliance & Audit

**Compliance Frameworks:**
- SOC 2 Type II
- GDPR/CCPA data protection
- HIPAA (if medical data)
- PCI-DSS (if payment data)

**Audit Logging:**
- All user actions logged
- API access logged
- Database queries logged (slow queries)
- Configuration changes logged
- Authentication events logged

**Data Privacy:**
- User data export capability (GDPR)
- Right to deletion (GDPR)
- Consent management
- Privacy policy enforcement
- Cookie consent

### Vulnerability Management

**Scanning:**
- Dependency scanning (Snyk, npm audit)
- Container image scanning (Trivy)
- Static code analysis (SonarQube)
- Dynamic testing (OWASP ZAP)

**Remediation:**
- Patch management process
- Regular security updates
- Vulnerability response SLA
- Security incident response plan

---

## Deployment Architecture

### CI/CD Pipeline

**Source Code:**
- Git repository (GitHub)
- Feature branches, PR reviews
- Branch protection rules
- Squash commits on merge

**Build Pipeline (GitHub Actions):**
1. Trigger on push to main/develop
2. Checkout code
3. Run tests (unit, integration)
4. Build Docker image
5. Push to registry
6. Run security scans
7. Generate artifacts

**Deployment Stages:**
1. **Development**: Every push to develop
2. **Staging**: Every push to main (1 hour delay for smoke tests)
3. **Production**: Manual approval from release manager

**Deployment Strategy:**
- Canary: 5% → 25% → 50% → 100%
- Blue-green: instant switch
- Rolling: gradual pod replacement

### Monitoring & Observability

**Monitoring Stack:**
- Prometheus: metrics collection
- Grafana: dashboards and alerting
- DataDog or New Relic: application performance
- ELK Stack or Splunk: centralized logging
- Jaeger: distributed tracing

**Key Metrics:**
- Request rate, latency, error rate (RED)
- CPU, memory, disk usage (USE)
- Database connection pool utilization
- Message queue lag
- Cache hit/miss rates

**Alerting:**
- Error rate > 1%
- Latency p99 > 1s
- Service unavailable
- Database connection pool > 80%
- Message queue lag > 5 minutes
- Disk space < 10%

### Logging

**Log Levels:**
- ERROR: failures, exceptions, invalid states
- WARN: degraded performance, retries
- INFO: significant events (login, campaign start)
- DEBUG: detailed execution flow (development only)

**Log Structure:**
```json
{
  "timestamp": "2024-07-15T10:30:00Z",
  "level": "INFO",
  "service": "campaign-service",
  "traceId": "abc123",
  "userId": "user-1",
  "workspaceId": "workspace-1",
  "message": "Campaign created",
  "campaignId": "campaign-1"
}
```

**Retention Policies:**
- Real-time logs: 7 days
- Archived logs: 1 year
- Compliance logs (audit): 7 years

---

## Conclusion

This architecture is designed to:

✅ **Scale horizontally** to millions of campaigns and users
✅ **Process events in real-time** for immediate feedback
✅ **Provide AI-driven insights** through embedded ML
✅ **Maintain high availability** with 99.99% uptime
✅ **Ensure data security** with encryption and compliance
✅ **Support extensibility** through APIs and integrations
✅ **Enable observability** with comprehensive monitoring
✅ **Optimize for performance** through caching and optimization
✅ **Support multi-tenancy** with data isolation
✅ **Future-proof** for emerging technologies

The architecture evolves with the product through Phases 0-10, progressively adding AI, analytics, enterprise features, and autonomous capabilities while maintaining stability and performance.

---

**Created: July 15, 2026**
**Last Updated: July 15, 2026**
**Status: Complete - Ready for Implementation**
**Next: Create detailed component specifications and coding standards**
