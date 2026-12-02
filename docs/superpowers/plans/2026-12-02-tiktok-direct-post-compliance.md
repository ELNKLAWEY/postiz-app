# TikTok Direct Post compliance Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** TikTok settings screen that passes TikTok's Direct Post UX review, plus encrypted tokens, shipped as our own image.
**Architecture:** One `@DashboardFunction` on the TikTok provider exposes `creator_info`; the existing `/integrations/function` bridge feeds it to the screen. Encryption is upstream config. CI builds one amd64 image.
**Tech Stack:** NestJS, Next.js/React, react-hook-form, GitHub Actions, Docker.
**Spec:** `docs/superpowers/specs/2026-12-02-tiktok-direct-post-compliance-design.md`

## Global Constraints
- Branch `tas7e7` from tag v2.26.1; image `ghcr.io/elnklawey/postiz-app:tas7e7`, linux/amd64 only.
- No new dependencies. Reuse `useCustomProviderFunction`, `Select`, `Checkbox`, existing i18n keys.
- Upstream has no unit-test suite (no *.spec.ts, no jest config): verification = `tsc --noEmit` on the touched projects, the CI build, and a manual run on social.tas7e7.com.

## Review Focus
- creator_info fails (expired token / network): privacy stays empty, error shown, save blocked by DTO `@IsIn`.
- TikTok returns only some privacy options (e.g. private account → no PUBLIC): only those are listed.
- Editing an existing post whose saved privacy is no longer allowed: value is cleared, user must re-pick.
- Branded content on + "Only me": the SELF_ONLY option is disabled while branded content is on.
- Interaction disabled by creator but post saved earlier with it on: forced false.

---

### Task 1: `creatorInfo` dashboard function
**Files:** Modify `libraries/nestjs-libraries/src/integrations/social/tiktok.provider.ts:422-440`
**Produces:** `creatorInfo(token: string): Promise<{creator_avatar_url; creator_nickname; creator_username; privacy_level_options: string[]; comment_disabled: boolean; duet_disabled: boolean; stitch_disabled: boolean; max_video_post_duration_sec: number}>`, decorated `@DashboardFunction()`.
- [ ] Add it (POST `creator_info/query`, return `data`); `maxVideoLength` calls it.
- [ ] `npx tsc --noEmit -p apps/backend/tsconfig.app.json` → no new errors.
- [ ] Commit `feat(tiktok): expose creator_info to the post screen`.

### Task 2: settings screen follows the UX guidelines
**Files:** Modify `apps/frontend/src/components/new-launch/providers/tiktok/tiktok.provider.tsx`
**Consumes:** `useCustomProviderFunction().get('creatorInfo')` → Task 1 shape.
- [ ] Load creator info on mount (identifier `tiktok` only); header row: avatar + nickname; loading/error line.
- [ ] Privacy `<Select>` options = `privacy_level_options` mapped to the existing label keys; register `privacy_level` with **no** default value; clear it if the current value is not in the options; disable `SELF_ONLY` while `brand_content_toggle`.
- [ ] `comment`, `duet`, `stitch` register with `value: false`; each disabled and `setValue(false)` when its `*_disabled` is true.
- [ ] Music Usage Confirmation sentence always visible in Direct Post mode; Branded Content Policy added when branded content is on.
- [ ] `npx tsc --noEmit -p apps/frontend/tsconfig.json` → no new errors.
- [ ] Commit `feat(tiktok): post settings follow the Direct Post UX guidelines`.

### Task 3: image build
**Files:** Create `.github/workflows/tas7e7-image.yml` (push to `tas7e7` + workflow_dispatch; buildx `Dockerfile.dev`, `linux/amd64`, push to ghcr with `GITHUB_TOKEN`, `packages: write`).
- [ ] Commit, push branch, run passes; package made public (server pulls without login).

### Task 4: deploy + encryption (server, no repo change)
- [ ] `/opt/postiz/.env`: `ENCRYPTION_PROVIDER=local`, `ENCRYPTION_KEY=$(openssl rand -base64 32)`; compose passes both; `image:` → our tag. Back up compose + DB dump first.
- [ ] `docker compose pull && up -d`; log shows `Encryption provider: local`; start upstream `encryptTokensWorkflow`; DB `token` values start with `enc:v1:`.
- [ ] Browser: TikTok post screen shows avatar/name, empty privacy, unchecked toggles; FB/YouTube channels still load.
- [ ] Update `store/social/tiktok-app-review.md` (gaps fixed, mention encryption at rest).
