# Phase 9: Posting UI

**Goal.** A signed-in user can pick videos from their Videos tab, pick channels, fill platform fields with live validation, publish or schedule, and watch the result, all in Studio.

## Scope

Screens and behaviours are specified in [ui-flows.md](../ui-flows.md). This phase builds:

0. **Navigation and naming**: one new nav item **Posting** (tabs *Accounts*, *Queue*, *History*) plus the *Videos* tab in Library (phase 4). "Publish" is avoided as a label because it already names the agent's export stage and `result.publishHeading`. i18n namespace `publishing.*` in `en.ts` and `vi.ts` (parity test).
1. **Composer** (`features/publish/Composer.tsx`): video picker (from Warehouse), channel multi-select, per-platform tabs, validation panel, Publish now / Schedule. Uses `POST /publish/posts/validate` on change (debounced) so the UI never duplicates server rules.
2. **YouTube tab**: title/description counters, tags chips, category, privacy (private default), schedule picker with explicit timezone, thumbnail upload, made-for-kids (required explicit choice), AI-content toggle with a note, notify toggle.
3. **TikTok tab**: fields driven by the live creator info response; privacy dropdown without default; toggles off by default and disabled per creator settings; commercial-content group; AI label; cover frame; unaudited banner.
3b. **Accounts banner**: when any account is `needs_reauth`, the composer and queue show "Login expired for <name>: Re-login" with the same button as the Accounts page; `needs_login` posts show a **Resume** action after Re-login.
4. **Queue and History** (`features/publish/QueuePage.tsx`): state chips, progress bars from SSE, timeline drawer from `events`, Retry/Cancel/Edit, **Open post**.
5. **TikTok confirm dialog** (`ConfirmTikTokDialog.tsx`): preview, editable title, options, Music Usage Confirmation checkbox, Confirm and post. Re-fetches creator info on open.
6. **Result-panel entry**: **Publish this video** button in `features/result/ResultPanel.tsx` (adds the render to the warehouse if needed, opens the composer).
7. **Nav + gating**: Posting in `Header.tsx`; replaced by a setup card (with `feature_reasons`) when `features.publish` is false; whole app behind sign-in.
8. **i18n** en+vi for every string and error code (parity test); empty states and error banners for each `code` in [api.md](../api.md).
9. **User guide**: `docs/ui-guide/posting.md` in Vietnamese with screenshots (Playwright script like the existing guide).

## Deliverables

`studio/src/features/{channels,publish}/*`, `routes/posting.tsx`, services/hooks/types, i18n, guide + screenshots.

## Acceptance

- Vitest (Vietnamese titles): composer blocks Publish until errors are cleared; TikTok privacy has no preselected value; confirm button disabled until the checkbox is ticked; scheduling shows the timezone.
- `tsc`, `eslint`, `prettier` clean; i18n parity green.
- Playwright walkthrough against a fake adapter backend: connect (mock) -> upload -> schedule YouTube -> TikTok awaiting confirm -> confirm -> history, screenshots attached to the guide.

## Risks

Form complexity: keep platform tabs as separate components sharing only the validation panel. Never re-implement validation rules in the browser; render server `issues`.
