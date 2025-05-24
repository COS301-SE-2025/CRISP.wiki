<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CRISP System Functional Requirements</h1>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r1-authentication-and-user-management">Authentication and User Management</a></li>
<li><a href="https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r2-threat-intelligence-publication">Threat Intelligence Publication</a></li>
<li><a href="https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r3-threat-feed-consumption">Threat Feed Consumption</a></li>
<li><a href="https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r4-trust-relationship-management">Trust Relationship Management</a></li>
<li><a href="https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r5-system-administration-and-management">System Administration and Management</a></li>
<li><a href="https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#team-members">Team Members</a></li>
</ul>
<hr>
<h2>R1. Authentication and User Management</h2>
<h3>R1.1. CRISP shall provide secure authentication mechanisms for all users.</h3>
<ul>
<li><strong>R1.1.1.</strong> CRISP shall support username and password authentication.</li>
<li><strong>R1.1.2.</strong> CRISP shall enforce strong password policies.</li>
<li><strong>R1.1.3.</strong> CRISP shall provide password reset functionality.</li>
<li><strong>R1.1.4.</strong> CRISP shall support "remember me" functionality for trusted devices.</li>
<li><strong>R1.1.5.</strong> CRISP shall implement account lockout after multiple failed login attempts.</li>
<li><strong>R1.1.6.</strong> CRISP shall log all authentication activities.</li>
</ul>
<h3>R1.2. CRISP shall support user registration and management.</h3>
<ul>
<li><strong>R1.2.1.</strong> CRISP shall allow administrators to register new users.</li>
<li><strong>R1.2.2.</strong> CRISP shall allow administrators to delete existing users.</li>
<li><strong>R1.2.3.</strong> CRISP shall enforce user registration only by authorized publishers.</li>
<li><strong>R1.2.4.</strong> CRISP shall verify user credentials during authentication.</li>
</ul>
<h3>R1.3. CRISP shall support organization registration and management.</h3>
<ul>
<li><strong>R1.3.1.</strong> CRISP shall allow administrators to register new organizations.</li>
<li><strong>R1.3.2.</strong> CRISP shall allow administrators to delete organizations.</li>
<li><strong>R1.3.3.</strong> CRISP shall enforce organization registration only by system administrators.</li>
</ul>
<hr>
<h2>R2. Threat Intelligence Publication</h2>
<h3>R2.1. CRISP shall allow security analysts to publish organizational threat intelligence.</h3>
<ul>
<li><strong>R2.1.1.</strong> CRISP shall support manual entry of threat intelligence data.</li>
<li><strong>R2.1.2.</strong> CRISP shall support bulk import of threat intelligence data.</li>
<li><strong>R2.1.3.</strong> CRISP shall validate all submitted threat intelligence data.</li>
<li><strong>R2.1.4.</strong> CRISP shall tag threat intelligence with relevant metadata.</li>
</ul>
<h3>R2.2. CRISP shall anonymize all published threat intelligence.</h3>
<ul>
<li><strong>R2.2.1.</strong> CRISP shall apply IP address masking to sensitive network indicators.</li>
<li><strong>R2.2.2.</strong> CRISP shall apply email address masking to sensitive email indicators.</li>
<li><strong>R2.2.3.</strong> CRISP shall redact sensitive information from textual fields.</li>
<li><strong>R2.2.4.</strong> CRISP shall apply configurable anonymization strategies based on trust levels.</li>
<li><strong>R2.2.5.</strong> CRISP shall maintain the utility of threat intelligence after anonymization.</li>
</ul>
<h3>R2.3. CRISP shall publish threat intelligence according to configured sharing rules.</h3>
<ul>
<li><strong>R2.3.1.</strong> CRISP shall publish threat feeds in STIX format.</li>
<li><strong>R2.3.2.</strong> CRISP shall distribute threat intelligence via TAXII protocol.</li>
<li><strong>R2.3.3.</strong> CRISP shall support selective sharing based on trust relationships.</li>
<li><strong>R2.3.4.</strong> CRISP shall provide notification mechanisms for newly published intelligence.</li>
</ul>
<hr>
<h2>R3. Threat Feed Consumption</h2>
<h3>R3.1. CRISP shall consume external threat intelligence feeds.</h3>
<ul>
<li><strong>R3.1.1.</strong> CRISP shall support STIX/TAXII feed ingestion.</li>
<li><strong>R3.1.2.</strong> CRISP shall support custom feed formats with appropriate connectors.</li>
<li><strong>R3.1.3.</strong> CRISP shall validate all incoming threat data.</li>
<li><strong>R3.1.4.</strong> CRISP shall normalize all ingested data to a common format.</li>
</ul>
<h3>R3.2. CRISP shall process and store consumed threat intelligence.</h3>
<ul>
<li><strong>R3.2.1.</strong> CRISP shall categorize threat data by type (IoC, TTP, etc.).</li>
<li><strong>R3.2.2.</strong> CRISP shall tag threat data by industry sector targets.</li>
<li><strong>R3.2.3.</strong> CRISP shall correlate new intelligence with existing data.</li>
<li><strong>R3.2.4.</strong> CRISP shall maintain historical versions of threat intelligence.</li>
</ul>
<h3>R3.3. CRISP shall provide alert mechanisms for relevant threat intelligence.</h3>
<ul>
<li><strong>R3.3.1.</strong> CRISP shall generate alerts when consumed IoCs match organizational assets.</li>
<li><strong>R3.3.2.</strong> CRISP shall provide customizable alerting thresholds.</li>
<li><strong>R3.3.3.</strong> CRISP shall support multiple alert delivery mechanisms (email, SMS, API).</li>
<li><strong>R3.3.4.</strong> CRISP shall allow prioritization of alerts based on threat severity.</li>
</ul>
<hr>
<h2>R4. Trust Relationship Management</h2>
<h3>R4.1. CRISP shall support configurable trust relationships between organizations.</h3>
<ul>
<li><strong>R4.1.1.</strong> CRISP shall allow administrators to define trust levels.</li>
<li><strong>R4.1.2.</strong> CRISP shall enable organization-specific sharing preferences.</li>
<li><strong>R4.1.3.</strong> CRISP shall support bilateral trust relationships.</li>
<li><strong>R4.1.4.</strong> CRISP shall support community-based trust groups.</li>
</ul>
<h3>R4.2. CRISP shall enforce trust-based access controls.</h3>
<ul>
<li><strong>R4.2.1.</strong> CRISP shall filter shared intelligence based on trust relationships.</li>
<li><strong>R4.2.2.</strong> CRISP shall apply different anonymization levels based on trust relationships.</li>
<li><strong>R4.2.3.</strong> CRISP shall log all access to shared intelligence.</li>
<li><strong>R4.2.4.</strong> CRISP shall support revocation of trust relationships.</li>
</ul>
<hr>
<h2>R5. System Administration and Management</h2>
<h3>R5.1. CRISP shall provide system monitoring and statistics.</h3>
<ul>
<li><strong>R5.1.1.</strong> CRISP shall track system status and availability.</li>
<li><strong>R5.1.2.</strong> CRISP shall generate usage statistics and reports.</li>
<li><strong>R5.1.3.</strong> CRISP shall monitor API usage and enforce rate limits.</li>
<li><strong>R5.1.4.</strong> CRISP shall provide audit logs for all system activities.</li>
</ul>
<h3>R5.2. CRISP shall support distributed deployment architectures.</h3>
<ul>
<li><strong>R5.2.1.</strong> CRISP shall enable autonomous communication between instances.</li>
<li><strong>R5.2.2.</strong> CRISP shall synchronize threat intelligence across distributed nodes.</li>
<li><strong>R5.2.3.</strong> CRISP shall maintain consistency of trust relationships across nodes.</li>
<li><strong>R5.2.4.</strong> CRISP shall support containerized deployment for ease of installation.</li>
</ul>
<hr>
<h2>Team Members</h2>

