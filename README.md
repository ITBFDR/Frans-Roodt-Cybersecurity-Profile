# Frans-Roodt-Cybersecurity-Profile
cybersecurity projects, learning labs, and certifications
Portfolio

Your Trusted Partner in Cybersecurity
About Me Cybersecurity professional specializing in offensive security, penetration testing, and security awareness training for South African businesses.

Currently pursuing OSCP certification while actively serving small and medium enterprises with practical, budget-conscious security solutions. With hands-on experience implementing enterprise security awareness programs and extensive training in ethical hacking, I bridge the gap between technical security and business needs.

I help organizations understand their risks, comply with POPIA requirements, and build security cultures that protect their most valuable assets. 

Focus Areas:

    Offensive Security & Penetration Testing 

    Security Awareness Training & Phishing Prevention

    POPIA Compliance Consulting 

    Vulnerability Assessment & Risk Analysis 

    Staff Security Education ## Current Status 

    OSCP Certification: In Progress

Active Lab Work: Hack The Box, TryHackMe, Offensive Security Proving Grounds while Serving:South African SMEs across Gauteng and nationwide

Location:

Vereeniging, Gauteng, South Africa 

Approach I believe cybersecurity shouldn't be complicated or prohibitively expensive. Small businesses face the same threats as large enterprises but rarely have enterprise budgets. My approach focuses on practical, implementable solutions that provide real protection without breaking the bank. Every engagement starts with education—helping clients understand not just what needs to be done, but WHY it matters and HOW it protects their business.
Certifications & Training
Current Certifications

Offensive Security Certified Ethical Hacker (CEH)

EC-Council

Comprehensive certification covering:

    Network security and penetration testing 

    Web application security assessment 

    System hacking and exploitation 

    Social engineering techniques 

    Vulnerability analysis and management 

OSCP (Offensive Security Certified Professional) Offensive Security. In Progress Currently preparing for the industry-leading hands-on penetration testing certification. Active preparation includes: Completing machines on Hack The Box and Offensive Security Proving Grounds
Digital Forensics & Incident Response Computer Hacking Forensic Investigator (CHFI)

EC-Council Specialized training in:

• Digital evidence collection and preservation

• Forensic analysis techniques

• Incident response procedures

• Chain of custody management

• Expert witness testimony preparation

Management & Governance

EC-Council Information Security Manager (EISM) EC-Council Focus on:

• Information security governance

• Risk management frameworks

• Security program development

• Compliance and regulatory requirements

Chief Information Security Officer  Associate CISO (ACISO) EC-Council Executive-level security management covering:

• Strategic security planning

• Board-level communication

• Security budget management

• Enterprise risk assessment

• Security program leadership

Continuous Learning Active Training Platforms

• Hack The Box: Regularly completing machines across difficulty levels

• TryHackMe: Focused learning paths in penetration testing and red teaming

• Offensive Security Proving Grounds: OSCP preparation labs      

Personal Lab Environment: Custom vulnerable machines for skill development

Areas of Current Study

• Advanced Active Directory attacks

• Web application penetration testing (OWASP Top 10)

• Privilege escalation techniques (Windows & Linux)

• Exploit development and modification

    Red team operations


Hands-On Technical Projects

Active penetration testing lab work demonstrating practical offensive security skills. All work conducted in authorized lab environments (Hack The Box, TryHackMe, Offensive Security Proving Grounds, personal labs).
Active Lab Platforms

Hack The Box
Completing machines across Easy, Medium, and Hard difficulty levels. Focus on realistic enterprise scenarios and modern exploitation techniques.

TryHackMe
Following structured learning paths in:

    Penetration Testing
    Offensive Security
    Red Teaming
    Web Application Security

Offensive Security Proving Grounds
OSCP preparation environment with focus on:

    Enumeration methodology
    Exploitation techniques
    Privilege escalation
    Documentation and reporting

Personal Lab Environment
Custom vulnerable machines for:

    Exploit development practice
    Tool development
    Technique refinement
    Methodology testing

Lab Work Categories

