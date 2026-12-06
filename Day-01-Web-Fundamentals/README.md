# Day 01 – Web Fundamentals

> Full-Stack Development Journey | Technical Interview Revision Notes

## 1. Internet and World Wide Web

### What is the Internet?

The internet is a global network of interconnected devices that communicate using standardized networking protocols.

### What is the World Wide Web?

The World Wide Web is a collection of interconnected webpages and resources accessed through the internet.

### Internet vs WWW

| Internet | World Wide Web |
|---|---|
| Network infrastructure | Service operating over the internet |
| Connects devices | Connects web resources |
| Supports email, FTP, web and other services | Primarily uses HTTP and HTTPS |

**Remember:** The web uses the internet, but the internet is not limited to the web.

---

## 2. Client-Server Architecture

### What is a Client?

A client is a program or device that requests information or services.

Examples: Chrome, Postman and mobile applications.

### What is a Server?

A server is a program or computer that receives requests, processes them and provides responses.

### How does client-server communication work?

```text
Client
   ↓
Request
   ↓
Server
   ↓
Processing
   ↓
Response
   ↓
Client
```

**Real-world example:** When a user logs into a website, the browser sends login information to the backend server. The server verifies the credentials and returns a response.

---

## 3. IP Address

An IP address identifies a network interface and allows communication across IP networks.

### IPv4 vs IPv6

| IPv4 | IPv6 |
|---|---|
| 32-bit address | 128-bit address |
| Limited address space | Much larger address space |
| Example: 192.168.1.10 | Example: 2001:db8::1 |

### Public vs Private IP

| Public IP | Private IP |
|---|---|
| Used for communication over the public internet | Used within private networks |
| Globally routable | Not directly routable over the public internet |
| Generally assigned by an ISP or hosting provider | Generally assigned within a local network |

**Windows command:**

```bash
ipconfig
```

Used to inspect network configuration and IP addresses.

---

## 4. DNS – Domain Name System

DNS translates domain names into IP addresses and provides other domain-related information.

Humans remember domain names more easily than numerical IP addresses.

### How DNS works

```text
User enters domain name
          ↓
Browser / OS checks DNS cache
          ↓
DNS resolver
          ↓
Root DNS server
          ↓
TLD DNS server
          ↓
Authoritative DNS server
          ↓
IP address returned
          ↓
Browser connects to destination
```

Cached results can eliminate some of these steps.

### Interview Question

**What happens if DNS fails?**

The browser may be unable to resolve the domain name into an IP address and therefore cannot establish the required connection using that domain.

---

## 5. Localhost and Loopback Address

Localhost refers to the local machine.

```text
localhost
127.0.0.1
::1
```

- `127.0.0.1` is a commonly used IPv4 loopback address.
- `::1` is the IPv6 loopback address.
- Communication through loopback remains within the local machine.

### Interview Question

**Does every computer have a unique localhost address?**

No. Different computers can use the same loopback address because it refers to their own local machine.

---

## 6. Port Numbers

A port number helps identify a network service or communication endpoint on a device.

| Port | Common Usage |
|---|---|
| 20/21 | FTP |
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3000 | Development servers |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 8000 | Development servers |
| 8080 | Alternative HTTP port |

### Example

```text
http://localhost:8000
```

- `http` – Protocol
- `localhost` – Host
- `8000` – Port number

### Interview Question

**Why do we need ports when we already have IP addresses?**

An IP address identifies a network interface, while a port helps identify the particular service or communication endpoint.

---

## 7. TCP and UDP

### TCP – Transmission Control Protocol

TCP provides reliable, ordered communication between applications.

### TCP Three-Way Handshake

```text
Client                 Server
   |------ SYN ---------->|
   |<----- SYN-ACK -------|
   |------ ACK ---------->|
   |                      |
   Connection established
```

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No built-in delivery guarantee |
| Ordered data delivery | No built-in ordering guarantee |
| Retransmits lost data | No automatic retransmission |
| Used in SSH and HTTP/1.1 or HTTP/2 | Used in gaming, DNS and QUIC |

HTTP/3 uses QUIC, which operates over UDP.

---

## 8. HTTP and HTTPS

### HTTP – Hypertext Transfer Protocol

