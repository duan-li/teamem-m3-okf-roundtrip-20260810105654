---
type: decision
uuid: e0ccdf90-464b-49c0-b926-984f957d8bc5
path: use-postgres-344d5424
status: active
confidence: high
title: Use Postgres
tags: []
lastConfirmed: 2026-07-10T09:30:00.000Z
firstSeen: 2026-06-01T00:00:00.000Z
createdAt: 2026-08-10T00:56:52.993Z
schemaVersion: 1
supersedes: null
aliases: []
contributors: []
evidence:
  - kind: repo_file
    repo: teamem-ai/teamem
    commitSha: abc1234
    path: src/index.ts
    at: 2026-06-01T00:00:00.000Z
---
We decided in [ADR-7](../decisions/use-postgres-344d5424.md). After this we hit [a timezone gotcha](../gotchas/pg-timezone-cast-344d5424.md) and a link to nothing (teamem://concept/dc38869b-9997-41d3-a036-529d5263b577).