Below are examples of completed projects organized by skill area. Each entry follows responsible disclosure practices—providing learning insights without compromising active machines or enabling cheating.
Project 1: Linux Privilege Escalation Series

Objective: Master Linux privilege escalation techniques across multiple attack vectors

Skills Practiced:

    Linux system enumeration (users, groups, processes, services)
    SUID/SGID binary exploitation
    Cron job misconfiguration abuse
    Kernel vulnerability identification and exploitation
    Path hijacking and environment variable manipulation
    Sudo misconfiguration exploitation

Tools Used:

    LinPEAS (automated enumeration)
    LinEnum (system enumeration)
    GTFOBins (SUID exploitation reference)
    pspy (process monitoring without root)
    Custom bash scripts for enumeration
    Exploit-DB for kernel exploits

Methodology:

    Initial Enumeration: Comprehensive system reconnaissance using automated tools and manual techniques
    Identification: Systematic review of potential privilege escalation vectors
    Prioritization: Assessment of exploitability and likelihood of success
    Exploitation: Careful execution of identified techniques
    Documentation: Detailed notes on successful and unsuccessful attempts

Key Challenges:

    Initial automated tools missed a critical misconfiguration that required manual inspection
    Some exploits required modification to work in specific environment configurations
    Needed to understand service interaction to identify non-obvious escalation paths
    Time management between automated scanning and manual verification

Takeaways:

    Automated tools are starting points, not complete solutions
    Understanding Linux fundamentals (permissions, processes, services) is critical
    Multiple privilege escalation paths often exist—thoroughness matters
    Documentation during enumeration prevents having to repeat work
    Real-world Linux environments are messier than textbook examples

Real-World Application: These skills directly apply to penetration testing engagements where initial access is gained as a low-privileged user. Understanding privilege escalation is essential for demonstrating full impact of security vulnerabilities to clients.
Project 2: Active Directory Attack Techniques

Objective: Understand and execute common Active Directory exploitation techniques

Skills Practiced:

    Kerberos authentication attacks (Kerberoasting, AS-REP Roasting)
    NTLM relay attacks and exploitation
    BloodHound enumeration and attack path analysis
    Pass-the-Hash and Pass-the-Ticket techniques
    Domain privilege escalation
    Lateral movement in AD environments

Tools Used:

    Impacket (Python tools for network protocol attacks)
    Rubeus (Kerberos abuse toolkit)
    BloodHound (AD relationship mapping)
    SharpHound (BloodHound data collector)
    Mimikatz (credential extraction)
    PowerView (AD enumeration)
    CrackMapExec (AD network assessment)

Methodology:

    Domain Enumeration: Identify users, groups, computers, and trust relationships
    Attack Path Analysis: Use BloodHound to identify paths to Domain Admin
    Credential Gathering: Extract hashes and tickets from compromised systems
    Lateral Movement: Move through network using gathered credentials
    Privilege Escalation: Exploit identified paths to reach domain administrator access

Key Challenges:

    Understanding Kerberos authentication flow was initially complex
    BloodHound data interpretation required practice to identify viable attack paths
    Timing and detection avoidance considerations for lateral movement
    Differentiating between theoretical vulnerabilities and practically exploitable ones

Takeaways:

    Active Directory environments offer multiple attack vectors
    Proper enumeration reveals privilege escalation paths not immediately obvious
    Understanding Windows authentication is crucial for AD attacks
    Trust relationships significantly expand attack surface
    Documentation and methodology prevent getting lost in complex networks

Real-World Application: Most South African enterprises use Active Directory. Understanding AD attack techniques is essential for assessing organizational security posture and identifying misconfigurations before attackers do.
Project 3: Web Application Penetration Testing

Objective: Identify and exploit common web application vulnerabilities

Skills Practiced:

    OWASP Top 10 vulnerability identification and exploitation
    SQL injection (union-based, boolean-based, time-based, error-based)
    Cross-Site Scripting (reflected, stored, DOM-based)
    Authentication and session management attacks
    File upload vulnerabilities and exploitation
    Server-Side Request Forgery (SSRF)
    XML External Entity (XXE) attacks
    Insecure deserialization

