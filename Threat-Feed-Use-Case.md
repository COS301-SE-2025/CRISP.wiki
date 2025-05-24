# User Story: Threat Feed Publishing and Consumption

## Overview
**As a** CRISP platform user (Security Analyst, Administrator, or External System),  
**I want to** publish curated threat intelligence feeds and consume relevant threat feeds from external sources and partner organizations  
**So that** I can contribute to collective cybersecurity defense by sharing my organization's validated threat intelligence while benefiting from timely, relevant threat information from trusted sources and the broader security community.

## User Roles
- **Security Analyst**: Front-line security professionals who curate threat intelligence, manage external feed sources, and consume threat data for security operations
- **Administrator**: System administrators who configure feed access policies, manage organizational publishing settings, and oversee feed validation processes
- **CRISP System**: The automated platform components that handle feed ingestion, validation, serving, and inter-system communication
- **External System - Feed Provider**: External threat intelligence providers, partner CRISP instances, and third-party security platforms that provide or consume feeds

## Narrative
The CRISP platform facilitates comprehensive threat intelligence sharing through standardized feed publishing and consumption mechanisms. Security analysts curate high-quality threat intelligence from their organization's security operations and external sources, while administrators ensure proper access controls and validation standards. The system automatically ingests, validates, and serves threat feeds using STIX/TAXII protocols, enabling seamless integration with external threat intelligence providers and consumer systems. This creates a collaborative ecosystem where organizations can both contribute to and benefit from collective threat intelligence while maintaining appropriate security and trust controls.

---

## Acceptance Criteria

### 1. Manage External Feed Sources

#### **AC1.1** - External Source Registration (Functional)
- As a Security Analyst, I can register new external threat intelligence sources:
  - TAXII server endpoints with authentication credentials
  - REST API feeds with API keys and authentication methods
  - Partner CRISP instances with trust certificates
  - Commercial threat intelligence providers (VirusTotal, AbuseIPDB, etc.)
  - Government and industry sharing platforms (e.g., MISP instances)

#### **AC1.2** - Source Configuration Management (Functional)
- I can configure external sources with:
  - Collection schedules (real-time, hourly, daily, weekly)
  - Data type filters (IoCs, TTPs, malware families, campaigns)
  - Quality thresholds and confidence levels
  - Industry relevance filters
  - Geographic and language preferences
  - Rate limiting and API quota management

#### **AC1.3** - Source Health Monitoring (Functional)
- The system continuously monitors external source health:
  - Connection status and availability
  - Data quality metrics and validation rates
  - Update frequency and freshness indicators
  - Error rates and authentication issues
  - Performance metrics and response times

#### **AC1.4** - Source Authentication and Security (Security)
- Secure handling of external source credentials:
  - Encrypted storage of API keys and certificates
  - Certificate-based authentication for TAXII sources
  - OAuth 2.0 support for modern APIs
  - Automatic credential rotation where supported
  - Access logging and audit trails

### 2. Ingest and Validate External Feed Data

#### **AC2.1** - Automated Data Ingestion (Functional)
- The CRISP System automatically ingests data from configured sources:
  - TAXII 2.1 collection polling
  - REST API endpoint polling with basic pagination support
  - File-based imports (STIX bundles, CSV, JSON)
  - Scheduled batch processing for external sources
  - Basic error handling and retry mechanisms

#### **AC2.2** - STIX/TAXII Data Validation (Functional)
- All ingested data undergoes comprehensive validation:
  - STIX 2.1 schema compliance verification
  - TAXII protocol compliance checking
  - Data integrity and completeness validation
  - Duplicate detection and deduplication
  - Malformed data rejection with detailed error reporting

#### **AC2.3** - Content Quality Assessment (Functional)
- Automated quality assessment of ingested threat intelligence:
  - Confidence score calculation based on source reputation
  - Freshness evaluation and age-based scoring
  - Relevance scoring based on organizational context
  - False positive likelihood assessment
  - Cross-reference validation with multiple sources

#### **AC2.4** - Data Enrichment and Normalization (Functional)
- Enhancement of ingested data for consistency:
  - Standardization of indicator formats and classifications
  - Geographic and organizational attribution enhancement
  - MITRE ATT&CK framework mapping for TTPs
  - Industry tag assignment based on targeting patterns
  - Risk scoring and prioritization assignment

### 3. Curate Intelligence for Publication

#### **AC3.1** - Intelligence Collection and Curation (Functional)
- As a Security Analyst, I can curate threat intelligence from multiple sources:
  - Manual entry of indicators discovered during incident response
  - Selection and validation of relevant external feed data
  - Correlation of related indicators and attack campaigns
  - Addition of organizational context and attribution
  - Quality review and confidence level assignment

#### **AC3.2** - Content Enhancement and Analysis (Functional)
- I can enhance curated intelligence with:
  - Detailed descriptions and contextual information
  - Relationships between indicators, TTPs, and campaigns
  - Kill chain mapping and attack timeline construction
  - Impact assessment and business risk evaluation
  - Mitigation recommendations and detection rules

#### **AC3.3** - Collaborative Curation Workflow (Functional)
- Support for team-based intelligence curation:
  - Assignment of curation tasks to team members
  - Peer review and validation workflows
  - Version control and change tracking
  - Approval processes for high-sensitivity intelligence
  - Collaborative editing and annotation capabilities

#### **AC3.4** - Source Attribution and Provenance (Functional)
- Proper attribution and provenance tracking:
  - Original source identification and citation
  - Chain of custody documentation
  - Analyst contributions and modifications tracking
  - Legal and sharing restrictions compliance
  - Source reliability and trust level documentation

### 4. Configure Published Feeds and Access

