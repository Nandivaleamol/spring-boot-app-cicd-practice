---
name: spring-app-api
description: Review REST APIs in Java Spring Boot applications for correctness, validation, error handling, security, design, and test coverage. Use when asked to review, audit, or inspect Spring Boot APIs.
---

# Spring Boot API Review

Review the application's REST APIs and report actionable findings. This skill is for analysis and review; do not modify files unless the user explicitly asks for fixes.

## Review workflow

1. Find every API endpoint by locating Spring MVC mappings such as `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, and `@DeleteMapping`.
2. Read each endpoint and trace relevant request handling into services, validation, exception handling, security configuration, and tests. Inspect project conventions and dependency versions before recommending changes.
3. Check each API for:
   - RESTful route design, HTTP method semantics, and consistent path conventions.
   - Correct success and error status codes, response bodies, and `ResponseEntity` usage.
   - Validation of path, query, header, and request-body inputs; handling of malformed or unsupported requests.
   - Null handling, boundary cases, and predictable exception mapping without leaking internal details.
   - Authentication, authorization, unsafe data exposure, and other relevant security risks.
   - Consistent response and error formats across endpoints.
   - Appropriate separation of controller and service responsibilities.
   - Tests covering successful requests, invalid inputs, error cases, and relevant access controls.
   - Compatibility with the project's Spring Boot and Java versions and established code patterns.
4. Confirm each potential issue against the code and cite the narrowest useful file path and line range. Do not report style preferences or hypothetical risks as defects; explain uncertainty or missing context where relevant.
5. Prioritize verified findings by severity: Critical, High, Medium, or Low. Give each finding its impact, a minimal recommended fix, and relevant test cases.

## Response format

Start with a concise overall assessment. List findings in severity order, each with:

- **Severity**
- **Location** (`path/to/File.java:line` or a short line range)
- **Problem** and why it matters
- **Recommended fix**
- **Suggested tests**

If no actionable issues are found, say so explicitly and note material test coverage gaps separately. Do not claim that the APIs are fully secure or correct based only on a limited inspection.
