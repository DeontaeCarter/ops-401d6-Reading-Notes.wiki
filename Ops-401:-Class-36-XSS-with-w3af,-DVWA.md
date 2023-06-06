# XSS with w3af, DVWA

> ## <u> Resources
* [Cross-site Scripting ](https://portswigger.net/web-security/cross-site-scripting)
***
1. Explain how a cross-site scripting attack works in non-technical terms.
* Is like a sneaky hacker hiding a secret message in a website or application that can trick your browser into doing things you didn't intend, like giving out your personal information.
2. What are the three types of XSS attacks?
* [Reflected XSS](https://portswigger.net/web-security/cross-site-scripting#reflected-cross-site-scripting), where the malicious script comes from the current HTTP request.
* [Stored XSS](https://portswigger.net/web-security/cross-site-scripting#stored-cross-site-scripting), where the malicious script comes from the website's database.
* [DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting#dom-based-cross-site-scripting), where the vulnerability exists in client-side code rather than server-side code.
2. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
* Impersonate or masquerade as the victim user.
* Capture the user's login credentials.
* Read any data that the user is able to access.
3. What are some security controls that can be implemented to prevent XSS attacks?
* Filter input on arrival. At the point where user input is received, filter as strictly as possible based on what is expected or valid input.
* Encode data on output. At the point where user-controllable data is output in HTTP responses, encode the output to prevent it from being interpreted as active content. Depending on the output context, this might require applying combinations of HTML, URL, JavaScript, and CSS encoding.
## Things I want to know more about
* How many ways can XSS get detected before any harm is done?