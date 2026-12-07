---
edr: 1
id: 01M9D2A4B6C8E0G2J4K6M8N0P2
slug: stay-on-the-supported-runtime-line
title: Services stay on the runtime line the vendor still patches
status: accepted
owner: team:platform
scope:
  - org: acme
valid_from: 2026-12-07
valid_to: null
review_by: 2027-06-07
supersedes: []
criticality: warning
checks: []
waivers: []
sources:
  - type: spec
    url: https://example.com/platform/runtime
tags: [runtime]
premises:
  - id: runtime-line-is-patched
    statement: The vendor still publishes security fixes for the 22 release line.
    every: 7
    probe:
      kind: prompt
      url: https://example.com/runtime/end-of-life
---

# Services stay on the runtime line the vendor still patches

## Context

The vendor publishes the end of life of a release line as a page of prose, not as a value a JSON Pointer can read.

## Decision

Services run the 22 release line until a superseding decision says otherwise. The premise records that the vendor still patches it.

## Alternatives considered

- Wait for a person to notice the announcement: the line can leave support months before anyone reads it.

## Consequences

A consumer that evaluates prompt probes rereads the page every seven days. A grounded answer that the line is no longer patched asks for review and blocks nothing.

## Verification

The premise is judged against the text of the published page, and only a quote from that page can open a review.
