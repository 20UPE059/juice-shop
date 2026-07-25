# VMS Fix Plan
generated_at: 2026-07-25T13:12:06.329786532Z
plan_id: cadab8e2-c4d1-46e6-aaef-bb65ff50fab9
finding_id: dc82e2e4-010d-413d-8ef6-67043540c066
fix_type: CODE_PATCH
summary: Apply code patch for generic.html-templates.security.unquoted-attribute-var.unquoted-attribute-var using method-level evidence near ./workspace/repos/juice-shop/server.ts:163 (hbs) (1 candidate target).
package: dataErasureForm.hbs
installed_version: unknown
target_version: 

## Targets
- file: ./workspace/repos/juice-shop/server.ts line: 163 method: hbs reason: Symbol matched vulnerability signature

## Recommendation
Code-level remediation recommended. Start with ./workspace/repos/juice-shop/server.ts:163 around method hbs.
