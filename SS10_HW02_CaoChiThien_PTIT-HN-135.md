## 1. Prompt tối ưu (5 thành phần + có edge-case traps)

```text
ROLE:
You are a Senior System Analyst and Security Architect with deep expertise in authentication systems, JWT, and RBAC-based access control in enterprise-grade Java/Spring Boot systems.

GOAL:
Generate a complete and production-level Functional Requirements Specification (FRS) for the "Login / Authentication Module" of the Shop AI system.

CONTEXT:
The Shop AI system uses:
- JWT (JSON Web Token) for stateless authentication
- RBAC (Role-Based Access Control) for authorization
- Backend is assumed to be Spring Boot-based REST API
- Authentication flow includes login, token validation, session management, and access control enforcement
The FRS must reflect real-world enterprise security behavior, not a simplified academic model.

CONSTRAINTS:
- Must be written in formal Software Requirements Specification style.
- Must separate functional requirements into clearly numbered sections.
- Must explicitly define system behavior for both success and failure scenarios.
- Must NOT omit edge cases or security-related failure paths.
- Must define system reactions deterministically (no vague terms like "handle appropriately").
- Must treat authentication as a security-critical subsystem.
- Must include auditability considerations for security events.
- Must strictly specify behavior for the following mandatory edge cases:
  1. User enters incorrect password more than 5 consecutive times → account lock policy must be triggered.
  2. JWT token expires during an active session → system must define re-authentication or token refresh behavior.
  3. User account is in "Inactive/Locked" state but attempts login → system must deny access and log security event.

OUTPUT FORMAT:
1. Overview
2. Actors
3. Preconditions
4. Functional Requirements (numbered FR-01, FR-02,...)
5. Authentication Flow (Step-by-step main flow)
6. Exception Handling Scenarios (mandatory section with 3 edge cases explicitly detailed)
7. Security & Audit Logging Requirements
8. Response Codes Mapping (HTTP status codes aligned with scenarios)
```

---

## 2. Functional Requirements (AI-generated output)

```text
1. Overview
The Login / Authentication Module of Shop AI provides secure user authentication using JWT-based stateless sessions combined with RBAC authorization. The system ensures only verified and authorized users can access protected resources.

2. Actors
- End User (Customer / Internal Staff)
- Authentication Service
- Token Service (JWT Handler)
- Authorization Service (RBAC Engine)

3. Preconditions
- User account must exist in the system.
- User must have a defined role assigned (e.g., ADMIN, STAFF, USER).
- System must have access to identity store (User DB).
- JWT signing key must be configured and active.

4. Functional Requirements

FR-01: The system shall allow users to authenticate using username and password.
FR-02: The system shall validate credentials against the persisted user store.
FR-03: The system shall generate a signed JWT token upon successful authentication.
FR-04: The JWT token shall include user identity, roles, issue time, and expiration time.
FR-05: The system shall enforce RBAC rules on all protected endpoints using JWT claims.
FR-06: The system shall reject all requests with missing, invalid, or tampered JWT tokens.
FR-07: The system shall track failed login attempts per user.
FR-08: The system shall lock user accounts after more than 5 consecutive failed login attempts.
FR-09: The system shall provide token validation for each incoming request.
FR-10: The system shall support token expiration enforcement and rejection of expired tokens.

5. Authentication Flow (Main Flow)
Step 1: User submits username and password to /api/auth/login.
Step 2: System validates whether the account exists.
Step 3: System checks if account is Active.
Step 4: System verifies password hash.
Step 5: If valid, system resets failed login counter.
Step 6: System generates JWT containing userId, roles, exp, iat.
Step 7: System returns JWT to client.
Step 8: Client uses JWT in Authorization header for subsequent requests.
Step 9: System validates JWT and enforces RBAC on each request.

6. Exception Handling Scenarios

EX-01: Incorrect Password > 5 Attempts
- System shall increment failed login counter per attempt.
- When counter exceeds 5, system shall lock the account automatically.
- System shall return HTTP 423 Locked.
- System shall log SECURITY_EVENT: ACCOUNT_LOCKED_DUE_TO_FAILED_ATTEMPTS.

EX-02: JWT Token Expired During Active Session
- System shall detect token expiration on each request validation.
- System shall reject request with HTTP 401 Unauthorized.
- System shall return error code TOKEN_EXPIRED.
- System shall require client to re-authenticate or use refresh token flow (if enabled).
- System shall log SECURITY_EVENT: EXPIRED_TOKEN_ACCESS_ATTEMPT.

EX-03: Inactive/Locked Account Attempts Login
- System shall validate account status before password verification.
- If account status != ACTIVE, system shall reject login.
- System shall return HTTP 403 Forbidden.
- System shall not reveal whether password is correct or incorrect.
- System shall log SECURITY_EVENT: LOGIN_ATTEMPT_ON_INACTIVE_ACCOUNT.

7. Security & Audit Logging Requirements
- All authentication attempts must be logged.
- Failed login attempts must include timestamp, IP, username.
- Account lock events must be persisted in audit log store.
- Token validation failures must be logged with reason (expired, tampered, missing).
- Security logs must be immutable and queryable for forensic analysis.

8. Response Codes Mapping
- 200 OK: Successful authentication
- 400 Bad Request: Invalid input format
- 401 Unauthorized: Invalid credentials or expired token
- 403 Forbidden: Account inactive or insufficient role permissions
- 423 Locked: Account locked due to failed login attempts
- 500 Internal Server Error: Unexpected system failure
```