# SWI-HANDSHAKE-SCOREBOARD

Structured Workflow Intelligence (SWI).

## Purpose

Reconciles handshake stages and displays evidence-backed readiness.

## Initial component scope

Stage model; evidence references; score calculation; mismatch reporting; readiness projection.

## Authority boundary

MATCH != PERMIT != EXECUTE. Scores are diagnostic, never authorization.

## System-wide invariants

- DATA != EVIDENCE != ADMISSION != AUTHORIZATION != ACTION.
- UNKNOWN != FALSE.
- MATCH != PERMIT != EXECUTE.
- TESTED != PROVEN.
- PROVEN != SEALED.
- SEALED != PRODUCTION_AUTHORIZED.
- CI_GREEN != SWI_AUTHORIZED.

## SWI governance roles

- JOE: human verification and authority decisions.
- ALITA: execution preconditions and integrity safeguards.
- KERNEL: controlled state transitions.
- CEK: evidence reconciliation only.
- Commonsense: lessons and memory, without authority.
- Firefly: alerts only.

## Current assurance posture

PROVEN=NOT_ESTABLISHED
SEALED=NO
PRODUCTION_AUTHORIZED=NO
LIVE_SIM_OPERATION=NOT_AUTHORIZED

This repository foundation is documentation, not a completed implementation or production release.
