# HTTP in Detail — TryHackMe  
I just completed [HTTP in Detail](https://tryhackme.com/room/httpindetail) on TryHackMe!
And with this earned the webber badge:

<img width="190" height="82" alt="image" src="https://github.com/user-attachments/assets/2680bf18-4bfc-45a0-a8d5-8cd7e4f2278a" />

HTTP in Detail  
Pre Security → Networking → Web Fundamentals  


Finds:  
- Concepts: CRUD, status codes, headers, cookies & certificate validation.  
- Detected invalid certificate on the mock webpage.  
- Reviewed how browsers interpret Content-Length, protocol versions, and secure transport.  
- Identified correct HTTP methods for creation, update, deletion and reading.  
- Inspected raw request/response structure and its key metadata.  

<details>
<summary><strong>📘 HTTP Status Codes (Quick Reference)</strong></summary>

<br>

| Code       | Meaning                                          |
|------------|--------------------------------------------------|
| 201    | Created — resource created successfully           |
| 404    | Page Not Found — resource does not exist               |
| 503    | Service Unavailable — server overloaded          |
| 401    | Not Authorised — authentication required          |
| 100–199| Info — continue the request                        |
| 200–299| Success — all good                                |
| 300–399| Redirect — resource moved                        |
| 400–499| Client Error — client-side error                 |
| 500–599| Server Error — server-side error                |
| 200    | OK                                               |
| 301    | Moved Permanently                                |
| 302    | Found (redirect temporal)                        |
| 400    | Bad Request                                      |
| 403    | Forbidden                                        |
| 405    | Method Not Allowed                               |
| 500    | Internal Server Error                            |
| 503    | Service Unavailable                              |

<br>

</details>


<details>
<summary> Answers & Flag</summary>

Device name: THM-HTTP  
Installed RAM: 4.00 GB  
OS Version: Windows Server 2019  
Flag1: THM{INVALID_HTTP_CERT}  
Flag2: THM{INVALID_HTTP_CERT}

HTTP Basics: HTTP stands for → HyperText Transfer Protocol, the S stands for → secure, challenge flag → THM{INVALID_HTTP_CERT}, protocol used → HTTP/1.1, header that tells the browser how much data to expect → Content-Length  
HTTP Methods: create a new user account → POST, update your email address → PUT, remove an uploaded picture → DELETE, view a news article → GET  
Headers: browser being used → User-Agent, type of returned data → Content-Type, website requested → Host, save cookies → Set-Cookie.  

---
### Making Requests  
GET /room → THM{YOU'RE_IN_THE_ROOM}  
Resulting URL: `http://tryhackme.com/room`  

GET /blog?id=1 → THM{YOU_FOUND_THE_BLOG}  
Resulting URL: `http://tryhackme.com/blog?id=1`  

DELETE /user/1 → THM{USER_IS_DELETED}  
Resulting URL: `http://tryhackme.com/user/1`  

PUT /user/2 with username=admin → THM{USER_HAS_UPDATED}  
Resulting URL: `http://tryhackme.com/user/2`  

POST /login with username=thm & password=letmein → THM{LOGIN_SUCCESS}  
Resulting URL: `http://tryhackme.com/login`  

</details>
This room covered: HTTP fundamentals, CRUD methods, HTTPS validation, certificate errors, headers, cookies, and how clients interpret protocol versions and responses.
---
