# LedgerVigil

**Trace a processor settlement from the original statement to the journal entry.** LedgerVigil lets a preparer propose a change, an independent reviewer inspect the exact postings, and an auditor verify the resulting proof offline.

[Walk through a settlement](#follow-one-settlement) · [Review the controls](#where-the-controls-live) · [Run locally](#run-locally) · [Release scope](docs/RELEASE.md)

![Synthetic settlement STL-3001 in INR. A gross receipt of 50,000 less a fee of 1,000 leaves a bank deposit of 49,000.](docs/overview/example.svg)

> **Public source snapshot · 0040_mfa_reset**
> This revision supports synthetic settlement exercises in a SANDBOX ledger. The optional QuickBooks connector reads a development sandbox. Keep provider writes, BOOKS writes and production execution disabled. Accounting remains **UNREVIEWED** and business effectiveness is **NOT ESTABLISHED**.

## Follow one settlement

A processor reports ₹50,000 collected. The bank shows ₹49,000. Where did the other ₹1,000 go?

1. Open the [payment fixture](fixtures/payments/typed-payment-matching-v1.json) and locate payment `PMT-2001`.
2. Inspect [payout STL-3001](fixtures/settlements/typed-settlement-v1.json). Its ₹1,000 processor fee explains the difference. The bank deposit must equal gross less fee.
3. Compare the expected entries below with the fixture's `settlement_postings`. Both sides total ₹50,000.

| Account | Debit | Credit |
| --- | ---: | ---: |
| Operating bank | ₹49,000 | — |
| Processor fee expense | ₹1,000 | — |
| Processor clearing | — | ₹50,000 |

The [fixture demonstration](tools/settlement_demo.py) uses a synthetic seed path. It deliberately shows missing evidence and a blocked execution preview. Repeating the same seed request returns the original result. A changed body for the same payout is refused. The [approval workflow](docs/NATIVE_APPROVAL.md) has its own permission and review checks.

## Where the controls live

| Question | Implementation | Evidence |
| --- | --- | --- |
| Who can issue sessions or verify a second factor? | [Identity issuer](docs/IDENTITY_ISSUER.md) | [MFA lifecycle](docs/MFA_LIFECYCLE.md) |
| Which evidence supports a proposed change? | [Source registry](docs/SOURCE_REGISTRY.md) | [Evidence overrides](docs/EVIDENCE_OVERRIDES.md) |
| What happens if the underlying records change? | [Revalidation](docs/SEMANTIC_REVALIDATION.md) | [Simulation tests](tests/test_simulation.py) |
| Can the preparer approve the same change? | [Independent approval](docs/NATIVE_APPROVAL.md) | [Approval tests](tests/test_native_approval.py) |
| How can an auditor check the result? | [Execution proof format](docs/NATIVE_EXECUTION_PROOF.md) | [Proof tests](tests/test_execution_proof.py) |

## Run locally

For a first inspection, the proof verifier uses the Python standard library. Run from the repository root with Python 3.14.

```sh
python3 tools/verify_execution_proof.py --help
```

With an exported proof, use a digest obtained independently from the execution receipt.

```sh
python3 tools/verify_execution_proof.py --expected-sha256 "$EXPECTED_SHA256" "$PROOF_FILE"
```

A matching proof establishes internal consistency against the supplied digest. It cannot establish whether the accounting treatment was appropriate or the source statement complete.

For the application, use **Python 3.14**, **Node 22.23.4** and **PostgreSQL 18**. Start with a fresh disposable database and synthetic records. The [reproduction guide](docs/RELEASE.md) and [CI workflow](.github/workflows/ci.yml) specify the dependency locks, setup order and required inputs. Use the [deployment guide](deploy/README.md) and [operations runbook](deploy/RUNBOOK.md) for an isolated rehearsal. Rehearse upgrades and rollback against a copy first.

## Scope and data handling

- Detection is opt-in for a separate validation session. The [QuickBooks sandbox](docs/QUICKBOOKS_SANDBOX.md) has its own authorization gate.
- This snapshot excludes refunds, voids, reversals and ledger bootstrap. HTTP import upload, webhook and change tracking, and operating alerts remain incomplete.
- Keep credentials, identity keys, company exports, recovery codes and backups outside Git. See [issuer key isolation](deploy/compose.mfa.yaml) and [restore controls](docs/RESTORE_INTERLOCK.md).
- Independent security and accounting reviews, deployment rehearsal, email delivery, hosted CI, external recovery and independently labelled evaluation require separate evidence. Historical test counts apply only to the revisions tested. Proposed policies remain **PROPOSED**.

[Ownership and third-party notices](NOTICE.md) · [Recovery drill](docs/RECOVERY_DRILL.md) · [Practical evaluation](docs/PRACTICAL_EVALUATION.md)
