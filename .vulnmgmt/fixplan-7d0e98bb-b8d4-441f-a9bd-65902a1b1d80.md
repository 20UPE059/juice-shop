# VMS Fix Plan
generated_at: 2026-07-25T12:19:32.488719550Z
plan_id: 7d0e98bb-b8d4-441f-a9bd-65902a1b1d80
finding_id: 2e6d03b4-5caf-47ca-87e7-68864dbb5d55
fix_type: CODE_PATCH
summary: Apply code patch for javascript.jsonwebtoken.security.jwt-hardcode.hardcoded-jwt-secret using method-level evidence near unknown location (1 candidate target).
package: insecurity.ts
installed_version: unknown
target_version: 

## Targets
- file: /app/workspace/repos/juice-shop/lib/insecurity.ts line: 54 method: scanner-reported-location reason: A hard-coded credential was detected. It is not recommended to store credentials in source-code, as this risks secret...

## Recommendation