Tools Used:

    Burp Suite Professional (web application testing proxy)
    SQLMap (automated SQL injection)
    Gobuster/Dirbuster (directory enumeration)
    Nikto (web server scanner)
    OWASP ZAP (web application scanner)
    Custom Python scripts for automation
    Browser developer tools

Methodology:

    Reconnaissance: Identify technologies, frameworks, and potential attack surfaces
    Vulnerability Scanning: Automated scans to identify low-hanging fruit
    Manual Testing: Deep dive into application logic and functionality
    Exploitation: Proof-of-concept exploits for identified vulnerabilities
    Impact Assessment: Demonstrate business impact of vulnerabilities

Key Challenges:

    Modern frameworks implement many protections by default—finding vulnerabilities requires creativity
    False positives from automated scanners required manual verification
    Understanding application business logic necessary to find logic flaws
    Chaining vulnerabilities often required to demonstrate serious impact

Takeaways:

    Manual testing reveals vulnerabilities automated tools miss
    Understanding the application's purpose helps identify security-critical functionality
    Reading source code (when available) dramatically improves testing effectiveness
    Defense-in-depth is critical—single vulnerabilities rarely lead to complete compromise
    Client-side validation is not security—server-side validation is essential

Real-World Application: Most modern businesses rely on web applications. Understanding web vulnerabilities enables assessment of customer-facing applications, internal portals, and API security—critical for POPIA compliance and data protection.
Project 4: Network Reconnaissance & Exploitation

Objective: Conduct comprehensive network penetration testing from reconnaissance to exploitation

Skills Practiced:

    Port scanning and service enumeration
    Vulnerability scanning and assessment
    Exploit selection and customization
    Post-exploitation and persistence
    Pivoting and lateral movement
    Network traffic analysis

Tools Used:

    Nmap (network reconnaissance)
    Masscan (fast port scanning)
    Nessus (vulnerability scanning)
    Metasploit Framework (exploitation platform)
    Empire/Covenant (post-exploitation)
    Wireshark (traffic analysis)
    Custom scripts for automation

Methodology:

    Reconnaissance: Passive and active information gathering
    Scanning: Comprehensive port and service enumeration
    Vulnerability Assessment: Identify potential exploits based on service versions
    Exploitation: Gain initial foothold on target systems
    Post-Exploitation: Establish persistence and gather credentials
    Lateral Movement: Expand access across network

Key Challenges:

    Balancing thoroughness with time constraints during reconnaissance
    Exploits often require modification for specific service versions
    Understanding service configurations to identify exploitable weaknesses
    Managing multiple compromised systems simultaneously
    Avoiding detection while maintaining access

Takeaways:

    Thorough reconnaissance dramatically increases success rates
    Service version information is critical for exploit selection
    Default configurations are often vulnerable—hardening is essential
    Network segmentation significantly increases attacker difficulty
    Logging and monitoring are critical for detecting intrusions

Real-World Application: Network penetration testing helps organizations understand their external and internal attack surface. These skills enable assessment of perimeter security, internal segmentation, and detection capabilities.
Project 5: Security Tool Development

Objective: Develop custom security tools and automation scripts

Skills Practiced:

    Python scripting for security automation
    Bash scripting for system enumeration
    PowerShell for Windows exploitation
    API interaction and automation
    Tool customization and modification

Projects Completed:

    Custom port scanner with service detection
    Automated enumeration script for Linux privilege escalation
    Password spraying tool with lockout protection
    Log parser for security event analysis
    Phishing email template generator for training

Tools & Languages:

    Python (primary development language)
    Bash (Linux automation)
    PowerShell (Windows automation)
    Git (version control)
    Various Python libraries (requests, socket, argparse, etc.)

Key Learnings:

    Understanding tool operation improves usage effectiveness
    Custom tools fill gaps not addressed by commercial solutions
    Automation saves time in repetitive tasks
    Code review skills developed through reading exploit code
    Documentation is essential for maintainability

