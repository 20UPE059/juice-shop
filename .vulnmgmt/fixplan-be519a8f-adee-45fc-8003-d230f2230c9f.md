# VMS Fix Plan
generated_at: 2026-07-25T11:54:47.355488990Z
plan_id: be519a8f-adee-45fc-8003-d230f2230c9f
finding_id: de3df816-0f0d-434b-950a-ce7aae93b6d3
fix_type: CODE_PATCH
summary: Apply code patch for generic.html-templates.security.unquoted-attribute-var.unquoted-attribute-var using method-level evidence near ./workspace/repos/juice-shop/server.ts:163 (hbs) (1 candidate target).
package: dataErasureForm.hbs
installed_version: unknown
target_version: 

## Targets
- file: ./workspace/repos/juice-shop/server.ts line: 163 method: hbs reason: Symbol matched vulnerability signature

## Recommendation
Code-level remediation recommended. Start with ./workspace/repos/juice-shop/server.ts:163 around method hbs.
