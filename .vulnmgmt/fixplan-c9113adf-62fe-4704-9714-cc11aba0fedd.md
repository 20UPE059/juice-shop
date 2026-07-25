# VMS Fix Plan
generated_at: 2026-07-25T12:20:36.520708515Z
plan_id: c9113adf-62fe-4704-9714-cc11aba0fedd
finding_id: fbd8db39-d62a-4dac-8ae8-70e5b82cd534
fix_type: CODE_PATCH
summary: Apply code patch for javascript.lang.security.audit.unknown-value-with-script-tag.unknown-value-with-script-tag using method-level evidence near unknown location (1 candidate target).
package: videoHandler.ts
installed_version: unknown
target_version: 

## Targets
- file: /app/workspace/repos/juice-shop/routes/videoHandler.ts line: 71 method: scanner-reported-location reason: Cannot determine what 'subs' is and it is used with a '<script>' tag. This could be susceptible to cross-site scripti...

## Recommendation

