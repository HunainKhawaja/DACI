# Verification results

The local test run used Python 3.12.16, Node.js 24, Hardhat 3.0.16 (chain 31337) and Solidity 0.8.28. Recompiling the Solidity source reproduced the packaged registry artifact byte for byte.

| Suite | Result | Evidence |
| --- | --- | --- |
| Flask and Solidity integration | 54 / 54 | [Assertions and transaction receipts](test-results.json) |
| Chromium browser lab | 42 / 42 | [Individual checks](browser-results.txt) |

The integration suite starts an isolated chain and uses fictional records. It covers access controls, eligibility, wallet and registry state, verification, revocation and persistence. The browser suite uses a simulated wallet for rejection and wrong-account flows. A real MetaMask transaction and public network deployment remain manual checks.

Run the [commands in the README](../README.md#verify-the-build) with default browser motion settings. The lab tests reduced motion separately. Forcing reduced motion throughout the suite disables three motion-dependent checks.

## Local measurements

| Operation | Observed gas |
| --- | ---: |
| Deploy | 433,191 |
| Issue | 93,464 |
| Revoke | 30,762 |

Across 25 sequential lookups the median was 73.67 ms and the 95th percentile was 176.11 ms. These times reflect this machine and local node only. They exclude public network confirmation time.
