# Changes to Windows-2025-CIS-Audit

## CIS Benchmark 1.0.0
## December 2026 - QA fixes

- section 17 read from auditpol /backup by subcategory GUID, works on non-English hosts
- 2.2.19, 2.2.33 and 2.2.38 assert the exact membership for the discovered feature state
- 18.4.1 asserted on domain members only
- win_skip_for_test controls reported as skipped
- 18.9.4.2 title fixed
- .gitignore: Windows 2025 snapshot name, secrets and key files
- run_audit.ps1 example names Windows Server 2025
- README: skipped controls and feature-dependent user rights

## Based on CIS Benchmark v1.0.0
## October 2026

- 2.2.31 skipped on IIS and ADFS hosts unless win25cis_apply_generate_security_audits_on_iis_adfs is set
- 2.3.5.2 asserts VulnerableChannelAllowList is absent
- 18.4.4 asserts the Wow6432Node EnableCertPaddingCheck value
- 2.3.7.6, 2.3.7.8, 2.3.9.5, 18.4.1, 18.6.21.2 and 18.9.28.4 asserted on standalone servers, helps compliance scanning

## Based on CIS Benchmark v1.0.0
## September 2026 - stand-alone servers

- spec folders for sections 1, 5, 9 and 19 split by subsection, .x suffix dropped
- 18 MS only controls asserted on any server that is not a domain controller
- 2.3.6.x asserted on domain controllers
- 2.2.31 asserts LOCAL SERVICE, NETWORK SERVICE and RESTRICTED SERVICES\PrintSpoolerService, matching the role
- README: stand-alone server scope
- README: NGWS switch, 2.2.31 asserts the v2.1.0 value
- 18.9.19.7 asserts DisableBkGndGroupPolicy absent from Policies\System
- 18.9.26.2 asserts RunAsPPL under the policy key

## September 2026 - NIST and domain members

- NIST800-53R5 added to meta, taken from the role's NIST tags
  - The benchmark JSON carries GRID references only
  - 19.5.1.1 has no NIST tag, so no field
- 2.3.11.6 asserted on standalone hosts only
- Section 1 account policy and 2.3.11.6 reported as skipped on a domain joined host, with the reason in meta.skip_reason
- README covers 2.3.11.6 on domain members
- Spec folders follow the role's new task files
  - section01, section05, section09, section19 replaced by section_1.1.x, section_1.2.x, section_5.x, section_9.x, section_19.x
- Initial release - beta, pending feedback. Please raise an issue or reach us on
  Discord with anything it gets wrong, reports unexpectedly, or misses
