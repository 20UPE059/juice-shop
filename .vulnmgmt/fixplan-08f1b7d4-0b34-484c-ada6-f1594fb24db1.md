# VMS Fix Plan
generated_at: 2026-07-25T11:50:11.745316153Z
plan_id: 08f1b7d4-0b34-484c-ada6-f1594fb24db1
finding_id: 325b9a63-ad0a-4c1f-8f0b-b292e4b78a88
fix_type: CODE_PATCH
summary: Apply code patch for generic.html-templates.security.unquoted-attribute-var.unquoted-attribute-var using method-level evidence near ./workspace/repos/juice-shop/server.ts:163 (hbs) (1 candidate target).
package: dataErasureForm.hbs
installed_version: unknown
target_version: 

## Targets
- file: ./workspace/repos/juice-shop/server.ts line: 163 method: hbs reason: Symbol matched vulnerability signature

## Recommendation
Code-level remediation recommended. Start with ./workspace/repos/juice-shop/server.ts:163 around method hbs.
