# Postfiatd ledger invariant-check failure-mode assessment

Pinned upstream: postfiatorg/postfiatd `0085a1ff885d6a446369cf73a4430f75af22be55`. All file:line citations are at this commit, verified in a local checkout of the pinned commit.

Labels: [source-derived] = read directly from pinned source; [modelled] = deterministic harness model of that source, not a live node run; [unsupported] = not established by this pack.

## Source inventory [source-derived]
- Checker interface: `src/xrpld/app/tx/detail/InvariantCheck.h#L50-L87` visitEntry per modified ledger entry, finalize(tx, tec, fee, view) after all entries.
- Enabled checker set (24): `InvariantCheck.h#L930-L954` tuple — TransactionFeeCheck, AccountRootsNotDeleted, AccountRootsDeletedClean, LedgerEntryTypesMatch, XRPBalanceChecks, XRPNotCreated, NoXRPTrustLines, NoDeepFreezeTrustLinesWithoutFreeze, TransfersNotFrozen, NoBadOffers, NoZeroEscrow, ValidNewAccountRoot, ValidNFTokenPage, NFTokenCountTracking, ValidClawback, ValidMPTIssuance, ValidPermissionedDomain, ValidPermissionedDEX, ValidAMM, NoModifiedUnmodifiableFields, ValidPseudoAccounts, ValidLoanBroker, ValidLoan, ValidVault.
- TransactionFeeCheck `InvariantCheck.h#L90-L96`: never charge negative fee or more than specified; charging less allowed.
- XRPNotCreated `InvariantCheck.h#L118-L128`: transaction must not create XRP, only destroy the fee (account roots, payment channels, escrows summed).
- AccountRootsNotDeleted `InvariantCheck.h#L148-L152`; AccountRootsDeletedClean `InvariantCheck.h#L178-L182` (deleted account must leave no objects — account-deletion interaction).
- XRPBalanceChecks `InvariantCheck.h#L212-L216`: balance between 0 and INITIAL_XRP inclusive.
- LedgerEntryTypesMatch `InvariantCheck.h#L236-L240`; NoXRPTrustLines `InvariantCheck.h#L263-L267`; NoBadOffers `InvariantCheck.h#L398-L402`; NoZeroEscrow `InvariantCheck.h#L422-L426`; ValidAMM general invariant `src/xrpld/app/tx/detail/InvariantCheck.cpp#L2120-L2150`.
- Runner: `src/xrpld/app/tx/detail/ApplyContext.cpp#L96-L148` — every checker visits every entry and every finalizer runs (no short-circuit, so all failures log, L115-L124); any failure or exception returns failInvariantCheck (L130-L145).
- Failure escalation: `ApplyContext.cpp#L82-L93` first failure tecINVARIANT_FAILED (fee claimable); failure again during fee-only claim escalates to tefINVARIANT_FAILED, which does not get included in a ledger.
- Apply flow: `src/xrpld/app/tx/detail/Transactor.cpp#L1374-L1404` — invariants checked after apply for tes/tec-claim results; on tecINVARIANT_FAILED context resets to claim fee only and rechecks; non-tec/non-tes result means not applied (L1400-L1402).

## Harness cases [modelled]
Deterministic model in `harness/invariant.py`, unedited output in `evidence/harness.log`, fresh-clone transcript in `evidence/transcript.txt`. 38 cases covering each of the 24 checkers pass/fail, fee bounds, XRP creation, balance bounds, deletion cleanliness, multiple simultaneous failures, fee-only escalation to tef, amendment-gated checker modelling, resource exhaustion (10k entries x 24 checkers), shrunk-manifest and manifest-tamper (full SHA-256 digests printed).

## Findings
1. **HIGH** [modelled] Invariant failure is a safety net, not a user error path: a transaction that would create XRP, corrupt balances, or leave deleted-account objects is reduced to fee-claim-only (tecINVARIANT_FAILED), and if even fee claiming fails invariants it is excluded from the ledger entirely (tefINVARIANT_FAILED). Repeated invariant failures indicate a transactor bug, not user misuse. Remediation: alert on any invariant failure in production; treat as severity-1 bug.
2. **MEDIUM** [source-derived] All 24 finalizers run without short-circuit (ApplyContext.cpp#L115-L124), so failure logs enumerate every violated invariant — good for forensics, at linear cost in entries x checkers. Remediation: keep; monitor apply latency on entry-heavy transactions.
3. **MEDIUM** [source-derived] Checker coverage is tuple-defined (InvariantCheck.h#L930-L954): a new ledger object type without a checker (or tuple entry) silently gets no invariant protection beyond generic checks. Remediation: checklist requiring invariant review for every new entry type/amendment.
4. **LOW** [modelled] Fee invariant allows charging less than specified but never more/negative, bounding fee-related accounting errors. Remediation: none.
5. **INFO** [unsupported] Which checkers internally gate on amendments, live failure rates, and exact per-checker edge semantics beyond the cited briefs are not measured here; harness models each checker as a boolean predicate.

## Claim-to-evidence index
- Checker set/interface: [source-derived] InvariantCheck.h#L50-L87, #L930-L954; case all-pass.
- Fee/XRP/balance invariants: [source-derived] InvariantCheck.h#L90-L128, #L212-L216; cases fee-negative, fee-over-specified, fee-less-than-specified-ok, xrp-created, balance-negative, balance-over-initial, balance-boundary-ok.
- Deletion invariants: [source-derived] InvariantCheck.h#L148-L182; cases account-root-deleted, deleted-with-objects, delete-clean-ok.
- Entry/trustline/offer/escrow/AMM and domain checkers: [source-derived] InvariantCheck.h class briefs cited above, InvariantCheck.cpp#L2120-L2150; one fail case per checker in harness.log.
- Failure consequences/escalation: [source-derived] ApplyContext.cpp#L82-L148, Transactor.cpp#L1374-L1404; cases multiple-failures-all-logged, fee-only-also-fails, tec-claim-then-invariant-fail.
- Amendments: [modelled] case amendment-gated-checker-modelled — Finding 5 [unsupported] for live gating.
- Resource exhaustion: [modelled] case resource-exhaustion-10k-entries.
- Manifest guards: [modelled] cases shrunk-manifest, manifest-tamper, full digests in evidence/harness.log.

## Reproduction
`git clone <repo> && cd <repo> && sha256sum -c evidence/SHA256SUMS && bash run_all.sh; echo exit=$?` — see `evidence/transcript.txt`. CI verifies the committed manifest before regeneration. Exit 0, `harness=PASS`.
