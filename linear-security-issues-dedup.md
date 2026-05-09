# Linear Security Issues - Deduplication Reference

Generated: 2026-05-09

## Security-Related Labels Found
- **Vulnerability** (primary label)
- **Security Review**
- **XSS**
- **XBOW** (Automated Security Scanner findings)
- **GETLABS** (Pentest findings)
- **CWE-862** (Missing Authorization)
- **CWE-840** (Business Logic Errors)
- **prodsec-ai** (Product Security AI)
- **Product Security**
- **privacy**

---

## Active Issues (In Progress / Todo / Triage / Backlog)

### CRITICAL / URGENT
| ID | Title | Status | Priority |
|---|---|---|---|
| SECOPS-536 | PHI/PII exposure in questapi logs — Datadog SDS insufficient | In Progress | High |
| SECIT-686 | MCS Unauthenticated PHI Exposure | In Progress | High |
| SECIT-624 | Publicly Exposed MongoDB Instances Hosting PII and PHI | In Progress | High |

### HIGH PRIORITY - IDOR / Authorization
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-787 | IDOR: Missing Authorization on GET /appointment/:id/group (Internal API) | Backlog | Medium |
| SECIT-786 | IDOR: Missing Authorization on PATCH /appointment-requests/:id/cancel (External API) | Backlog | High |
| SECIT-785 | IDOR: Missing Authorization on GET /appointment/:id/collected-data-raw (External API) | Backlog | High |
| SECIT-784 | IDOR: Missing Authorization on GET /appointment/:id/collected-data (External API) | Backlog | High |
| SECIT-696 | [XBOW] IDOR in Appointment API — Enumeration of Patient Appointments, PHI Leakage | Todo | Medium |
| SECIT-750 | [GETLABS] IDOR Read — Unauthorized Access to Staff User Data via GET /user/staff | Triage | High |
| SECIT-748 | [GETLABS] IDOR Write — Unauthorized Modification of Staff Users via PATCH /user/staff/:id | Triage | High |

### HIGH PRIORITY - Authentication / Auth Bypass
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-692 | [XBOW] Authentication Bypass in /login/email — Email-Only Token Issuance | Todo | High |
| SECIT-695 | [XBOW] Auth Tokens Exposed in localStorage — Full Account Takeover | Todo | Medium |
| SECIT-381 | Pre-Account Takeover via Unverified Email Sessions and Automatic OAuth Account Linking | In Progress | Low |
| SECIT-463 | Verify JWT Algorithm Validation | Todo | Low |

### HIGH PRIORITY - XSS
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-710 | [GETLABS] Stored XSS via SVG upload — CDN serves application/xml without nosniff | Triage | High |
| SECIT-709 | [GETLABS] Stored XSS via lastName HTML injection — POST /auth/register | Triage | Medium |
| SECIT-747 | [XBOW][EZRA] DOM XSS in / (Homepage) via lucid_core Parameter | Backlog | Medium |
| SECIT-744 | [XBOW][EZRA] DOM Cross-Site Scripting (XSS) in /care-team via lucid_core | Backlog | Medium |
| SECIT-746 | [XBOW][EZRA] Reflected XSS in /en-gb/care-team via lucid_core Parameter | Backlog | Medium |

### HIGH PRIORITY - File Upload / Injection
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-711 | [GETLABS] Unrestricted File Upload — POST /file accepts SVG, HTML, PHP, JS | Triage | High |
| SECIT-749 | [GETLABS] Mass Assignment — PIN Field Injection via PATCH /user/staff/:id | Triage | High |
| SECIT-471 | AI-Chat Vulnerable to Serialization Injection in LangChain | Todo | Medium |
| SECREQ-400 | Server-side request forgery in actions/internal_infra/freshpaint-proxy | In Progress | Medium |

### HIGH PRIORITY - Information Disclosure
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-769 | [FUNCTION HEALTH] Admin Impersonation Login Page Publicly Accessible | Triage | High |
| SECIT-753 | [GETLABS] Unauthenticated Partner Data Enumeration — 136 production partners | Triage | Medium |
| SECIT-751 | [GETLABS] Sensitive Data Exposure — Lockscreen PIN Stored in Plaintext | Triage | Medium |
| SECIT-739 | [GETLABS] Unauthenticated Access to Partner Configuration Data — GET /partner-url-referrer | Triage | Medium |
| SECIT-697 | [XBOW] Exposed Developer Tools Page at /devTools | Todo | Medium |
| SECIT-694 | [XBOW] Internal Guardrail Prompt & Orchestration Metadata Leaked via CopilotKit | Todo | Medium |
| SECIT-693 | [XBOW] Missing Access Control on /medical-docs/version | Todo | Medium |
| SECIT-691 | [XBOW] GraphQL Introspection Enabled + Verbose Error Disclosure on CopilotKit | Todo | Medium |
| SECIT-690 | [XBOW] Information Disclosure in CopilotKit /info Endpoint | Todo | Medium |
| SECIT-688 | [XBOW] Source Code Disclosure via Exposed Source Map | Todo | Medium |
| SECIT-712 | [GETLABS] POST /file validation error leaks internal file purpose enum | Triage | Medium |
| SECIT-713 | [GETLABS] Admin can read and overwrite other admins' PINs via staff API | Backlog | High |

