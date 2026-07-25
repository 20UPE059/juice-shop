# VMS Fix Plan
generated_at: 2026-07-25T12:31:26.682811876Z
plan_id: 5119d3ec-9f4b-4f5c-ba55-bfe1df3e12ec
finding_id: 6be841b8-aa85-41ab-a574-e750348b9f14
fix_type: CODE_PATCH
summary: Apply code patch for generic.html-templates.security.unquoted-attribute-var.unquoted-attribute-var using method-level evidence near ./workspace/repos/juice-shop/server.ts:163 (hbs) (1 candidate target).
package: dataErasureForm.hbs
installed_version: unknown
target_version: 

## Targets
- file: ./workspace/repos/juice-shop/server.ts line: 163 method: hbs reason: Symbol matched vulnerability signature

## Recommendation
Code-level remediation recommended. Start with ./workspace/repos/juice-shop/server.ts:163 around method hbs.
