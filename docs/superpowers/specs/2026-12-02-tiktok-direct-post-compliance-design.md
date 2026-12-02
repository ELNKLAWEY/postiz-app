# TikTok Direct Post compliance + token encryption (tas7e7 fork)

## Why
social.tas7e7.com runs Postiz v2.26.1. TikTok's app review checks the Content Posting API
UX guidelines; the stock TikTok settings screen breaks several of them, so the audit would
likely be rejected. Tokens are also stored plain.

## Goals
1. The TikTok settings screen follows the Direct Post UX guidelines:
   - show the creator's avatar + nickname from `creator_info/query`;
   - privacy options come from `creator_info.privacy_level_options`, **no default**;
   - Comment / Duet / Stitch start **unchecked**, and are disabled (and forced off) when
     `comment_disabled` / `duet_disabled` / `stitch_disabled` is true;
   - "By posting, you agree to TikTok's Music Usage Confirmation" is always shown
     (+ Branded Content Policy when Branded content is on);
   - Branded content cannot be "Only me" (TikTok rule).
2. Channel tokens are encrypted at rest.

## Non-goals
Paid subscriptions, other providers, Instagram, any redesign.

## Approaches (picked: A)
- **A. Public fork `ELNKLAWEY/postiz-app`, branch `tas7e7` from tag v2.26.1; GitHub Actions
  builds amd64 only → `ghcr.io/elnklawey/postiz-app:tas7e7`; the server pulls it.** No load on
  the production box; AGPL source offer satisfied by the public fork.
- B. Build on the server: ~1 h of CPU/RAM next to api.tas7e7.com.
- C. Build on the Mac under amd64 emulation: very slow.

## Design
- Backend `tiktok.provider.ts`: one `@DashboardFunction() creatorInfo(token)` that calls
  `creator_info/query` and returns its `data` (reuses the existing `/integrations/function`
  bridge, like Discord/Pinterest). `maxVideoLength` reuses it.
- Frontend `tiktok.provider.tsx`: `useCustomProviderFunction().get('creatorInfo')` on mount;
  header with avatar + nickname; privacy `<Select>` built from the returned options with an
  empty "Select" first and no registered default; interaction checkboxes default `false`,
  disabled + set false when TikTok says so; the Music Usage line always visible.
  If creator_info fails, show the error and keep privacy empty (DTO `@IsIn` already blocks save).
- Encryption: config only — upstream already has it. `ENCRYPTION_PROVIDER=local`,
  `ENCRYPTION_KEY` (32 random bytes, base64) in `/opt/postiz/.env`; existing tokens are
  encrypted by upstream's `encryptTokensWorkflow`.
- CI: `.github/workflows/tas7e7-image.yml`, on push to `tas7e7`, one amd64 build of
  `Dockerfile.dev`.
- Deploy: compose `image:` → the fork image; `docker compose pull && up -d`.

## Left to the builder
Exact labels/wording (reuse existing i18n keys where they exist), test placement.