Real-World Application: Custom tooling enables efficient security assessments, automates repetitive tasks, and provides tailored solutions for client-specific requirements. Understanding how tools work internally improves troubleshooting and customization.
Security Awareness & Training

One of the most critical aspects of organizational security is educating staff to recognize and respond to threats. My experience implementing the Hoxhunt security awareness program provides practical insight into building effective training programs for South African businesses.
Training Programs Delivered
Phishing Awareness & Prevention

Duration: 60-90 minutes | Capacity: Up to 20 participants

Interactive training covering:

    Real-world phishing examples targeting South African businesses
    Indicators of suspicious emails and messages
    Hands-on exercises identifying phishing attempts
    Proper reporting procedures
    What to do if you've already clicked

Delivery Method: In-person or virtual, with practical exercises
Audience: All staff levels, from entry-level to executive
Outcome: Measurable improvement in threat recognition and reporting behavior
Password Security & Multi-Factor Authentication

Duration: 45-60 minutes | Capacity: Up to 20 participants

Practical training on:

    Why "Password123" is a business risk
    Password manager selection and usage
    Creating memorable strong passwords
    Multi-factor authentication setup and best practices
    Credential hygiene for personal and professional accounts

Delivery Method: Demonstration-based with hands-on setup assistance
Audience: All staff
Outcome: Improved password practices and MFA adoption
POPIA Compliance for Staff

Duration: 60 minutes | Capacity: Up to 30 participants

Staff-level training on:

    What POPIA requires (in plain language)
    How it affects daily work
    Proper handling of client/customer data
    Consent requirements
    What to do in case of a data breach
    Individual responsibilities under POPIA

Delivery Method: Interactive presentation with Q&A
Audience: All staff who handle client/customer data
Outcome: Improved compliance awareness and proper data handling practices
Social Engineering Defense

Duration: 60-90 minutes | Capacity: Up to 20 participants

Training covering:

    Phone-based social engineering (vishing)
    Physical security and tailgating
    Pretexting and impersonation
    Business Email Compromise (BEC) attacks
    CEO fraud and urgent request scams

Delivery Method: Scenario-based with role-playing exercises
Audience: Finance staff, executives, reception, all staff
Outcome: Enhanced awareness of manipulation techniques
Secure Remote Work Practices

Duration: 45-60 minutes | Capacity: Up to 30 participants

Essential security for remote workers:

    Home network security
    Public WiFi risks and mitigation
    VPN usage and best practices
    Securing personal devices used for work
    Physical security of devices and documents

Delivery Method: Virtual presentation with demonstrations
Audience: Remote and hybrid workers
Outcome: Reduced risk from remote work arrangements
Training Approach
Adult Learning Principles

    Practical, not theoretical: Focus on what they can use immediately
    Relevant examples: South African businesses, local threat landscape
    Interactive: Hands-on exercises, not just lectures
    Non-judgmental: Mistakes are learning opportunities
    Measurable: Pre/post assessments to show improvement

Customization

Every training session is tailored to:

    Your industry and specific threats
    Your staff's technical proficiency
    Your organizational culture
    Your existing security policies
    Your time and budget constraints

Follow-Up Support

    Training materials provided for future reference
    Email support for 30 days post-training
    Optional follow-up simulations to reinforce learning
    Refresher sessions available

Why Security Awareness Training Matters

The Statistics:

    95% of security breaches involve human error
    Phishing is the #1 initial attack vector
    Trained users are 70% less likely to fall for phishing
    Security culture significantly reduces risk

For South African Businesses:

    POPIA requires security awareness training
    Staff are your first line of defense
    Training is more cost-effective than dealing with breaches
    Creates security-conscious culture that protects business

My Approach: Drawing from enterprise-level security awareness program implementation, I provide SME-appropriate training that delivers results without enterprise budgets. Every business deserves security education, not just those who can afford expensive programs.
Services Offered

Professional cybersecurity services for South African small and medium businesses. All services are designed to be practical, affordable, and immediately actionable.
Security Health Check
R2,500 | 2-Hour Assessment

