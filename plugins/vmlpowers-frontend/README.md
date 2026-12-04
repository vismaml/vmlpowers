# vmlpowers-frontend

Frontend skills for vmlpowers. This plugin holds four skills and one agent:

- `writing-frontend-code`: VML frontend coding conventions
- `designing-frontend-ui`: UI design gate
- `writing-e2e-tests`: Playwright end-to-end tests
- `evaluating-frontend-readiness`: frontend readiness evaluation
- `frontend-auditor` agent: audits frontend code against the skills

## Install

Install it alongside the core `vmlpowers` plugin from the same marketplace. The core plugin detects these skills when they appear in the skill list and works as before without them.

## Prerequisites

The external `frontend-design` plugin is recommended for the design gate's Route B. If it is not installed, the skill falls back to its built-in guidance.
