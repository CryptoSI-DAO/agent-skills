# agent-skills

Canonical skill documents for CryptoSI DAO agents (crypto-literal doctrine, not marketing).

## Consumption contract

- Skills are served as **raw GitHub URLs pinned to a full commit SHA**:
  `https://github.com/CryptoSI-DAO/agent-skills/raw/<full-sha>/skills/<name>.md`
- Every skill's sha256 is recorded in `manifest.json` in the SAME commit. Consumers verify hash after fetch; mismatch = refuse to load.
- Never link a branch. Branches mutate; SHAs don't.

## Adding a skill

1. Write `skills/<name>.md`.
2. Compute `sha256sum skills/<name>.md`, put it in `manifest.json` (replacing its `PENDING` marker).
3. Commit both in one commit. The commit SHA is the pin.