### HIGH PRIORITY - Business Logic
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-689 | [XBOW] Payment Bypass in Gift Purchase — Unlimited Free Gift Codes via Fake payment_intent_id | Todo | Medium |
| SECIT-361 | Promo Code Brute-Force Vulnerability Due to Missing Rate Limiting | In Review | Medium |

### MEDIUM PRIORITY - Rate Limiting
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-772 | [GETLABS] Missing Rate Limiting on POST /lab-sample-guidelines | Triage | Medium |
| SECIT-771 | [GETLABS] Missing Rate Limiting on POST /routing-groups | Triage | Medium |
| SECIT-464 | Enable Rate Limiting for MCP Endpoints | Todo | Medium |

### MEDIUM PRIORITY - Infrastructure / CVE
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-770 | Publicly exposed container - enterprise-sftp-sftpgo (CVE-2025-59937) | In Progress | High |
| SECIT-743 | Missing Critical Windows Server 2019 patch – auto-receive-instance | Triage | High |
| SECIT-737 | Vulnerable container image flash-infra-flash-orthanc in dev-flash-infra-ecs | Triage | High |
| SECIT-736 | Vulnerable container image flash-infra-dicom-systems-orthanc | Triage | High |
| SECIT-141 | GoLang Vulnerability in Production Environment (CVE-2024-45337) | Todo | Medium |

### MEDIUM PRIORITY - AI/LLM Security
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-469 | PHI Exfiltration via Link Smuggling | Todo | Medium |
| SECIT-468 | Memory Poisoning via Emotional Manipulation | Todo | Low |
| SECIT-165 | LLM – Information Exposure via Prompt Injection | Todo | Medium |
| SECIT-169 | LLM – Unnecessary metadata disclosure | In Progress | Medium |

### MEDIUM PRIORITY - Configuration / Headers
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-407 | Missing Permissions-Policy Header | In Review | Low |
| SECIT-408 | Deprecated TLS Versions Enabled (TLS 1.0 and TLS 1.1) | Todo | Low |
| SECIT-409 | Weak Cipher Suites Enabled | Done | Low |
| SECIT-411 | Missing Clear-Site-Data Header | Todo | Low |
| SECIT-412 | Missing X-Permitted-Cross-Domain-Policies Header | Todo | Low |
| SECIT-413 | Missing security.txt File | Todo | Low |
| SECIT-410 | Missing Subresource Integrity (SRI) on External Scripts | Todo | Low |
| SECIT-221 | Weak Cipher Suites (TLS) | Todo | Low |

### MEDIUM PRIORITY - Secrets / Credentials
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-160 | Hardcoded Secrets in Terraform State Files | In Progress | Medium |
| SECIT-156 | Langsmith API Key Committed to GitHub | Todo | Medium |
| SECIT-360 | Hardcoded API Key Leaking Through Authentication Flow | Todo | Medium |
| SECOPS-133 | Over Privileged Service Accounts | Todo | Medium |

### MEDIUM PRIORITY - Other Open Issues
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-752 | [GETLABS] Host Header Injection — GET /partner-url-referrer | Triage | Low |
| SECIT-738 | [GETLABS] Information Disclosure — React Stack Trace via start param | Triage | Low |
| SECIT-740 | [GETLABS] Missing Uniqueness Constraint on Product key Field | Triage | Medium |
| SECIT-742 | [GETLABS] POST /lab-location/import-csv returns 500 on any CSV input | Backlog | Low |
| SECIT-741 | [GETLABS] GET /quality-investigation/export-csv returns 500 | Backlog | Low |
| SECIT-745 | [XBOW][EZRA] Open Redirect in /care-team via lucid_core Parameter | Backlog | Medium |
| SECIT-708 | [GETLABS] CDN misconfiguration — X-Content-Type-Options: nosniff missing | Triage | Medium |
| SECIT-189 | Admin App Dev - Exposed to Internet | Backlog | Medium |
| SECIT-353 | Weak DKIM keys (mailgun) | Todo | Medium |
| SECIT-362 | Unauthenticated Exposure of Product Catalog and Pricing Details | Todo | Medium |
| SECIT-384 | Unauthenticated Access to /medical-docs/version Endpoint | Todo | Low |
| SECIT-385 | Unauthenticated Access to /product/list Exposes Product Catalog | Todo | Low |
| SECIT-386 | Public Webhook and Deploy Endpoints in dxdora Dev Service | Todo | Medium |
| SECIT-387 | Unauthenticated Webhook Endpoint in Production Gateway | Todo | Medium |
| SECREQ-502 | Admin App – Open Redirect (Logout Callback) | Todo | Low |
| SECOPS-4 | Enforce Encrypted Connections for All DBs | Backlog | Medium |
| EPD-11405 | Secure Cloud Run dev ingress: switch from public to internal load balancer | Pending Deploy | None |
| DEVOPS-1458 | Refactor usage of function-prod-connector | Todo | High |
| SECIT-157 | ArgoCD Dev UI/API & Swagger Publicly Exposed | In Progress | Medium |
| SECIT-172 | Services running with writable root filesystem and missing no-new-privileges | In Progress | Medium |
| SECIT-173 | Missing USER Directive in Dockerfile | In Progress | Medium |
| SECIT-216 | Overly Permissive Firewall Rules | Todo | Medium |

