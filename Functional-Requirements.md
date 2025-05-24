R1. Authentication and User Management
R1.1. CRISP shall provide secure authentication mechanisms for all users. 
R1.1.1. CRISP shall support username and password authentication.
R1.1.2. CRISP shall enforce strong password policies. 
R1.1.3. CRISP shall provide password reset functionality.
R1.1.4. CRISP shall support "remember me" functionality for trusted devices. 
R1.1.5. CRISP shall implement account lockout after multiple failed login attempts. 
R1.1.6. CRISP shall log all authentication activities.

R1.2. CRISP shall support user registration and management. 
R1.2.1. CRISP shall allow administrators to register new users. 
R1.2.2. CRISP shall allow administrators to delete existing users. 
R1.2.3. CRISP shall enforce user registration only by authorized publishers. 
R1.2.4. CRISP shall verify user credentials during authentication.

R1.3. CRISP shall support organization registration and management. 
R1.3.1. CRISP shall allow administrators to register new organizations. 
R1.3.2. CRISP shall allow administrators to delete organizations. 
R1.3.3. CRISP shall enforce organization registration only by system administrators.

R2. Threat Intelligence Publication
R2.1. CRISP shall allow security analysts to publish organizational threat intelligence. 
R2.1.1. CRISP shall support manual entry of threat intelligence data. 
R2.1.2. CRISP shall support bulk import of threat intelligence data. 
R2.1.3. CRISP shall validate all submitted threat intelligence data. 
R2.1.4. CRISP shall tag threat intelligence with relevant metadata.

R2.2. CRISP shall anonymize all published threat intelligence. 
R2.2.1. CRISP shall apply IP address masking to sensitive network indicators. 
R2.2.2. CRISP shall apply email address masking to sensitive email indicators. 
R2.2.3. CRISP shall redact sensitive information from textual fields. 
R2.2.4. CRISP shall apply configurable anonymization strategies based on trust levels. 
R2.2.5. CRISP shall maintain the utility of threat intelligence after anonymization.

R2.3. CRISP shall publish threat intelligence according to configured sharing rules. 
R2.3.1. CRISP shall publish threat feeds in STIX format. 
R2.3.2. CRISP shall distribute threat intelligence via TAXII protocol. 
R2.3.3. CRISP shall support selective sharing based on trust relationships. 
R2.3.4. CRISP shall provide notification mechanisms for newly published intelligence.

R3. Threat Feed Consumption
R3.1. CRISP shall consume external threat intelligence feeds. 
R3.1.1. CRISP shall support STIX/TAXII feed ingestion. 
R3.1.2. CRISP shall support custom feed formats with appropriate connectors. 
R3.1.3. CRISP shall validate all incoming threat data.
R3.1.4. CRISP shall normalize all ingested data to a common format.

R3.2. CRISP shall process and store consumed threat intelligence. 
R3.2.1. CRISP shall categorize threat data by type (IoC, TTP, etc.). 
R3.2.2. CRISP shall tag threat data by industry sector targets. 
R3.2.3. CRISP shall correlate new intelligence with existing data. 
R3.2.4. CRISP shall maintain historical versions of threat intelligence.

R3.3. CRISP shall provide alert mechanisms for relevant threat intelligence. 
R3.3.1. CRISP shall generate alerts when consumed IoCs match organizational assets. 
R3.3.2. CRISP shall provide customizable alerting thresholds. 
R3.3.3. CRISP shall support multiple alert delivery mechanisms (email, SMS, API). 
R3.3.4. CRISP shall allow prioritization of alerts based on threat severity.

R4. Trust Relationship Management
R4.1. CRISP shall support configurable trust relationships between organizations. 
R4.1.1. CRISP shall allow administrators to define trust levels. 
R4.1.2. CRISP shall enable organization-specific sharing preferences. 
R4.1.3. CRISP shall support bilateral trust relationships. 
R4.1.4. CRISP shall support community-based trust groups.

R4.2. CRISP shall enforce trust-based access controls. 
R4.2.1. CRISP shall filter shared intelligence based on trust relationships. 
R4.2.2. CRISP shall apply different anonymization levels based on trust relationships. 
R4.2.3. CRISP shall log all access to shared intelligence.
R4.2.4. CRISP shall support revocation of trust relationships.

R5. System Administration and Management
R5.1. CRISP shall provide system monitoring and statistics. 
R5.1.1. CRISP shall track system status and availability. 
R5.1.2. CRISP shall generate usage statistics and reports. 
R5.1.3. CRISP shall monitor API usage and enforce rate limits. 
R5.1.4. CRISP shall provide audit logs for all system activities.

R5.2. CRISP shall support distributed deployment architectures. 
R5.2.1. CRISP shall enable autonomous communication between instances. 
R5.2.2. CRISP shall synchronize threat intelligence across distributed nodes. 
R5.2.3. CRISP shall maintain consistency of trust relationships across nodes. 
R5.2.4. CRISP shall support containerized deployment for ease of installation.


Team Members:
Dreas Vermaak - u22497618
Jadyn Stoltz - u22609653
Diaan Botes - u22598538
Armand van der Colf - u22574982
Liam van Kasterop - u22539761
