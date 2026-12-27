# DACI · Academic Credential Registry

Can a degree certificate match the original PDF and still be revoked? **Yes.** DACI shows the issuer’s current decision separately from the file comparison. An employer can check both without requesting access to the university’s student database.

[Run the demo](#run-the-demo) · [Issue and revoke](docs/DEMO.md#issue-and-revoke-through-metamask) · [Test results](docs/TESTING.md) · [Sepolia guide](docs/TESTNET.md)

![DACI home page with the credential registry and verification controls](docs/portal.png)

## Three portals, one registry

| Portal | What you can do |
| --- | --- |
| University | Review graduation requirements, confirm graduation, issue a credential and revoke it from the issuer wallet. |
| Student | Check academic progress and control whether employers can look up a student ID or see graduation status. |
| Employer | Look up a credential, check its status and optionally compare a PDF with the registered fingerprint. |

## Run the demo

Install **Python 3.12** and **Node.js 24**. From the repository root, open two PowerShell terminals. The sample verification works without a browser wallet.

**Terminal 1** · Install dependencies, rebuild the contract and keep the local chain running.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
npm.cmd ci
npm.cmd run compile
npm.cmd run chain
```

**Terminal 2** · Seed the fictional records and start Flask.

```powershell
.\.venv\Scripts\python.exe manage.py init --demo
.\.venv\Scripts\python.exe manage.py serve
```

On Linux or macOS, use `python3.12`, `.venv/bin/python` and `npm` in place of the Windows commands. Keep the generated demo logins local.

Open [the Employer portal](http://127.0.0.1:5000/) and select **Employer → Use a fictional sample ID**. Try the following checks with the same ID before changing the registry.

| PDF | Expected credential status | Expected file result |
| --- | --- | --- |
| [Amina’s original](samples/amina-rahman.pdf) | Valid | Matches |
| [Noor’s document](samples/noor-aziz.pdf) | Valid | Does not match |

To issue and revoke Noor’s credential, follow the [MetaMask walkthrough](docs/DEMO.md). Stopping Hardhat clears its local chain. Read [restart and recovery](docs/DEMO.md#restart-and-recovery) before resetting any saved state.

## Architecture

```mermaid
flowchart TD
    U[University] --> A[Flask application]
    S[Student] --> A
    E[Employer] --> A
    A --> D[SQLite records and local PDFs]
    A -->|Read via Web3.py| R[Solidity registry]
    U -->|Sign issue or revoke| W[MetaMask]
    W --> R
```

- **On-chain** · The contract associates a credential UUID with a SHA-256 digest, issuer wallet, status and timestamps. Only the deploying wallet can issue or revoke.
- **Off-chain** · The university keeps original PDFs, student records and disclosure choices locally. Even a small change to the PDF bytes changes its fingerprint.
- **Trust boundary** · A match confirms the file corresponds to the registered digest. A verifier still needs to trust the university’s wallet and contract address.

## Explore the source

| Path | Responsibility |
| --- | --- |
| [CredentialRegistry.sol](contracts/CredentialRegistry.sol) | Issuer permissions, credential state and events |
| [daci/ledger.py](daci/ledger.py) | Document fingerprints and blockchain interaction |
| [daci/records.py](daci/records.py) | Local records and academic progress |
| [daci/templates](daci/templates) · [daci/static](daci/static) | Portal layouts and browser interactions |
| [config/graduation.json](config/graduation.json) | Illustrative graduation criteria |
| [manage.py](manage.py) | Deployment, demo initialization and server commands |

## Verify the build

After installing dependencies, run the integration suite against a disposable Hardhat chain. The browser lab runs separately and prints its local URL.

```powershell
.\.venv\Scripts\python.exe tests\check.py
.\.venv\Scripts\python.exe tests\ui_lab.py
```

See the [individual assertions](docs/test-results.json) for expected and observed results.

## Scope

This single-university coursework prototype uses fictional records and illustrative academic rules. Use test wallets only. Keep real records, wallet secrets, local databases and private RPC endpoints out of Git. No public deployment is claimed.