An application-layer protocol used to exchange information between clients and servers.

### HTTPS – Hypertext Transfer Protocol Secure

HTTP communication protected using TLS.

### HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| Unencrypted communication | Encrypted communication |
| Default port 80 | Default port 443 |
| No built-in server authentication | Server authentication through certificates |
| Data can be intercepted and read | Protects data in transit |

### TLS – Transport Layer Security

TLS provides:

- Encryption – Protects information from unauthorized reading.
- Integrity – Helps detect unauthorized modification.
- Authentication – Verifies the identity of the server using certificates.

### Interview Question

**Does HTTPS guarantee that a website is trustworthy?**

No. HTTPS protects communication with the website, but the website itself can still be malicious.

---

## 9. HTTP Request and Response

### HTTP Request

A message sent by a client to a server.

Main components:

- HTTP method
- Request target
- Headers
- Optional body

Example:

```http
POST /users HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "name": "Arun"
}
```

### HTTP Response

A message returned by the server.

Main components:

- Status code
- Headers
- Optional body

Example:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
    "id": 1,
    "name": "Arun"
}
```

---

## 10. HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve information | View profile |
| POST | Submit or create information | Register user |
| PUT | Replace a resource | Replace profile |
| PATCH | Partially modify a resource | Change username |
| DELETE | Remove a resource | Delete account |
| HEAD | Retrieve headers without response content | Check resource metadata |
| OPTIONS | Discover communication options | Check supported methods |

### GET vs POST

| GET | POST |
|---|---|
| Retrieves information | Submits information for processing |
| Should not modify server state | Can modify server state |
| Parameters commonly passed in URL | Data commonly passed in body |
| Safe and idempotent | Not necessarily idempotent |

POST is not automatically secure. HTTPS is required to protect transmitted data.

### PUT vs PATCH

| PUT | PATCH |
|---|---|
| Complete replacement | Partial modification |
| Typically sends complete resource | Sends required changes |
| Idempotent | Not necessarily idempotent |

### What is Idempotency?

Performing the same request multiple times has the same intended effect on server state as performing it once.

| Method | Idempotent |
|---|---|
| GET | Yes |
| POST | Not necessarily |
| PUT | Yes |
| PATCH | Not necessarily |
| DELETE | Yes |

DELETE is idempotent even if repeated requests return different status codes, because the intended final state remains the same.

---

## 11. HTTP Headers

Headers provide additional information about HTTP requests and responses.

| Header | Purpose |
|---|---|
| Content-Type | Format of transmitted content |
| Authorization | Authentication credentials |
| Accept | Preferred response format |
| User-Agent | Information about the client |
| Cookie | Sends applicable cookies to the server |
| Set-Cookie | Instructs browser to store a cookie |
| Cache-Control | Controls caching behavior |
| Host | Identifies the requested host in HTTP/1.1 |
| Content-Length | Message content length in bytes |
| Location | Redirect destination or created resource location |

### Content-Type vs Accept

- `Content-Type` describes the format of the content being sent.
- `Accept` describes the response formats preferred by the client.

---

## 12. HTTP Status Codes

### Status Code Categories

| Range | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

### Important Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found – Temporary Redirect |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized – Valid authentication required |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### 401 vs 403

- **401:** Valid authentication credentials are missing or invalid.
- **403:** The server understands the request but refuses access.

### 404 vs 500

- **404:** Requested resource could not be found.
- **500:** The server encountered an unexpected error.

---

## 13. Stateless Communication

HTTP is a stateless protocol.

Each request is processed independently at the protocol level. HTTP does not automatically remember previous requests.

Applications can maintain user state using:

- Cookies
- Server-side sessions
- Authentication tokens
- Databases

### Interview Question

**If HTTP is stateless, how does a website remember that a user is logged in?**

The application can associate subsequent requests with a user through session identifiers or authentication tokens.

---

## 14. Browser Caching

Caching stores previously retrieved resources so that they can be reused.

### Advantages

- Faster page loading
- Reduced network traffic
- Reduced server workload
- Improved user experience

### Important Headers

| Header | Purpose |
|---|---|
| Cache-Control | Defines caching rules |
| ETag | Identifies a particular resource version |
| Last-Modified | Indicates when a resource was modified |
| If-None-Match | Validates a cached resource using ETag |
| If-Modified-Since | Validates using modification time |

### What is 304 Not Modified?

The server indicates that the cached resource is still valid. The browser can reuse its existing copy.

### Cache vs Cookies

| Cache | Cookies |
|---|---|
| Stores reusable resources | Stores small pieces of information |
| Improves performance | Can maintain user-related state |
| Examples: Images, CSS, JavaScript | Examples: Session ID, preferences |

---

## 15. Cookies and Sessions

### Cookies

Small pieces of information stored by the browser that can automatically accompany applicable HTTP requests.

Examples:

- Session identifiers
- User preferences
- Language settings

### Sessions

A mechanism for maintaining user-related state across multiple requests.

### Session-Based Authentication Flow

```text
User submits login credentials
              ↓
