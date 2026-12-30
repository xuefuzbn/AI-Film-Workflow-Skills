---
name: film-production
description: Check shot IDs, references, timed prompts, batches, versions, and costs before filming or generating footage. Identify duplicate work and the scope of retakes.
---

# Plan production and generation costs

Start from the existing shot list. Distinguish script scenes, editorial shots, source clips, submitted jobs, and output versions. Preserve one-to-many and many-to-one mappings. Keep existing IDs and suffix inserted shots to avoid renumbering later shots.

## Offline checks

1. Log job ID and version, shots covered, inputs and their purpose, model or equipment, specifications, duration, take count, destination, and status. Check that references open, usage is permitted, and character state and aspect ratio match. Distinguish first frames, last frames, and subject references. Check supported combinations in the target tool.
2. Each timed prompt starts at zero, has contiguous intervals, and ends at the clip duration. Count concurrent audio once. Record source duration including editing handles separately from intended screen time.
3. Check shot coverage by ID. When a grouped take covers several shots, keep their standalone alternatives outside that budget. Check existing receipts for matching inputs, parameters, and versions. List filename collisions, missing assets, and unsupported settings separately. Continue checking unaffected work.
4. Estimate from known billing units, rounding rules, take counts, and rates. Separate upgrades, alternatives, and retries. Mark unknown rates as pending. Record authorized limits and actual spend separately.

For example, job A covers two shots in one six-second take with two variants. Job B has one four-second take. Billing per generated second gives 16 seconds. Independent alternatives for A are separate. Screen time depends on selections and edits.

Report ready items, blockers, cost assumptions, and actions awaiting authorization. Give changed work a new version, retain previous footage, and check both joins. Offline checks never upload assets or start generation.