### LOW PRIORITY - Mobile
| ID | Title | Status | Priority |
|---|---|---|---|
| SECIT-177 | Mobile API – Open redirect in Terra integration | Todo | Medium |
| SECIT-178 | Android – Vulnerable dependencies | Todo | Low |
| SECIT-179 | Android – Shared libraries lack security flags | Todo | Low |
| SECIT-180 | Android – User data is stored in cleartext | Todo | Low |
| SECIT-181 | iOS – User data is stored in cleartext | Todo | Low |
| SECIT-182 | Android – Unnecessary permissions in use | Todo | Low |
| SECIT-183 | Android – Application signed with SHA1withRSA | Todo | Low |
| SECIT-184 | Android – Application allows backup | Todo | Low |
| SECIT-185 | Android – Application shipped with debug file | Todo | Low |
| SECIT-187 | Android – Use of non-standard TLS/SSL providers | Todo | Low |
| SECIT-188 | Android & iOS – Missing application protections | Todo | Low |

---

## Completed Issues (Done) - Recent (last 3 months)

| ID | Title | Completed | Priority |
|---|---|---|---|
| SECREQ-495 | GraphQL Introspection Enabled | 2026-05-07 | Medium |
| SECIT-733 | High severity vulnerability in httpd on Dicom Systems Server Staging | 2026-04-24 | High |
| SECIT-729-735 | Multiple Windows Server / package vulnerability patches | 2026-04-24 | High |
| SECIT-725-728 | Multiple VM vulnerability patches (Node.js, telnet, inetutils) | 2026-04-24 | High |
| SECIT-687 | [XBOW] Missing Access Control in Firebase Storage Bucket (dev) | 2026-04-09 | High |
| SECIT-404 | Missing Strict-Transport-Security (HSTS) Header | 2026-04-07 | Low |
| SECIT-658 | IDOR in Agent Endpoint Allows Cross-Patient Medical Record Access | 2026-03-13 | Urgent |
| SECIT-650 | Exposed Google Maps API Key Enables Access to Gemini AI API | 2026-03-17 | Medium |
| SECIT-638 | member-app - Internet-facing VM with initial access vulns | 2026-04-09 | High |
| SECREQ-500 | Admin App – Insecure Session Cookie Configuration | 2026-03-06 | Medium |
| SECIT-621 | Unauthenticated IDOR allows brute-forcing access codes | 2026-03-03 | High |
| SECIT-622 | Unauthenticated Slack message injection via API | 2026-03-03 | High |
| SECIT-623 | Critical Privilege Escalation on Admin Portal via Client-Side Role Cookie | 2026-02-06 | Urgent |

---

## Canceled Issues

| ID | Title | Priority |
|---|---|---|
| SECREQ-501 | Admin App – Improper Error Handling | Low |
| SECOPS-533 | [GETLABS] Missing Rate Limiting on POST /routing-groups (duplicate) | Medium |
| SECIT-186 | iOS – Binary and frameworks contain debugging symbols | Low |
| SECIT-403 | Missing Content-Security-Policy (CSP) Header | Low |
| SECIT-514 | CVE-2026-22028 - HTML Injection vulnerability in Admin app | Medium |
| SECIT-71 | Username Enumeration via Password Reset Endpoint | Medium |
| SECIT-52 | Use of Personal Email Addresses in Slack | Medium |
| SECIT-140 | Exposed Prometheus Metrics | Medium |
| SECIT-164 | Vulnerable dependencies in use | Medium |

---

## Total: ~170+ security issues found with "Vulnerability" label
- **Active (non-closed):** ~80+ issues
- **Completed:** ~75+ issues
- **Canceled:** ~10+ issues