What You Get:

    Comprehensive review of your current security posture
    Identification of critical vulnerabilities
    Written report with prioritized findings
    90-day action plan
    30-minute follow-up consultation
    Email support for 30 days

Ideal For:

    Businesses that need to understand their current risk level
    Organizations preparing for POPIA compliance
    Companies that have never had a security assessment
    Businesses experiencing rapid growth

Deliverables:

    10-15 page written report
    Executive summary for leadership
    Technical findings with evidence
    Prioritized remediation roadmap
    Cost estimates for fixes

Timeline: Completed within 5 business days
Staff Security Awareness Training
R3,500 per session | 90 Minutes

What You Get:

    Interactive training session (up to 20 participants)
    Customized content for your industry
    Hands-on exercises and scenarios
    Training materials for future reference
    Certificate of completion for participants
    Post-training support for 30 days

Topics Available:

    Phishing Awareness & Prevention
    Password Security & MFA
    POPIA Compliance for Staff
    Social Engineering Defense
    Secure Remote Work Practices
    Custom topics based on your needs

Delivery:

    In-person (Gauteng) or virtual (anywhere in SA)
    Scheduled at your convenience
    Multiple sessions available for larger teams

Ideal For:

    Businesses meeting POPIA training requirements
    Organizations that have experienced phishing attempts
    Companies onboarding new staff
    Businesses with remote workers

Timeline: Scheduled within 7 days of booking
POPIA Compliance Package
R8,500 | Comprehensive Compliance Assessment

What You Get:

    Complete POPIA gap analysis
    Privacy policy template (customized for your business)
    Consent form templates
    Data processing documentation templates
    Implementation roadmap with timelines
    Staff communication templates
    Compliance verification checklist
    Two follow-up consultations
    60 days of email support

Process:

    Current State Assessment: Review existing policies and practices
    Gap Analysis: Identify what's missing or non-compliant
    Documentation: Provide templates customized to your business
    Roadmap: Step-by-step implementation plan
    Support: Ongoing guidance during implementation

Ideal For:

    Businesses handling client/customer data
    Organizations preparing for potential audits
    Companies that have received POPIA-related inquiries
    Businesses unsure where to start with compliance

Deliverables:

    Comprehensive gap analysis report
    All required documentation templates
    Implementation timeline
    Training recommendations
    Ongoing support

Timeline: Initial assessment within 7 days, full package within 14 days
Managed Security Services - Basic
R4,500/month | Ongoing Protection

What You Get:

    Monthly vulnerability scans
    Quarterly staff training refreshers
    Email and phone support (business hours)
    Security policy review and updates
    Incident response assistance
    Monthly security tips for your team
    Annual comprehensive security assessment

Ideal For:

    Businesses that want ongoing security oversight
    Organizations without internal IT security expertise
    Companies that have experienced incidents
    Businesses with compliance requirements

Support:

    Email response within 4 hours
    Phone support during business hours
    Emergency incident response available

Timeline: Service begins within 3 business days of signup
Custom Engagements

Penetration Testing:

    External network penetration testing
    Internal network assessment
    Web application security testing
    Wireless network assessment
    Social engineering testing

Pricing: Custom based on scope
Timeline: Custom based on scope

Security Consulting:

    Security strategy development
    Policy creation and review
    Incident response planning
    Vendor security assessment
    Technology selection guidance

Pricing: R1,500/hour or project-based
Timeline: Custom based on scope
Why Work With ThreatShield SA?
Local Understanding

    Based in Gauteng, serving all of South Africa
    Understanding of South African threat landscape
    Familiarity with local compliance requirements (POPIA)
    Support in your timezone, in your language

Practical Focus

    Solutions you can actually implement
    Budget-conscious recommendations
    Prioritization based on real risk
    No unnecessary complexity

Education-First

    You'll understand not just WHAT to do, but WHY
    Plain language, not technical jargon
    Empowering you to make informed decisions
    Building long-term security awareness

