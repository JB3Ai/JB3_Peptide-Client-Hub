# Peptide Client Hub — Project Portal

A web application repository containing a client-facing project hub and document-vault workflow.

## Repository structure

- `client/` — React/Vite interface.
- `server/` and `shared/` — application services and shared modules.
- `netlify/` — deployment-related functions.
- `VAULT_SETUP.md` — existing document-vault configuration notes.

## Development

The `package.json` scripts include `dev`, `build`, `build:client`, `check` and `start`. The package specifies pnpm. Read `VAULT_SETUP.md` and `.env.example` before local setup or deployment. Commands have not been executed during this documentation update.

## Data handling

This repository is public. **Do not commit confidential client documents, credentials or personal information.** The presence of PIN-gating code is not proof of production access-control effectiveness; verify document delivery, authorization and deployment configuration before hosting sensitive material.

## Status

Client project; live availability, authentication and security have not been independently verified.
