Authentication is the process of verifying the identity of a given user or client. In other words, it involves making sure that they really are who they claim to be.



1. Something you know, such as a password or the answer to a security question. These are sometimes referred to as "KNOWLEDGE FACTOR".

2. Something you have, that is, a physical object like a mobile phone or security token. These are sometimes referred to as "POSSESSION FACTOR".

3. Something you are or do, for example, your biometrics or patterns of behavior. These are sometimes referred to as "INHERITENCE FACTOR"


-------------------------------------------------------------------------------------------------------------------------------


DIRECTORY TRAVERSAL
Directory traversal (also known as file path traversal) is a web security vulnerability that allows an attacker to read arbitrary files on the server that is running an application. This might include application code and data, credentials for back-end systems, and sensitive operating system files

../../../etc/passwd

REFER IMAGE IN NOTES "DIRECTORY TRAVERSAL" 

-------------------------------------------------------------------------------------------------------------------------------


OS COMMAND INGECTION
OS command injection (also known as shell injection) is a web security vulnerability that allows an attacker to execute arbitrary operating system (OS) commands on the server that is running an application, and typically fully compromise the application and all its data. 
 
 Out-of-band application security testing (OAST)
 
Ways of injecting OS commands:

A variety of shell metacharacters can be used to perform OS command injection attacks.

A number of characters function as command separators, allowing commands to be chained together. The following command separators work on both Windows and Unix-based systems:

&
&&
|
||

The following command separators work only on Unix-based systems:

;
Newline (0x0a or \n)

On Unix-based systems, you can also use backticks or the dollar character to perform inline execution of an injected command within the original command:

`
injected command `

$(
injected command )

REFER "OS COMMAND injection" image for attack.


-------------------------------------------------------------------------------------------------------------------------------

Business logic vulnerabilities are flaws in the design and implementation of an application that allow an attacker to elicit unintended behavior. This potentially enables attackers to manipulate legitimate functionality to achieve a malicious goal. These flaws are generally the result of failing to anticipate unusual application states that may occur and, consequently, failing to handle them safely.

-------------------------------------------------------------------------------------------------------------------------------

Information disclosure, also known as information leakage, is when a website unintentionally reveals sensitive information to its users. Depending on the context, websites may leak all kinds of information to a potential attacker, including:

-Data about other users, such as usernames or financial information.

-Sensitive commercial or business data.

-Technical details about the website and its infrastructure.

---Some basic examples of information disclosure are as follows:

-Revealing the names of hidden directories, their structure, and their contents via a robots.txt file or directory listing

-Providing access to source code files via temporary backups

-Explicitly mentioning database table or column names in error messages

-Unnecessarily exposing highly sensitive information, such as credit card details

-Hard-coding API keys, IP addresses, database credentials, and so on in the source code

-Hinting at the existence or absence of resources, usernames, and so on via subtle differences in application behavior



-------------------------------------------------------------------------------------------------------------------------------


ACCESS CONTROL 
Access control (or authorization) is the application of constraints on who (or what) can perform attempted actions or access resources that they have requested. In the context of web applications, access control is dependent on authentication and session management:

Authentication: identifies the user and confirms that they are who they say they are.

Session management: identifies which subsequent HTTP requests are being made by that same user.

Access control: determines whether the user is allowed to carry out the action that they are attempting to perform.

Broken access controls are a commonly encountered and often critical security vulnerability. Design and management of access controls is a complex and dynamic problem that applies business, organizational, and legal constraints to a technical implementation. Access control design decisions have to be made by humans, not technology, and the potential for errors is high.

From a user perspective, access controls can be divided into the following categories:

Vertical access controls
Horizontal access controls
Context-dependent access controls

How to prevent access control vulnerabilities
Access control vulnerabilities can generally be prevented by taking a defense-in-depth approach and applying the following principles:

Never rely on obfuscation alone for access control.

Unless a resource is intended to be publicly accessible, deny access by default.

Wherever possible, use a single application-wide mechanism for enforcing access controls.

At the code level, make it mandatory for developers to declare the access that is allowed for each resource, and deny access by default.

Thoroughly audit and test access controls to ensure they are working as designe


-------------------------------------------------------------------------------------------------------------------------------

FILE UPLOAD VULNERABILITY
File upload vulnerabilities are when a web server allows users to upload files to its filesystem without sufficiently validating things like their name, type, contents, or size. Failing to properly enforce restrictions on these could mean that even a basic image upload function can be used to upload arbitrary and potentially dangerous files instead. This could even include server-side script files that enable remote code execution.

In some cases, the act of uploading the file is in itself enough to cause damage. Other attacks may involve a follow-up HTTP request for the file, typically to trigger its execution by the server.

What is the impact of file upload vulnerabilities?
The impact of file upload vulnerabilities generally depends on two key factors:

-Which aspect of the file the website fails to validate properly, whether that be its size, type, contents, and so on.

