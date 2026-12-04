+++
title = "HTTPS key exchange is post-quantum: rustls on aws-lc-rs, X25519MLKEM768 offered first, ring gone"
created = 1796349924
updated = 1796349925
claimant = "Kestrel-brazen"
root_commit = "5969984c7c332086256b0e88bf4c438431e9946f"
+++
Owner decision 2026-12-03: accept aws-lc-sys (C build) for post-quantum key exchange. ring has no PQ group in any rustls version. Swap ureq to rustls-no-provider + an explicit aws-lc-rs CryptoProvider (never the process default: brazen is embedded in yog). Prove with handshakes against an X25519MLKEM768-only and an X25519-only local server; refresh the committed ClientHello capture; amend every doc that says ring.