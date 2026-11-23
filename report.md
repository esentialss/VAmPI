# Penetration Testing Report

## VAmPI

**Assessment Type:** API Penetration Test

**Target:** VAmPI

**Operating Systems:** Linux

**Assessment Status:** Completed

**Report Classification:** Technical Security Assessment - Lab Environment

# 1. Executive Summary

This report presents the results of a API penetration test conducted against the VAmPI a deliberately vulnerable training application. The assessment was performed in an authorized lab environment and focused on identifying security weaknesses that could lead to unauthorized access and privilege escalation.

**Overall Result**

The target was fully compromised. Both user-level and admin-level access were successfully obtained by multiple vulnerabilities.

**Key Findings**

During the assessment, several critical and medium-risk issues were identified:

* JWT bypass via weak signing key, allowing to access admin account. | **Critical**

* Mass assignment (admin: true) allowing to create account with admin privileges. | **Critical**

* Unauthenticated access allowing retrevie every user data without authentication | **Critical**

* Full DB dump using SQL injection | **Critical**

* Unauthorized password/email change which lead to account takeover | **Critical**

* /_debug endpoint returning all of every user data in plaintext without authentication | **Critical**

* User enumeration | **Medium**

* Missing rate limiting | **Medium**

**Bussines Impact**

An attacker with network access could achieve account with admin privileges, by JWT bypass or by adding admin: true while registering account, read all data of every user without authentication, dump all DB with SQL injection vulnerability, change password or email of other users.

**Priority Recommendations**

1. **JWT bypass via weak signing key** - Replace the weak JWT secret wit a strong, randomly generated key stored in a secret manager, and rotate it immediately to invalidate all forged tokens.

2. **Mass assignment (admin: true)** - Implement an allowlist of accepted fields on registration and profile update endpoints, so privilege fields like **is_admin**, **admin** and **role** are rejected and only assignable via a dedicated admin endpoint.

3. **Unauthenticated access to user data** - Enforce authentication and object-level authorization on every endpoint that returns user data, and verify that the requested resource belongs to the authenticated user. 

4. **Full DB dump via SQL injection** - Replace string-concatenated queries with parameterized statements and validate input on the **username** parameter.

5. **Unauthorized password/email change** - Require the current password and a valid authorization check before any credential or email change, and bind the action to the authenticated user's own account.

6. **/_debug endpoint exposing plaintext user data** - Remove the debug endpoint from all environments and never return sensitive fields such as password in API responses.

7. **User enumeration** - Return a single generic error message for all authentication failures (e.g., "Invalid credentials") regardless of whether the username exists.

8. **Missing rate limiting** - implement per-IP and per-account rate limiting with exponential backoff and account lockout on the login endpoint.

**Overall Security Posture**

The security level of the target is considered very low. Immediate remediation of the identified issues is strongly recommended.