-What restrictions are imposed on the file once it has been successfully uploaded.

In the worst case scenario, the file's type isn't validated properly, and the server configuration allows certain types of file (such as .php and .jsp) to be executed as code. In this case, an attacker could potentially upload a server-side code file that functions as a web shell, effectively granting them full control over the server.

If the filename isn't validated properly, this could allow an attacker to overwrite critical files simply by uploading a file with the same name. If the server is also vulnerable to directory traversal, this could mean attackers are even able to upload files to unanticipated locations.

Failing to make sure that the size of the file falls within expected thresholds could also enable a form of denial-of-service (DoS) attack, whereby the attacker fills the available disk space.

For example, the following PHP one-liner could be used to read arbitrary files from the server's filesystem:

<?php echo file_get_contents('/path/to/target/file'); ?>

How to prevent file upload vulnerabilities
Allowing users to upload files is commonplace and doesn't have to be dangerous as long as you take the right precautions. In general, the most effective way to protect your own websites from these vulnerabilities is to implement all of the following practices:

*Check the file extension against a whitelist of permitted extensions rather than a blacklist of prohibited ones. It's much easier to guess which extensions you might want to allow than it is to guess which ones an attacker might try to upload.

*Make sure the filename doesn't contain any substrings that may be interpreted as a directory or a traversal sequence (../).

*Rename uploaded files to avoid collisions that may cause existing files to be overwritten.

*Do not upload files to the server's permanent filesystem until they have been fully validated.

*As much as possible, use an established framework for preprocessing file uploads rather than attempting to write your own validation mechanisms.

-------------------------------------------------------------------------------------------------------------------------------

SERVER SIDE REQUEST FORGERY (SSRF)
Server-side request forgery (also known as SSRF) is a web security vulnerability that allows an attacker to induce the server-side application to make requests to an unintended location.

In a typical SSRF attack, the attacker might cause the server to make a connection to internal-only services within the organization's infrastructure. In other cases, they may be able to force the server to connect to arbitrary external systems, potentially leaking sensitive data such as authorization credentials.

What is the impact of SSRF attacks?
A successful SSRF attack can often result in unauthorized actions or access to data within the organization, either in the vulnerable application itself or on other back-end systems that the application can communicate with. In some situations, the SSRF vulnerability might allow an attacker to perform arbitrary command execution.

An SSRF exploit that causes connections to external third-party systems might result in malicious onward attacks that appear to originate from the organization hosting the vulnerable application.

Blind SSRF vulnerabilities
Blind SSRF vulnerabilities arise when an application can be induced to issue a back-end HTTP request to a supplied URL, but the response from the back-end request is not returned in the application's front-end response.

Blind SSRF is generally harder to exploit but can sometimes lead to full remote code execution on the server or other back-end components.

REFER "SSRF" IMAGE IN NOTES FOR ATTACK REFERENCE.


-------------------------------------------------------------------------------------------------------------------------------

Cross-site scripting (XSS)

Cross-site scripting (also known as XSS) is a web security vulnerability that allows an attacker to compromise the interactions that users have with a vulnerable application. It allows an attacker to circumvent the same origin policy, which is designed to segregate different websites from each other. Cross-site scripting vulnerabilities normally allow an attacker to masquerade as a victim user, to carry out any actions that the user is able to perform, and to access any of the user's data. If the victim user has privileged access within the application, then the attacker might be able to gain full control over all of the application's functionality and data.

How does XSS work?
Cross-site scripting works by manipulating a vulnerable web site so that it returns malicious JavaScript to users. When the malicious code executes inside a victim's browser, the attacker can fully compromise their interaction with the application.

TYPES

'Reflected XSS, where the malicious script comes from the current HTTP request.

'Stored XSS, where the malicious script comes from the website's database.

'DOM-based XSS, where the vulnerability exists in client-side code rather than server-side code.

How to prevent XSS attacks

Preventing cross-site scripting is trivial in some cases but can be much harder depending on the complexity of the application and the ways it handles user-controllable data.

In general, effectively preventing XSS vulnerabilities is likely to involve a combination of the following measures:

Filter input on arrival. At the point where user input is received, filter as strictly as possible based on what is expected or valid input.

Encode data on output. At the point where user-controllable data is output in HTTP responses, encode the output to prevent it from being interpreted as active content. Depending on the output context, this might require applying combinations of HTML, URL, JavaScript, and CSS encoding.

Use appropriate response headers. To prevent XSS in HTTP responses that aren't intended to contain any HTML or JavaScript, you can use the Content-Type and X-Content-Type-Options headers to ensure that browsers interpret the responses in the way you intend.

Content Security Policy. As a last line of defense, you can use Content Security Policy (CSP) to reduce the severity of any XSS vulnerabilities that still occur.

REFER XSS IMAGE IN NOTES FOR REFERENCE