Server verifies credentials
              ↓
Server creates session
              ↓
Server sends session ID in cookie
              ↓
Browser stores cookie
              ↓
Browser sends cookie in future requests
              ↓
Server identifies session
```

### Cookies vs Sessions

| Cookies | Server-Side Sessions |
|---|---|
| Stored in browser | State stored on server |
| Limited storage capacity | Depends on server configuration |
| Can accompany HTTP requests | Usually accessed using a session ID |
| Can persist based on expiration | Expires according to server rules |

### Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| HttpOnly | Prevents JavaScript from reading the cookie |
| Secure | Restricts transmission to secure connections |
| SameSite | Controls cross-site cookie behavior |
| Expires | Defines expiration date |
| Max-Age | Defines cookie lifetime |
| Path | Restricts applicable request paths |
| Domain | Controls applicable domains |

---

## 16. localStorage and sessionStorage

### Browser Storage Comparison

| Feature | Cookies | localStorage | sessionStorage |
|---|---|---|---|
| Location | Browser | Browser | Browser |
| Typical capacity | Approximately 4 KB per cookie | Several MB | Several MB |
| Lifetime | Depends on expiration | Until cleared, generally | Page session |
| Automatically sent to server | When applicable | No | No |
| JavaScript access | Unless HttpOnly | Yes | Yes |

### Practical Implementation

Local Storage:

```javascript
localStorage.setItem("name", "Ruthwik");

localStorage.getItem("name");

localStorage.removeItem("name");

localStorage.clear();
```

Session Storage:

```javascript
sessionStorage.setItem("course", "Full Stack");

sessionStorage.getItem("course");

sessionStorage.removeItem("course");
```

Cookies:

```javascript
document.cookie = "theme=bright";
```

### Interview Question

**Does localStorage expire when the browser closes?**

Normally, no. Its contents generally remain until explicitly removed or cleared by the browser.

### Security Note

Avoid storing passwords or other sensitive information in browser storage. JavaScript-accessible storage can be exposed through cross-site scripting vulnerabilities.

---

## 17. Chrome Developer Tools

Developer Tools help developers inspect, debug and analyze web applications.

| Tab | Purpose |
|---|---|
| Elements | Inspect HTML and CSS |
| Console | Execute JavaScript and inspect errors |
| Network | Inspect network requests |
| Application | Inspect browser storage |
| Sources | Inspect and debug source code |
| Performance | Analyze runtime performance |

### Network Tab

| Section | Purpose |
|---|---|
| Headers | Request and response metadata |
| Payload | Submitted request data |
| Preview | Formatted response |
| Response | Returned content |
| Timing | Request duration breakdown |
| Cookies | Cookie information |

### Important Network Timing Terms

| Term | Meaning |
|---|---|
| DNS Lookup | Time spent resolving domain |
| Initial Connection | Time spent establishing connection |
| SSL/TLS | Time spent establishing secure communication |
| TTFB | Time to First Byte |
| Content Download | Time spent receiving response content |

### Interview Question

**Why do changes made in the Elements tab disappear after refreshing?**

DevTools modifies the current DOM locally. It does not modify the original server files.

---

## 18. Frontend vs Backend

| Frontend | Backend |
|---|---|
| User interface | Application logic |
| Generally runs in browser | Generally runs on server |
| Handles user interaction | Processes requests |
| Displays information | Communicates with databases |
| HTML, CSS, JavaScript | Python, Java, Node.js, etc. |

### Full-Stack Development

Full-stack development involves building both frontend and backend components of an application.

### Application Architecture

```text
User
  ↓
