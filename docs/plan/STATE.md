# Project State (orchestrator-owned)

Phase: **0: Foundation**, not started. Next action: run `planner` for Phase 0 cards.

## Pending owner confirmation
- Open-source replacements: Valkey (for Redis), Keycloak (login), HAPI FHIR (test server), python-hl7 (HL7 tests),
  OpenBao (keys, post-MVP), Wazuh or Grafana+Loki (monitoring, post-MVP), GlitchTip (errors, post-MVP).

## Gate G0
- [ ] `make check` green on scaffold
- [ ] contracts tagged `contracts-v1.1`
- [ ] fixtures + PT pack valid
- [ ] ASR and LLM (writer + judge) choices recorded below
- [ ] Phase 1 cards written and approved

## Gate G1
- [ ] all P1 cards `done`, reviewer PASS, acceptance re-run on main
- [ ] no unapproved contract changes

## Gate G2 (ship)
- [ ] `make e2e`, `make test M=security`, `make eval` green
- [ ] clean-clone demo works; reviewer PASS on full diff since G1

## Cards
| Card | Status | Branch | Verified |
|---|---|---|---|

## Decisions
| Date | Decision |
|---|---|

## Open CCRs
None.
