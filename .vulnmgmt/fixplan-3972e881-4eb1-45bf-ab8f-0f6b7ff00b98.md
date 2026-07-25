# VMS Fix Plan
generated_at: 2026-07-25T12:19:45.955429434Z
plan_id: 3972e881-4eb1-45bf-ab8f-0f6b7ff00b98
finding_id: 8a8465fd-87fd-4833-b76a-cb706d19a47f
fix_type: CODE_PATCH
summary: Apply code patch for javascript.lang.security.audit.unknown-value-with-script-tag.unknown-value-with-script-tag using method-level evidence near unknown location (1 candidate target).
package: videoHandler.ts
installed_version: unknown
target_version: 

## Targets
- file: /app/workspace/repos/juice-shop/routes/videoHandler.ts line: 57 method: scanner-reported-location reason: Cannot determine what 'subs' is and it is used with a '<script>' tag. This could be susceptible to cross-site scripti...

## Recommendation

