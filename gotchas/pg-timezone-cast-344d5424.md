---
type: gotcha
uuid: aad27a17-0a43-411a-839f-800c6b76b00f
path: pg-timezone-cast-344d5424
status: active
confidence: high
title: PG timezone cast drops offsets
tags: []
lastConfirmed: 2026-07-12T14:05:00.000Z
firstSeen: 2026-06-01T00:00:00.000Z
createdAt: 2026-08-10T00:56:53.001Z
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
Blocked on [the Postgres decision](../decisions/use-postgres-344d5424.md).