Proven Experience

    Enterprise security program implementation
    Multiple security certifications (CEH, CHFI, EISM, ACISO)
    Active OSCP preparation (hands-on offensive skills)
    Continuous learning and skill development

Transparent Pricing

    No hidden fees
    Clear deliverables
    Fixed pricing for standard services
    Custom quotes provided upfront

Getting Started
Free 1 hour Consultation

Every engagement begins with a free consultation where we:

    Understand your business and security concerns
    Assess your current state
    Recommend appropriate next steps
    Answer your questions
    Provide immediate actionable advice

No cost. No obligation. No sales pitch.

Book yours today:

    Email: info@threatshieldsa.online
    WhatsApp: 0825596746
    Website: www.threatshieldsa.online/free-consultation

Technical Skills

Comprehensive offensive security capabilities combined with security awareness expertise and business understanding.
Penetration Testing & Offensive Security
Network Penetration Testing

    Port scanning and service enumeration
    Vulnerability identification and exploitation
    Network protocol analysis
    Pivoting and lateral movement
    Persistence techniques
    Cleanup and evidence removal

Web Application Security

    OWASP Top 10 vulnerability assessment
    SQL injection (all types)
    Cross-Site Scripting (XSS)
    Authentication and session attacks
    API security testing
    Source code review

Active Directory Attacks

    Kerberos exploitation (Kerberoasting, AS-REP Roasting)
    NTLM relay attacks
    BloodHound enumeration and attack path analysis
    Pass-the-Hash / Pass-the-Ticket
    Domain privilege escalation
    Trust relationship exploitation

Privilege Escalation

    Linux privilege escalation (SUID, sudo, kernel exploits)
    Windows privilege escalation (service misconfigurations, token manipulation)
    Container escape techniques
    Database privilege escalation

Social Engineering

    Phishing campaign design and execution
    Vishing (voice phishing) techniques
    Physical security testing
    Pretexting and impersonation
    USB drop attacks

Tools & Platforms
Offensive Tools

Primary:

    Metasploit Framework (exploitation)
    Burp Suite Professional (web app testing)
    BloodHound (AD enumeration)
    Impacket (network protocol attacks)
    Mimikatz (credential extraction)

Reconnaissance:

    Nmap (network scanning)
    Masscan (fast port scanning)
    Gobuster/Dirbuster (directory enumeration)
    Amass (subdomain discovery)
    Recon-ng (OSINT framework)

Exploitation:

    Custom exploit development and modification
    Metasploit modules
    PowerShell Empire
    Covenant C2 framework
    Manual exploitation techniques

Web Application:

    Burp Suite Professional
    SQLMap (SQL injection)
    Nikto (web server scanning)
    OWASP ZAP
    Browser developer tools

Post-Exploitation:

    PowerShell for Windows
    Bash scripting for Linux
    Python for custom tools
    Credential harvesting tools
    Persistence mechanisms

Security Awareness & Training
Platform Experience

    Hoxhunt phishing simulation platform
    Learning Management Systems (LMS)
    Presentation and training delivery
    Simulation campaign design
    Metrics and reporting

Training Delivery

    Adult learning principles
    Interactive presentation techniques
    Scenario-based training
    Hands-on exercises
    Assessment and measurement

Compliance & Governance
POPIA (Protection of Personal Information Act)

    Gap analysis and assessment
    Policy and procedure development
    Documentation templates
    Implementation planning
    Compliance verification

Risk Management

    Risk assessment methodologies
    Control identification and implementation
    Risk treatment planning
    Security metrics and KPIs

Security Program Management

    Security awareness program implementation
    Policy development and maintenance
    Incident response planning
    Vendor risk management
    Security budget planning

Operating Systems & Environments
Linux

    Kali Linux (primary offensive platform)
    Ubuntu/Debian (server environments)
    CentOS/RHEL (enterprise Linux)
    Command-line proficiency
    System administration

Windows

    Windows 10/11 (workstation)
    Windows Server (2012-2022)
    Active Directory environments
    PowerShell scripting
