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

* JWT bypass via weak signing key, allowing to access admin account.

* Mass assignment (admin: true) allowing to create account with admin privileges.

* Unauthenticated access allowing retrevie every user data without authentication

* Full DB dump using SQL injection

* Unauthorized password/email change which lead to account takeover

* /_debug endpoint returning all of every user data in plaintext without authentication

* User enumeration 

* Missing rate limiting

**Bussines Impact**

An attacker with network access could achieve account with admin privileges, by JWT bypass or by adding admin: true while registering account, read all data of every user without authentication, dump all DB with SQL injection vulnerability, change password or email of other users.

**Priority Recommendations**

1. **JWT bypass via weak signing key** - Replace the weak JWT secret wit a strong, randomly generated key stored in a secret manager, and rotate it immediately to invalidate all forged tokens.

2. **Mass assignment (admin: true)** 
