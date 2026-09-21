<html><head></head><body><h1>Common Problems</h1><p>This page documents common problems encountered when using or maintaining unofficial Krynet clients, ports, integrations, and other community projects.</p><p>Krynet-facing software is unusual compared with a conventional public API client because many unofficial clients interact with the <strong>Krynet web application</strong> rather than relying exclusively on a public API.</p><p>For community developers, this can be the practical compatibility path when:</p><ul><li><p>the API does not expose functionality required by the client</p></li><li><p>functionality exists in the web application but is not exposed through the API</p></li><li><p>direct API access has cost or usage constraints</p></li><li><p>the web application is the maintained interface</p></li><li><p>the project wants to follow the same user-facing path as Krynet's own web client</p></li></ul><p>That also means the browser security model becomes part of the client.</p><p>A community client may therefore have to deal with:</p><pre><code class="language-text">Krynet web application
        │
        ├── Authentication
        ├── Cookies / sessions
        ├── HTTP
        ├── WebSockets
        ├── CORS
        ├── CSP
        ├── Origin checks
        ├── Browser security
        ├── Permissions
        ├── Rate limits
        └── Server-side policy enforcement
</code></pre><p><strong>A failure in any one of these layers can make an unofficial client appear broken even when its core application code is functioning correctly.</strong></p><hr><h1>1. The Most Common Problem: <code>403 Forbidden</code></h1><p>The most important error to understand is:</p><pre><code class="language-text">403 Forbidden
</code></pre><p>or:</p><pre><code class="language-text">403 Access Denied
</code></pre><p>A typical sequence can look like:</p><pre><code class="language-text">Client
  │
  │ HTTPS
  ▼
Krynet
  │
  ├── request received
  ├── authentication checked
  ├── authorization checked
  ├── client/request behavior checked
  ├── security rules checked
  └── policy enforcement
          │
          ▼
       403
</code></pre><p>The request successfully reached Krynet.</p><p>The server simply refused to authorize it.</p><h3>Possible causes</h3><p>A <code>403</code> can be associated with:</p><ul><li><p>unsupported client behavior</p></li><li><p>unofficial authentication behavior</p></li><li><p>insufficient permissions</p></li><li><p>account restrictions</p></li><li><p>unsupported API usage</p></li><li><p>unsupported endpoints</p></li><li><p>security enforcement</p></li><li><p>policy enforcement</p></li><li><p>request validation</p></li><li><p>unusual request patterns</p></li><li><p>rate/abuse controls</p></li><li><p>platform restrictions</p></li><li><p>server-side compatibility changes</p></li></ul><p>Do <strong>not</strong> automatically assume:</p><pre><code class="language-text">403 = bug in the client
</code></pre><p>Likewise, do not automatically assume:</p><pre><code class="language-text">403 = permanent account ban
</code></pre><p>The actual response and request context must be investigated.</p><hr><h1>2. Unofficial Login Rejection</h1><p>Unofficial clients can encounter authentication failures even when the account itself works normally in Krynet's official web interface.</p><p>For example:</p><pre><code class="language-text">Official Krynet web
        │
        └── login → works

Unofficial client
        │
        └── login → 401 / 403
</code></pre><p>This can happen when the unofficial client does not reproduce the authentication flow Krynet expects.</p><p>Possible causes include:</p><ul><li><p>incorrect authentication endpoint</p></li><li><p>incorrect request format</p></li><li><p>missing cookies</p></li><li><p>missing headers</p></li><li><p>incorrect origin</p></li><li><p>unsupported authentication flow</p></li><li><p>expired session</p></li><li><p>invalid token</p></li><li><p>incorrect redirect handling</p></li><li><p>unsupported WebView behavior</p></li><li><p>server-side rejection of the request</p></li></ul><hr><h1>3. Why Unofficial Clients Often Use <code>Krynet.ai/web</code></h1><p>Community clients may use the Krynet web application as their compatibility surface rather than attempting to recreate every feature through a separate API implementation.</p><p>Conceptually:</p><pre><code class="language-text">Official web client
       │
       ▼
Krynet.ai/web
       │
       ├── web authentication
       ├── web session
       ├── web APIs
       ├── WebSockets
       └── web-only functionality