Frontend
  ↓
HTTP Request / API
  ↓
Backend
  ↓
Database
  ↓
Backend
  ↓
HTTP Response
  ↓
Frontend
```

---

## 19. How Web Servers Work

A web server receives HTTP requests and returns HTTP responses.

### Static vs Dynamic Content

| Static Content | Dynamic Content |
|---|---|
| Pre-existing files | Generated based on application logic |
| Same file can be returned to multiple users | Can vary between users |
| Images, CSS, static HTML | Dashboard, search results, user profile |

### Practical – Python HTTP Server

Folder structure:

```text
server-practice/
└── index.html
```

Example HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Local Server</title>
</head>
<body>
    <h1>Hello World</h1>
</body>
</html>
```

Start server:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open in browser:

```text
http://localhost:8000
```

Stop server:

```bash
Ctrl + C
```

### What happens internally?

```text
Browser sends GET request
           ↓
Python HTTP server receives request
           ↓
Server locates index.html
           ↓
Server returns file with HTTP response
           ↓
Browser renders HTML
```

### Interview Question

**What is the difference between localhost and a deployed server?**

Localhost refers to the local machine. A deployed server runs an application in an environment where it is available to its intended users.

**Important:** Python's built-in HTTP server is suitable for simple development and testing, not production deployment.

---

## 20. Database Fundamentals

### What is a Database?

An organized collection of information that can be stored, retrieved and managed.

### What is DBMS?

A Database Management System is software used to create, manage and interact with databases.

### SQL vs NoSQL

| SQL Databases | NoSQL Databases |
|---|---|
| Relational data model | Multiple non-relational data models |
| Tables, rows and columns | Documents, key-value pairs, graphs, etc. |
| Usually predefined schema | Often flexible schema |
| Uses SQL | Query mechanisms vary |
| MySQL, PostgreSQL | MongoDB, Redis |

### Important Database Terms

| Term | Meaning |
|---|---|
| Table | Collection of related records |
| Row | Individual record |
| Column | Attribute of a record |
| Primary Key | Uniquely identifies a record |
| Foreign Key | References a key in a related table |
| Query | Request to retrieve or manipulate data |

### CRUD Operations

| Operation | SQL Command | HTTP Method |
|---|---|---|
| Create | INSERT | POST |
| Read | SELECT | GET |
| Update | UPDATE | PUT / PATCH |
| Delete | DELETE | DELETE |

The mapping between CRUD and HTTP methods is a common REST convention, not a mandatory one-to-one relationship.

---

## 21. API and REST API

### What is an API?

API stands for Application Programming Interface.

It defines how software components communicate and interact with each other.

### What is a REST API?

An API designed according to the principles of Representational State Transfer, an architectural style for networked applications.

REST APIs commonly use HTTP methods to operate on resources.

### REST Principles

- Client-server separation
- Stateless communication
- Cacheability
- Uniform interface
- Layered system
- Optional code on demand

### What is an Endpoint?

A specific API location through which a client interacts with a resource or service.

Example:

```text
GET /users/1
```

- GET – HTTP method
- users – Resource collection
- 1 – Resource identifier

### Example REST API Design

| Method | Endpoint | Operation |
|---|---|---|
| GET | /users | Retrieve users |
| GET | /users/1 | Retrieve user 1 |
| POST | /users | Create user |
| PUT | /users/1 | Replace user 1 |
| PATCH | /users/1 | Partially update user 1 |
| DELETE | /users/1 | Delete user 1 |

### API vs REST API

| API | REST API |
|---|---|
| General software interface | API following REST principles |
| Can use different protocols | Commonly uses HTTP |
| Different communication models | Resource-oriented communication |

**Remember:** Every REST API is an API, but not every API is a REST API.

---

## 22. JSON – JavaScript Object Notation

JSON is a lightweight, text-based format used to represent and exchange structured data.

### Example

```json
{
    "id": 1,
    "name": "Arun",
    "age": 20,
    "isStudent": true,
    "skills": ["Java", "Python"],
    "address": {
        "city": "Chennai"
    },
    "phone": null
}
```

### JSON Data Types

