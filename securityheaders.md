# security headers

- HTTP Security Headers help improve the overall security of the web application by providing mitigations against attacks like Cross-Site Scripting (XSS), clickjacking, and others. We will now dig deeper into the following security headers:

  1. Content-Security-Policy (CSP)
  2. Strict-Transport-Security (HSTS)
  3. X-Content-Type-Options
  4. Referrer-Policy
 
- Content-Security-Policy (CSP)
- A CSP header is an additional security layer that can help mitigate against common attacks like Cross-Site Scripting (XSS)

- Strict-Transport-Security (HSTS)
- The HSTS header ensures that web browsers will always connect over HTTPS

- X-Content-Type-Options
- The X-Content-Type-Options header can be used to instruct browsers not to guess the MIME type of a resource but only use the Content-Type header

- Referrer-Policy
- This header controls the amount of information sent to the destination web server when a user is redirected from the source web server, such as when they click a hyperlink