</code></pre><p>An unofficial client may interact with that same web-facing system through a browser, WebView, embedded browser, or compatible web layer.</p><p>This can be preferable to maintaining a completely separate API implementation when the web application exposes functionality that the public API does not.</p><p>It can also mean that <strong>web security restrictions are inherited by the community client</strong>.</p><hr><h1>4. The Web Application Is Not a Public API</h1><p>One of the biggest maintenance mistakes is assuming:</p><blockquote><p>"If the website can do it, there must be a public API for it."</p></blockquote><p>That is not necessarily true.</p><p>A web application can use:</p><ul><li><p>private endpoints</p></li><li><p>browser-specific requests</p></li><li><p>internal APIs</p></li><li><p>WebSockets</p></li><li><p>session cookies</p></li><li><p>special headers</p></li><li><p>server-generated state</p></li><li><p>browser-origin information</p></li><li><p>functionality not documented as public API</p></li></ul><p>Therefore:</p><pre><code class="language-text">Website functionality
        ≠
Public API functionality
</code></pre><p>An unofficial client should not assume that every web operation is an officially supported API contract.</p><hr><h1>5. API vs Web Client</h1><p>A useful mental model is:</p>
Approach | Main compatibility surface
-- | --
Official web | Krynet web application
Official API client | Public API
Unofficial web-based client | Krynet web behavior
Unofficial API client | Public API behavior
Embedded client | Web + browser security
Desktop wrapper | Web + browser/runtime behavior

<p>This table describes <strong>standard HTTP semantics</strong>, not a claim that every status is currently documented by Krynet.</p><hr><h1>49. What Maintainers Should Collect</h1><p>When a problem occurs, collect:</p><pre><code class="language-text">Client version:
Project/port:
Platform:
OS:
Browser/WebView:
Krynet web version, if known:
Timestamp:
Endpoint:
HTTP method:
HTTP status:
Response body:
Relevant response headers:
Request headers, sanitized:
Authentication state:
Whether official Krynet web works:
Whether another browser works:
Whether another network works:
Whether the problem is reproducible:
</code></pre><p>For browser problems also collect:</p><pre><code class="language-text">Console output
CORS errors
CSP violations
Network requests
WebSocket failures
Preflight requests
</code></pre><hr><h1>50. Never Publish Credentials</h1><p>Before opening an issue, remove:</p><pre><code class="language-text">Passwords
Access tokens
Refresh tokens
Session cookies
API keys
Authorization headers
Private messages
Personal files
Account identifiers where unnecessary
</code></pre><p>A debugging log can contain more sensitive information than expected.</p><hr><h1>51. Troubleshooting Decision Tree</h1><p>Start with:</p><pre><code class="language-text">                    Something failed
                           │
                           ▼
                  Did the request leave
                     the browser?
                    /             \
                  No               Yes
                  │                 │
              CSP / browser       What happened?
              security            │
                                  ▼
                              HTTP status?
                                  │
            ┌─────────────────────┼─────────────────────┐
            │                     │                     │
          401                   403                   429
            │                     │                     │
        Authentication       Authorization /        Rate limit
                              policy/security
            │                     │
            └──────────────┬──────┘
                           │
                     Is the behavior
                       supported?
                      /           \
                    Yes            No
                     │              │
              compatibility      document/
                 debugging        change behavior
</code></pre><hr><h1>52. When a 403 Is Actually the Correct Result</h1><p>A client should be prepared for:</p><pre><code class="language-text">Request
   ↓
Krynet
   ↓
403
   ↓