#### **AC4.1** - Feed Publication Configuration (Functional)
- As an Administrator, I can configure organizational feed publishing:
  - Feed metadata definition (name, description, categories)
  - Target audience specification (public, partners, specific organizations)
  - Access control policies and trust level requirements
  - Data sharing restrictions and anonymization policies
  - Publication schedules and update frequencies

#### **AC4.2** - Access Control Management (Functional)
- Granular access control for published feeds:
  - Organization-level access permissions
  - Role-based access within organizations
  - Time-based access restrictions and expiration
  - Geographic access limitations
  - API rate limiting and quota management

#### **AC4.3** - Feed Customization and Filtering (Functional)
- Customizable feed content for different audiences:
  - Subscriber-specific data filtering
  - Trust-level based anonymization application
  - Industry-specific content curation
  - Threat type and severity filtering
  - Historical data access controls

#### **AC4.4** - Subscription Management (Functional)
- Management of feed subscriptions and subscribers:
  - Subscription request approval workflows
  - Subscriber onboarding and verification
  - Usage monitoring and compliance tracking
  - Subscription modification and termination
  - Billing and commercial feed management (if applicable)

### 5. Serve Published Organizational Feed

#### **AC5.1** - TAXII Server Implementation (Functional)
- The CRISP System provides TAXII 2.1 compliant server endpoints:
  - Discovery service for available collections
  - Collection management and metadata serving
  - Object retrieval with filtering and pagination
  - Manifest generation for collection contents
  - Status monitoring and health checks

#### **AC5.2** - REST API Feed Serving (Functional)
- RESTful API endpoints for feed consumption:
  - JSON-formatted threat intelligence data
  - Flexible query parameters and filtering
  - Pagination support for large datasets
  - Real-time updates via webhooks or server-sent events
  - OpenAPI specification and documentation

#### **AC5.3** - Feed Format Support (Functional)
- Multiple output formats for different consumer needs:
  - STIX 2.1 bundles and objects
  - Custom JSON schemas for specific use cases
  - CSV exports for spreadsheet analysis
  - IOC formats for security tool integration
  - MISP event format for MISP platform integration

#### **AC5.4** - Performance and Scalability (Non-Functional)
- High-performance feed serving capabilities:
  - Response times under 2 seconds for standard queries
  - Support for 100+ concurrent feed consumers
  - Efficient caching and content delivery
  - Optimized database queries and indexing
  - Resource monitoring and capacity planning

### 6. Consume Published Feed (External)

#### **AC6.1** - Feed Discovery and Subscription (Functional)
- As an External System, I can discover and subscribe to CRISP feeds:
  - TAXII discovery service integration
  - Feed catalog browsing with search and filtering
  - Subscription request submission with authentication
  - Automated subscription renewal and management
  - Subscription status monitoring and notifications

#### **AC6.2** - Automated Feed Consumption (Functional)
- Seamless integration for external systems:
  - TAXII client implementation for automated polling
  - Webhook subscriptions for real-time updates
  - Incremental updates and delta synchronization
  - Error handling and retry mechanisms
  - Content validation and integrity checking

#### **AC6.3** - Data Integration Support (Functional)
- Support for basic integration scenarios:
  - Standard REST API endpoints for custom applications
  - STIX/TAXII client integration examples
  - Simple data export capabilities (JSON, CSV)
  - Basic webhook support for real-time updates
  - Documentation and code samples for common integrations

#### **AC6.4** - Consumer Analytics and Feedback (Functional)
- Basic analytics and feedback mechanisms for feed consumers:
  - Usage statistics and consumption patterns
  - Data quality feedback and false positive reporting
  - Request tracking and performance monitoring
  - Simple consumer feedback collection
  - Basic improvement suggestions

### 7. Feed Quality and Validation

#### **AC7.1** - Content Validation Pipeline (Functional)
- Comprehensive validation before publication:
  - Schema validation for STIX compliance
  - Business logic validation for data consistency
  - Duplicate detection and conflict resolution
  - Source verification and attribution checking
  - Automated testing with synthetic data

#### **AC7.2** - Quality Metrics and Monitoring (Functional)
- Continuous quality monitoring and improvement:
  - False positive and false negative tracking
  - Consumer feedback integration and analysis
  - Source reliability scoring and reputation management
  - Data freshness and relevance metrics
  - Performance impact assessment on consumer systems

#### **AC7.3** - Automated Quality Control (Functional)
- Basic automated quality enhancement:
  - Simple confidence scoring algorithms
  - Duplicate detection and basic anomaly identification
  - Format validation and standardization
  - Basic pattern recognition for related indicators
  - Foundation for future AI-powered enhancements

### 8. Performance and Monitoring

#### **AC8.1** - Real-Time Monitoring (Non-Functional)
- Comprehensive system monitoring:
  - Feed ingestion rates and processing times
  - API response times and availability metrics
  - Error rates and failure analysis
  - Resource utilization and capacity planning
  - Security incident detection and alerting

#### **AC8.2** - Analytics and Reporting (Functional)
- Detailed analytics for operational insights:
  - Feed consumption statistics and trends
  - Source performance and reliability reports
  - Threat landscape analysis and intelligence summaries
  - User activity and engagement metrics
  - ROI analysis for threat intelligence investments

---

## Assumptions & Pre-conditions

- Organizations have established threat intelligence collection and analysis capabilities
- External threat intelligence sources provide data in standard formats (STIX/TAXII)
- Single-server infrastructure supports moderate-volume data transfer and processing
- Organizations have defined data classification and sharing policies
- Legal frameworks permit the sharing of threat intelligence data
- Technical staff have adequate training on threat intelligence concepts and tools

---