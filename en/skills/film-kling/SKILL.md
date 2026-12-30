---
name: film-kling
description: Use an existing Kling website, CLI, or connector to confirm region, model, and reference support, preview jobs, run authorized generations, or recover interrupted tasks.
---

# Check Kling jobs and recover interrupted work

This guide supplies a workflow. It includes no login component, model, or API client. Distinguish planning, checking access, submitting, retrieving, and upgrading. Without an available connection, provide an offline checklist and identify unverified details.

## Access and preview

- Confirm the account and capabilities in the requested region through the existing interface. If available, use who_am_i and tool_list for read-only checks. Otherwise inspect the account, model, and options in the UI. The user signs in on the platform. Keep credentials out of prompts and reports.
- Distinguish image and video models. Check versions, modes, duration, aspect ratio, resolution, audio, and reference limits and combinations. Verify the requested options in the active region. Explain the effect of any incompatibility and offer alternatives.
- Before uploading, check permission to use and share the assets. Preview shot ID and version, reference roles, prompt, model, settings, quantity, cost estimate, pricing basis, and spending limit. Connection checks require no uploads. Before execution, verify authorization for the specific assets, quantity, and expense.

## Submit and recover

1. Check local records and available job history for matching account, submission time, inputs, and version. For an authorized new submission, save the returned ID, status, and reported cost immediately. Keep temporary download URLs out of public documentation.
2. Query the original job by ID first. After a timeout without an ID, search by time and inputs. Avoid resubmission while status is uncertain. For active jobs, check progress only. For confirmed failures, check billing and cause before applying the authorized retry limit.
3. Retrieve the correct version to a separate file. Verify playback, duration, resolution, and audio tracks. If the link expired, look for recovery on the original job. Check authorization separately for potentially billable upgrades or regeneration and record the parent job.
4. Report which steps actually occurred, from preview and submission through completion, retrieval, and acceptance. List unresolved items. A success receipt alone cannot establish footage quality.
