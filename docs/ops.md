# Operations Runbook: [PROJECT_NAME]

**Project:** [PROJECT_NAME] — [PROJECT_TAGLINE]
**Date:** [DATE]
**Version:** 1.0
**Owner:** [TEAM_NAME]
**Status:** Active
**Source of truth:** [`foundation.md`](foundation.md)
**Related:** [SAD](sad.md) · [Build](build.md) · [Security](security.md) · [Test plan](test-plan.md) · [Grounding](grounding.md)

---

> **Reality rule.** This document records which operations actually exist. If monitoring, backups, or on-call do not exist, say so. "Deployed" is not "operated". It answers the deployment-and-operations question in [`foundation.md`](foundation.md) §14.
>
> **Scope split.** [`build.md`](build.md) holds setup, commands, and the non-production hosted environment. This file holds production operations, monitoring, recovery, and incidents.

---

## 1. Environments

| Environment | Exists? | Purpose | Location (no secrets) | Data | Deploy method | Owner |
|---|:---:|---|---|---|---|---|
| Local | ✅ | Development | Developer machine | Seeded | [COMMAND] | Each developer |
| [HOSTED_NON_PROD] | [✅ / ⬜] | [PURPOSE] | [LOCATION] | [DATA] | [METHOD] | [OWNER] |
| Production | [⬜ Does not exist / ✅] | [PURPOSE] | [LOCATION] | [DATA] | [METHOD] | [OWNER] |

Never call a non-production environment "live" or "in production". Non-production state: [`build.md`](build.md) §13.

## 2. Deployment

| Item | Value |
|---|---|
| Pipeline | [CI/CD tool and config path / Manual / TBD] |
| Approval | [WHO] |
| Pre-deploy | `[RELEASE_CHECK_COMMAND]`; [`test-plan.md`](test-plan.md) §5 |
| Migration order | [BEFORE or AFTER code] |
| Steps | 1. [STEP] 2. [STEP] |
| Post-deploy check | [SMOKE_TESTS] |

## 3. Rollback

| Layer | Method | Tested | Data impact |
|---|---|:---:|---|
| Application | [METHOD] | [Y/N, date] | [IMPACT] |
| Database migration | [FORWARD-FIX / REVERSE / RESTORE] | [Y/N] | [IMPACT] |
| Configuration | [METHOD] | [Y/N] | [IMPACT] |

An untested rollback is **Unproven**.

## 4. Monitoring and Alerting

**Current state:** [e.g., none. Observability is console output plus manual inspection.]

| Signal | Source | Threshold | Alert to | Status |
|---|---|---|---|---|
| Availability | [SOURCE] | **TBD** ([`sad.md`](sad.md) §4.1) | [CHANNEL] | ⬜ |
| Error rate | [SOURCE] | **TBD** | [CHANNEL] | ⬜ |
| Latency | [SOURCE] | **TBD** | [CHANNEL] | ⬜ |
| Background jobs | [SOURCE] | **TBD** | [CHANNEL] | ⬜ |

Set no threshold without an agreed SLO.

## 5. Backup and Recovery

| Data store | Method | Frequency | Retention | Last restore test | RPO | RTO |
|---|---|---|---|---|---|---|
| [STORE] | [METHOD or None] | TBD | TBD | [DATE or Never] | **TBD** | **TBD** |

Restore steps: 1. [STEP] 2. [STEP]. Recovery is **Unproven** until a restore has run.

## 6. Configuration and Secrets Operations

Config lives in [LOCATION]. Secrets live in [SECRET_STORE] ([`security.md`](security.md) §6). Rotation: [STEPS or TBD]. Production change approval: [WHO or TBD].

## 7. Incident Response

| Severity | Definition | Response target | Paged |
|---|---|---|---|
| SEV-1 | [e.g., data loss, breach, total outage] | **TBD** | [ROLE] |
| SEV-2 | [DEFINITION] | **TBD** | [ROLE] |
| SEV-3 | [DEFINITION] | **TBD** | [ROLE] |

Roles: incident lead [WHO or TBD]; communications [WHO or TBD]; technical lead [WHO or TBD].

1. Declare. Assign severity and a lead.
2. Contain: disable the feature, revoke credentials, block traffic.
3. Tell [AUDIENCE] through [CHANNEL].
4. Fix or roll back (§3).
5. Verify recovery with [CHECKS].
6. Review after the incident; log it in §8.

## 8. Runbook Entries and Incident Log

| ID | Symptom | Verified cause | Diagnosis | Fix | Escalate to |
|---|---|---|---|---|---|
| RB-01 | [SYMPTOM] | [CAUSE] | `[COMMAND]` | [STEPS] | [ROLE] |

| Date | Incident | Severity | Root cause | Actions | Status |
|---|---|---|---|---|---|
| [DATE] | [SUMMARY] | [SEV] | [CAUSE] | [ACTIONS] | ⚠️ Open / ✅ Resolved |

Add a runbook entry for any incident that took more than one person to diagnose.

## 9. Production-Readiness Checklist

Each row is ⬜ until evidence exists. Capacity and cost stay unmeasured until real load is observed.

| Capability | Status | Evidence |
|---|:---:|---|
| Monitoring and alerting | ⬜ | — |
| Tested backup restore | ⬜ | — |
| Tested rollback | ⬜ | — |
| Incident ownership assigned | ⬜ | — |
| Security reviews done ([`security.md`](security.md) §9) | ⬜ | — |
| Load and capacity characterized | ⬜ | — |
| Legal and privacy review done | ⬜ | — |
| Release check passes | ⬜ | — |

---

## Self-Check

- [ ] Non-existent operations are stated as non-existent
- [ ] No SLO, RPO, RTO, or threshold is invented
- [ ] Every ✅ names its evidence
- [ ] Restore and rollback marked Unproven until exercised
- [ ] No secret appears