| Type | Example |
|---|---|
| String | "Arun" |
| Number | 20 |
| Boolean | true |
| Array | ["Java", "Python"] |
| Object | {"city": "Chennai"} |
| Null | null |

### JSON Rules

- Object keys must use double quotes.
- Strings must use double quotes.
- Comments are not allowed in standard JSON.
- Trailing commas are not allowed.
- Boolean values are lowercase.
- JSON does not support functions or undefined values.

### JSON vs JavaScript Object

JSON is a text-based data format, whereas a JavaScript object is an in-memory programming language structure.

---

## 23. Browser Rendering

Browser rendering is the process of converting webpage resources into visible content.

### Rendering Pipeline

```text
HTML → DOM
CSS  → CSSOM
        ↓
    Render Tree
        ↓
      Layout
        ↓
      Paint
        ↓
    Compositing
        ↓
   Visible Webpage
```

### Important Terms

| Term | Meaning |
|---|---|
| DOM | Document Object Model |
| CSSOM | CSS Object Model |
| Render Tree | Structure containing elements and styles needed for rendering |
| Layout | Calculates positions and dimensions |
| Paint | Produces visual drawing instructions |
| Compositing | Combines rendered layers |

### DOM Manipulation

JavaScript can modify the DOM to change webpage content dynamically.

Example:

```javascript
document.title = "New Title";

document.querySelector("h1").textContent = "Hello World";
```

### Interview Question

**What is the difference between HTML and DOM?**

HTML is the markup source. The DOM is the browser's object representation of the document, which can be modified dynamically.

---

## 24. Postman and API Testing

Postman is a tool used to send HTTP requests and inspect API responses without developing a frontend.

### Testing API

```text
https://jsonplaceholder.typicode.com
```

### GET Request

```http
GET /users/1
```

Expected status: `200 OK`

### POST Request

```http
POST /posts
```

Request body:

```json
{
    "title": "My First Post",
    "body": "I am learning full stack development",
    "userId": 1
}
```

Expected response:

```json
{
    "title": "My First Post",
    "body": "I am learning full stack development",
    "userId": 1,
    "id": 101
}
```

Expected status: `201 Created`

### Why was ID 101 returned?

JSONPlaceholder contains 100 sample posts. It simulates creating a new post with ID 101.

The new post is not permanently stored.

### PUT Request

```http
PUT /posts/1
```

```json
{
    "id": 1,
    "title": "Updated Post",
    "body": "I am learning PUT requests",
    "userId": 1
}
```

Expected status: `200 OK`

### PATCH Request

```http
PATCH /posts/1
```

```json
{
    "title": "Learning PATCH Request"
}
```

Expected status: `200 OK`

### DELETE Request

```http
DELETE /posts/1
```

Expected response:

```json
{}
```

Expected status: `200 OK`

### Important Observations

- Postman acts as an HTTP client.
- Postman does not generate resource IDs.
- The API server processes requests.
- JSONPlaceholder simulates write operations.
- A successful response does not necessarily prove permanent database storage.
- Real APIs may return different successful status codes.

---

## 25. Deployment

Deployment is the process of making an application available in its intended operating environment.

### Development vs Production

| Development | Production |
|---|---|
| Used for building and testing | Used by actual users |
| Frequently modified | Requires controlled changes |
| Debugging enabled when needed | Security and reliability prioritized |
| Often runs locally | Often runs on hosted infrastructure |

### Common Deployment Concepts

- Hosting
- Domain names
- Environment variables
- HTTPS certificates
- Application servers
- Database servers
- Monitoring

---

## 26. Most Important Interview Question

### What happens when you enter a URL in a browser?

1. The browser parses the URL.
2. It checks applicable caches.
3. DNS resolves the domain name if necessary.
4. The browser establishes or reuses a network connection.
5. Secure communication is established for HTTPS.
6. The browser sends an HTTP request.
7. The server processes the request.
8. The server may communicate with a database.
9. The server returns an HTTP response.
10. The browser parses HTML.
11. The browser retrieves additional resources when required.
12. DOM and CSSOM are constructed.
13. Layout, painting and compositing take place.
14. The webpage becomes visible.

This is a simplified flow. Caching, existing connections and different HTTP versions can change individual steps.