Client reports:
"Krynet refused this operation."
</code></pre><p>That is not necessarily a software failure.</p><p>If the operation is intentionally unavailable to that client, the correct behavior may simply be to tell the user.</p><p>Do not fabricate success.</p><hr><h1>53. When a 403 Is a Client Bug</h1><p>A 403 can still be caused by incorrect implementation.</p><p>Examples:</p><ul><li><p>wrong authentication state</p></li><li><p>missing required permission</p></li><li><p>malformed request</p></li><li><p>incorrect origin</p></li><li><p>incorrect endpoint</p></li><li><p>invalid request headers</p></li><li><p>broken session handling</p></li><li><p>unsupported API version</p></li><li><p>incorrect WebSocket handshake</p></li></ul><p>The status alone cannot identify the cause.</p><hr><h1>54. When the Official Web Client Works</h1><p>If:</p><pre><code class="language-text">Krynet.ai/web → works
Community client → fails
</code></pre><p>compare the two paths.</p><p>Useful questions:</p><ul><li><p>Is the community client using the same authentication mechanism?</p></li><li><p>Does it preserve the same session state?</p></li><li><p>Is it using the same origin?</p></li><li><p>Does it make the same request?</p></li><li><p>Does it use the same WebSocket behavior?</p></li><li><p>Is the browser/WebView enforcing different security rules?</p></li><li><p>Is the client using a different API?</p></li><li><p>Is the request being blocked before it reaches Krynet?</p></li></ul><p>This comparison is often more useful than guessing at the error.</p><hr><h1>55. Automatic Updates</h1><p>Unofficial clients that track the Krynet web application may require frequent updates.</p><p>A server-side change can break:</p><pre><code class="language-text">Authentication
API calls
WebSockets
CSP compatibility
CORS behavior
Request formats
Response parsing
</code></pre><p>An auto-updating client can reduce the time between an upstream change and a compatible community release, but <strong>automatic updating is not a guarantee of compatibility</strong>.</p><p>Every update should still be tested.</p><hr><h1>56. Compatibility Is Not Permanent</h1><p>A community client that works today may stop working after Krynet changes:</p><pre><code class="language-text">Web application
API
authentication
security headers
CORS
CSP
WebSockets
permissions
rate limits
request validation
</code></pre><p>Therefore:</p><pre><code class="language-text">Working today
      ≠
Guaranteed forever
</code></pre><p>Track the Krynet behavior the project depends upon.</p><hr><h1>57. Do Not Hard-Code Temporary Workarounds Forever</h1><p>A common maintenance failure looks like:</p><pre><code class="language-text">Krynet changes
     ↓
client breaks
     ↓
temporary workaround
     ↓
workaround becomes permanent
     ↓
Krynet changes again
     ↓
everything breaks
</code></pre><p>Instead:</p><ol><li><p>Identify the actual compatibility difference.</p></li><li><p>Document why the workaround exists.</p></li><li><p>Isolate it.</p></li><li><p>Track the upstream behavior.</p></li><li><p>Remove it when no longer required.</p></li></ol><hr><h1>58. Maintainer Rule of Thumb</h1><p>When Krynet rejects something:</p><blockquote><p><strong>Understand the security layer before changing the client.</strong></p></blockquote><p>Ask:</p><pre><code class="language-text">Was it blocked by:
    ↓
Browser CSP?
Browser CORS?
Cookie policy?
Origin policy?
TLS?
Authentication?
Authorization?
Rate limiting?
API compatibility?
Server policy?
Infrastructure?
</code></pre><p>Only after identifying the layer should code be changed.</p><hr><h1>59. The Golden Rule</h1><p>A community client should never assume:</p><pre><code class="language-text">"I can reach Krynet, therefore Krynet will let me do this."
</code></pre><p>Instead:</p><pre><code class="language-text">Reachability
    ↓
TLS
    ↓
Browser security
    ↓
Authentication
    ↓
Authorization
    ↓
Request validation
    ↓
Policy/security enforcement
    ↓
Application operation
</code></pre><p>Every layer can independently reject or prevent the operation.</p><hr><h1>Related Pages</h1><ul><li><p><a>Home</a></p></li><li><p><a>Compatibility</a></p></li><li><p><a>Security</a></p></li><li><p><a>Development</a></p></li><li><p><a>Contributing</a></p></li><li><p><a>Installation</a></p></li></ul><hr><h1>Scope</h1><p>This page describes troubleshooting for independent projects in <strong>Krynet Community Ports</strong>.</p><p>Community Ports is independent community software and should not be treated as equivalent to official Krynet software. Individual projects can have different compatibility, security, dependency, testing, release, and authentication characteristics.</p><p>When diagnosing a failure, use the project's own documentation and current official Krynet documentation where applicable.</p><p><strong>Do not bypass security controls merely to make an unofficial client appear compatible.</strong></p></body></html>