Name | Student Number
-- | --
Dreas Vermaak | u22497618
Jadyn Stoltz | u22609653
Diaan Botes | u22598538
Armand van der Colf | u22574982
Liam van Kasterop | u22539761


<hr>
<p><em>This documentation is part of the CRISP (Cyber Risk Information Sharing Platform) project.</em></p></body></html><!--EndFragment-->
</body>
</html># CRISP System Functional Requirements

## Table of Contents
- [[Authentication and User Management](https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r1-authentication-and-user-management)](#r1-authentication-and-user-management)
- [[Threat Intelligence Publication](https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r2-threat-intelligence-publication)](#r2-threat-intelligence-publication)
- [[Threat Feed Consumption](https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r3-threat-feed-consumption)](#r3-threat-feed-consumption)
- [[Trust Relationship Management](https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r4-trust-relationship-management)](#r4-trust-relationship-management)
- [[System Administration and Management](https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#r5-system-administration-and-management)](#r5-system-administration-and-management)
- [[Team Members](https://claude.ai/chat/cbb4aa28-506c-4144-b144-1b78082aa341#team-members)](#team-members)

---

## R1. Authentication and User Management

### R1.1. CRISP shall provide secure authentication mechanisms for all users. 
- **R1.1.1.** CRISP shall support username and password authentication.
- **R1.1.2.** CRISP shall enforce strong password policies. 
- **R1.1.3.** CRISP shall provide password reset functionality.
- **R1.1.4.** CRISP shall support "remember me" functionality for trusted devices. 
- **R1.1.5.** CRISP shall implement account lockout after multiple failed login attempts. 
- **R1.1.6.** CRISP shall log all authentication activities.

### R1.2. CRISP shall support user registration and management. 
- **R1.2.1.** CRISP shall allow administrators to register new users. 
- **R1.2.2.** CRISP shall allow administrators to delete existing users. 
- **R1.2.3.** CRISP shall enforce user registration only by authorized publishers. 
- **R1.2.4.** CRISP shall verify user credentials during authentication.

### R1.3. CRISP shall support organization registration and management. 
- **R1.3.1.** CRISP shall allow administrators to register new organizations. 
- **R1.3.2.** CRISP shall allow administrators to delete organizations. 
- **R1.3.3.** CRISP shall enforce organization registration only by system administrators.

---

## R2. Threat Intelligence Publication

### R2.1. CRISP shall allow security analysts to publish organizational threat intelligence. 
- **R2.1.1.** CRISP shall support manual entry of threat intelligence data. 
- **R2.1.2.** CRISP shall support bulk import of threat intelligence data. 
- **R2.1.3.** CRISP shall validate all submitted threat intelligence data. 
- **R2.1.4.** CRISP shall tag threat intelligence with relevant metadata.

### R2.2. CRISP shall anonymize all published threat intelligence. 
- **R2.2.1.** CRISP shall apply IP address masking to sensitive network indicators. 
- **R2.2.2.** CRISP shall apply email address masking to sensitive email indicators. 
- **R2.2.3.** CRISP shall redact sensitive information from textual fields. 
- **R2.2.4.** CRISP shall apply configurable anonymization strategies based on trust levels. 
- **R2.2.5.** CRISP shall maintain the utility of threat intelligence after anonymization.

### R2.3. CRISP shall publish threat intelligence according to configured sharing rules. 
- **R2.3.1.** CRISP shall publish threat feeds in STIX format. 
- **R2.3.2.** CRISP shall distribute threat intelligence via TAXII protocol. 
- **R2.3.3.** CRISP shall support selective sharing based on trust relationships. 
- **R2.3.4.** CRISP shall provide notification mechanisms for newly published intelligence.

---

## R3. Threat Feed Consumption

### R3.1. CRISP shall consume external threat intelligence feeds. 
- **R3.1.1.** CRISP shall support STIX/TAXII feed ingestion. 
- **R3.1.2.** CRISP shall support custom feed formats with appropriate connectors. 
- **R3.1.3.** CRISP shall validate all incoming threat data.
- **R3.1.4.** CRISP shall normalize all ingested data to a common format.

### R3.2. CRISP shall process and store consumed threat intelligence. 
- **R3.2.1.** CRISP shall categorize threat data by type (IoC, TTP, etc.). 
- **R3.2.2.** CRISP shall tag threat data by industry sector targets. 
- **R3.2.3.** CRISP shall correlate new intelligence with existing data. 
- **R3.2.4.** CRISP shall maintain historical versions of threat intelligence.

### R3.3. CRISP shall provide alert mechanisms for relevant threat intelligence. 
- **R3.3.1.** CRISP shall generate alerts when consumed IoCs match organizational assets. 
- **R3.3.2.** CRISP shall provide customizable alerting thresholds. 
- **R3.3.3.** CRISP shall support multiple alert delivery mechanisms (email, SMS, API). 
- **R3.3.4.** CRISP shall allow prioritization of alerts based on threat severity.

---

## R4. Trust Relationship Management

### R4.1. CRISP shall support configurable trust relationships between organizations. 
- **R4.1.1.** CRISP shall allow administrators to define trust levels. 
- **R4.1.2.** CRISP shall enable organization-specific sharing preferences. 
- **R4.1.3.** CRISP shall support bilateral trust relationships. 
- **R4.1.4.** CRISP shall support community-based trust groups.

### R4.2. CRISP shall enforce trust-based access controls. 
- **R4.2.1.** CRISP shall filter shared intelligence based on trust relationships. 
- **R4.2.2.** CRISP shall apply different anonymization levels based on trust relationships. 
- **R4.2.3.** CRISP shall log all access to shared intelligence.
- **R4.2.4.** CRISP shall support revocation of trust relationships.

---

## R5. System Administration and Management

### R5.1. CRISP shall provide system monitoring and statistics. 
- **R5.1.1.** CRISP shall track system status and availability. 
- **R5.1.2.** CRISP shall generate usage statistics and reports. 
- **R5.1.3.** CRISP shall monitor API usage and enforce rate limits. 
- **R5.1.4.** CRISP shall provide audit logs for all system activities.

### R5.2. CRISP shall support distributed deployment architectures. 
- **R5.2.1.** CRISP shall enable autonomous communication between instances. 
- **R5.2.2.** CRISP shall synchronize threat intelligence across distributed nodes. 
- **R5.2.3.** CRISP shall maintain consistency of trust relationships across nodes. 
- **R5.2.4.** CRISP shall support containerized deployment for ease of installation.

---

## Team Members

| Name | Student Number |
|------|---------------|
| Dreas Vermaak | u22497618 |
| Jadyn Stoltz | u22609653 |
| Diaan Botes | u22598538 |
| Armand van der Colf | u22574982 |
| Liam van Kasterop | u22539761 |

---

*This documentation is part of the CRISP (Cyber Risk Information Sharing Platform) project.*