---

## 27. Frequently Asked Interview Questions

| Question | Short Answer |
|---|---|
| What is DNS? | Resolves domain names and provides domain-related records. |
| What is localhost? | Refers to the local machine. |
| Why are ports required? | To identify network communication endpoints. |
| What is TCP? | Reliable, ordered transport protocol. |
| What is HTTPS? | HTTP protected using TLS. |
| Is HTTP stateless? | Yes. |
| What is idempotency? | Repeated identical requests have the same intended effect on server state. |
| What is GET used for? | Retrieving resources. |
| What is POST used for? | Submitting data for processing, often creating resources. |
| PUT vs PATCH? | Replacement vs partial modification. |
| 401 vs 403? | Authentication required vs access refused. |
| 200 vs 201? | Successful request vs resource created. |
| What is 304? | Cached resource remains valid. |
| What is a cookie? | Small browser-stored data that can accompany HTTP requests. |
| What is a session? | Mechanism for maintaining user-related state. |
| What is localStorage? | Persistent browser-side storage. |
| What is sessionStorage? | Browser storage associated with a page session. |
| What is an API? | Interface for software communication. |
| What is REST? | Architectural style for networked applications. |
| What is JSON? | Text-based structured data format. |
| What is CRUD? | Create, Read, Update and Delete. |
| What is DBMS? | Software for managing databases. |
| What is DOM? | Object representation of a document. |
| What is Postman? | Tool for sending and testing API requests. |
| What is deployment? | Making an application available in its intended environment. |

---

## 28. Common Interview Mistakes

- Internet and WWW are not the same.
- DNS does not store webpage content.
- Localhost is not a globally unique IP address.
- HTTP and HTTPS are application-layer communication protocols.
- POST is not automatically secure.
- HTTPS does not guarantee that a website is legitimate.
- HTTP does not automatically maintain user sessions.
- Cookies and browser cache serve different purposes.
- localStorage is not automatically sent to the server.
- PUT and PATCH are not identical.
- JSON is not a programming language.
- REST and API are not interchangeable terms.
- Postman is a client, not a backend server.
- DevTools changes do not permanently modify server files.
- A 200 response alone does not prove permanent database storage.

---

## 29. Last-Minute Revision Cheat Sheet

```text
Internet       → Network infrastructure
WWW            → Web resources
DNS            → Domain resolution
IP             → Network interface address
Port           → Communication endpoint
Localhost      → Local machine
TCP            → Reliable ordered communication
TLS            → Secure communication
HTTP           → Request-response protocol
HTTPS          → HTTP protected by TLS
GET            → Retrieve
POST           → Submit / Create
PUT            → Replace
PATCH          → Partial update
DELETE         → Remove
200            → OK
201            → Created
204            → No Content
304            → Not Modified
400            → Bad Request
401            → Authentication Required
403            → Forbidden
404            → Not Found
500            → Internal Server Error
Cookie         → Browser-stored information
Session        → User-related state
localStorage   → Persistent browser storage
sessionStorage → Page-session storage
Cache          → Reuse resources
Frontend       → User interface
Backend        → Application logic
Database       → Data storage and management
CRUD           → Create, Read, Update, Delete
API            → Software interface
REST           → Architectural style
JSON           → Structured data format
DOM            → Document object representation
CSSOM          → CSS object representation
Postman        → API testing
Deployment     → Application availability
```

---

## 30. Learning and Revision Status

| Topic | Status |
|---|---|
| Internet and Networking | Covered |
| HTTP and HTTPS | Covered |
| Chrome DevTools | Practised |
| Browser Storage | Practised |
| Local HTTP Server | Practised – needs conceptual revision |
| Database Fundamentals | Covered |
| REST APIs | Covered |
| JSON | Covered |
| Browser Rendering | Practised |
| Postman GET and POST | Practised |
| Postman PUT, PATCH and DELETE | Covered – results need verification |
| Additional Interview Concepts | Further revision required |

### Topics to Revisit During Backend Development

- Internal working of servers
- Authentication and authorization
- Session management
- Backend and database communication
- Custom REST API development
- HTTP request processing
- Application deployment

---

**Day 01 – Web Fundamentals Completed**

**Next: Day 02 – HTML from Scratch**
