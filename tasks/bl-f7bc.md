+++
title = "The lockfile moves past serde_json's advisories (RUSTSEC-2026-0649, -0650, -0659): cargo audit holds release PR #25 (v0.0.27)"
created = 1798781438
updated = 1798781438
claimant = "Bagpipes"
priority = 3
root_commit = "5969984c7c332086256b0e88bf4c438431e9946f"
+++
cargo audit on the v0.0.27 release PR fails: serde_json 1.0.150, 'Upgrade to >=1.0.157 (patched)'. Lockfile only: cargo update -p serde_json. Held since 2026-12-09, so the readable-thinking fix (bl-b48e) never shipped.