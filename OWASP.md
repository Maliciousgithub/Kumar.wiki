
Open Web Application Security Project

A01:2021: Broken Access Control

A02:2021: Cryptographic Failures

A03:2021: Injection

A04:2021: Insecure Design

A05:2021: Security Misconfiguration 

A06:2021: Vulnerable and Outdated Components 

A07:2021: Identification and Authentication Failure 

A08:2021: Software and Data Integrity Failure

A09:2021: Security Logging and Monitoring Failures

A10:2021: Server-Side Request Forgery (SSRF)


what is owasp?
Launched in 2003 to improve the security of software noteably web application 

owasp top 10 is standard awareness document that represents a broad consensus about the most critical security risks to web application

everyone involved with owasp are volunteers and not affiliated with any technology company, they provide unbaised, practical and cost effective information about application security.


HOW DOES OWASP COMPILE THEIR TOP 10??

owasp uses a community of open source software projects 100s of local chapters online, over 10000 members and training conferences, data and documentation are fed into a GitHub repository managed by owasp 
once data is collected it is normalised and analysed, Surveys are collected and reviewed, A draft of TOP10 list is then made using 8 risks taken from the data and 2 from the survey. The draft is released publically and the editing process is recorded in GitHub, once the public consensus has been reached the OWASP TOP 10 is released 


THE OWASP TOP 10 2021

Last updated in 2017, the new list was released on 24th september 2021 which, featured changes in category order category name and some new categories.


1) BROKEN ACCESS CONTROL: #5---->#1 

access control restricts users to act outside thier intended permission, failures in access control leads to data disclosure and destruction of data.
-Broken access Control allows attackers to BY-PASS AUTHORISATION SAFEGAURDS 
-Broken ACCESS Control allows to become a privileged user

to simplify broken access control gives an attacker the ability to 
-expose sensitive data 
-modify or destroy data
-perform any network function



PREVENTION 
-Rate limit
-adding aditional steps to login (grid, qna,) to verify the identity
-record ownership (such that not every user can read, create, update or delete.


2) CRYPTOGRAPHIC FAILURES: it was previously called sensitive data exposure (moved from #3--->#2)

Any failure responsible for the exposure of sensitive and critical data to an unauthorized entity can be considered a cryptographic failure.
cryptographic failures signifies a renwed focus by owasp on failures related to cryptography,

-Failures of secure data transfer
-Useful post exploit information 
-IN THE  POST EXPLOITATION PHASE IT OFTEN PROVIDES AN ATTACKER WITH USEFUL INFORMATION LIKE "HOW TO MAINTAIN PERSISTENT ACCESS" 

PREVENTION
-always use http's' 
-use trusted libraries to wirte crypto use google tink
-do not store sensitive data unnecessarily (exceptions)
-encrypt all sensitive data at rest



3) INJECTION : it was previously known as cross site scripting #1----->#3

Injection exploits a vulnerable computer program by 

-Introducing  hostile code to the program 
--which changes the way a program executes 
-Steal authentication cookies

Example: By injecting code into web application an attacker can steal authentication cookies and use them on other online services, tricking these services into thinking that the attacker is an actual user.

PREVENTION
-it requires keeping the data seperate from commands and queries 
-using limit command in sql which limits the data that is being exposed. 



4) INSECURE DESIGN : new category

it was included as a firm call for developers to include more security patterns and principles by design.

insecure design is the lack of security controls being integrated into the application throughout the development cycle. This can have security consequences as the application itself is not designed with security in mind.

-Important new application for network infrastructure.

PREVENTION
-secure design pattern 
-threat modeling 
-


5) SECURITY MISCONFIGURATION : #6---->#5

-it is a failure to implement all the security controls for a server or web application
-or implementing security controls but with errors(insecure security controls)

this occurs due to
- human errors 
  -misinterpreting system implementation 
  - not changing defaut login credentials 
  - lack of computer skills 
  - time pressure 

PREVENTION
-Configure applications securely 
-Remove unused feature, unused framework 
-sending security directives to clients 


6) VULNERABLE AND OUTDATED COMPONENTS: 

 A vulnerable and outdated component is a software component that is no longer being supported by the developer, making it susceptible to security vulnerabilities. Many times, a component has known vulnerabilities that don't get fixed due to a lack of maintainer.


- Operating Systems 
- Web /Application Servers 
- Data Management Systems 
- APIs
- Components, Runtime Environments, Libraries
that are vulnerable unsupported and out of date.

-1 vulnerable component is enough to compromise a system
-approx 18000 per year 
-finding the known vulnerability is an on going process

PREVENTION
-stay upto date on the new updates and components.
-ensure to have an on going plan for monitoring and applying updates or configuration changes.



7) IDENTIFICATION AND AUTHENTICATION FALIURES: 


application that fails to impliment function based on user's identity, authenticity and session managenent
- compromise of:
 - Passwords
 - Keys 
 - Session Tokens 
 - User account Information 
and other details to assume user identities 

- Multi-Factor Autentication are integral in authenticaticating key information like username and passwords

PREVENTION
-setting a minimum password requirement
-not letting to use weak password
-limit and delay failed login attempts


8) SOFTWARE AND DATA INTEGRITY FAILURES: (new)

this focuses on software updates, critical data, Ci/CD pipelines and includes insecure Desterillization 

this new category relates to code and infrastructure that does not protect against INTEGRITY VIOLATION 

EXAMPLE: an application like word press relies on plugins,
one compromised plugin can give an attacker access to your application.

PREVENTION
-OWASP Dependency check tool to ensure that the software and supply chain is verified 
-OWASP cyclone DX tool 



9) SECURITY LOGING AND MONITORING FAILURES: 

Insufficient logging and monitoring of systems can impact visibility, incident alerting, login failures, system failures and breaches
- Hard to test for 
- Lack of CVE/CSS Data

this puts a serious impact on 
 - visibility 
 - Digital  Forensics 
 
 PREVENTION
 -ensure that log data is encoded correctly to prevent injections etc.
 -dev sec ops team (development, security, and operations) need to establish effective mornitoring 
- adopt an incident response plan/ recovery plan  
 
 
10) SERVER-SIDE REQUEST FORGERY: (NEW)

THIS IS NUMBER 1 IN THE COMMUNITY SURVEY 

-It is a type of exploit where an attacker abuses the functionality of a server causing it to 
Access/Manipulate Inaccessible Info that would otherwise not be accessible to the attacker.

PREVENTION
-Network layer -- segement out access functionality of these remote resources into seperate network which reduces ssrf

-Deny by default firewall policy at the network level.

-Application layer-- sanitize and validate all of the client supplied input data 




HOW SHOULD YOU USE THE OWASP TOP 10??

- The OWASP top 10 is the go to listing for anyone concerned with raising their awareness of top risks.

- The addition of survey considerations as well as pure statistical data means that OWASP does not solely rely on data collected by automated tests. 

- Categories are ranked given three main considerations exploitability likelihood and technical impact.


HOWEVER........

-OWASP themselves claim that it is a baseline Pseudo-Standard 

-As an awareness document, it is regarded as the bare minimum reference for Coding, Reviews, tool suport and penetration testing.

-Being focused on AppSec means that many of the Top 10 findings cannot be easily tested for in house.

-Being a voluntary service means that participants releasing information publicaly do so theoretically without the experience of a real world attack. 
 