---
name: william-release
description: Release William to staging and production, backend (william-system-2.0) and frontend (William-AI-2.0), through promotion PRs by default, with optional local staging/production deployment. Use when asked to "deploy staging", "deploy prod", "deploy both", "release", or "promote main" for either William repo.
---

# William release

Release the selected `main` commits to staging, then production, in both repos. Actions via promotion PRs is the default; use the local path only when the user requests it (including a mixed local/Actions release). Updating scripts or this skill does not authorize deploying. The order is:

1. backend staging
2. frontend staging
3. verify staging
4. backend prod
5. frontend prod
6. verify prod

Shipping the backend first is a hard rule: frontend features call the new endpoints.

| | Frontend | Backend |
|---|---|---|
| Repo | `William-Bills/William-AI-2.0` (Next.js, bun) | `William-Bills/william-system-2.0` (NestJS) |
| Local path | `/Users/kwan/Documents/William-AI-2.0` (or a worktree) | `/Users/kwan/Documents/william-system-2.0` |
| Staging deploy | `deploy-staging.yml` on push to `staging` | `deploy-staging.yml` on push to `staging` |
| Prod deploy | `deploy-production.yml` on push to `production` | `deploy-prod.yml` on push to `production` |
| Staging host | `https://staging-app.williamapp.io` | `https://stagingv2.williamapp.io` |
| Prod host | `https://app.williamapp.io` | `https://apiv2.williamapp.io` |
| Cloud Run (project `william-chat-gemini`) | `william-ai-2-0-staging` (australia-southeast2), `william-ai-2-0-prod` (australia-southeast1) | `bills-<svc>-staging` (australia-southeast2), `bills-<svc>-prod` (australia-southeast1). Services: api, jobs, worker, notifications, talefin, legacy-sync |

For an authorized deployment, proceed within the requested environments and method. In Actions mode, admin-merge a promotion once its required checks are green (`gh pr merge N --admin --merge`). Never self-approve, and never delete `main`.

The selected commit's workflow is authoritative for regions, images, service config and release behavior. In local mode, follow the survey and review gates, then section 6 instead of merging promotion PRs or waiting for Actions. A local release still requires staging verification before production and backend verification before frontend.

## 1. Survey

```sh
git fetch -q origin
git log --oneline --first-parent origin/staging..origin/main      # not on staging yet
git log --oneline --first-parent origin/production..origin/main   # not on prod yet
gh pr list --state open --json number,title,headRefName,baseRefName
```

Run this in both repos.

- **Version sync:** at the start of the next release, merge the frontend `chore/sync-production-version` PR and any backend `chore/sync-local-release-vX.Y.Z` PR after checking their diffs and required checks. Frontend sync changes only `package.json`; backend sync changes workspace package versions and matching `bun.lock` entries. Do not merge newly created sync PRs at the end of a release. If Actions is unavailable during a local release, leave pending sync PRs open: local scripts derive versions from release tags and inject the frontend build version, so CI-dependent sync merges are not a prerequisite for local deployment. Merge the syncs before returning to the Actions path.
- **Build changes:** run `git diff origin/production origin/main --stat -- Dockerfile scripts .github/workflows package.json` (frontend) and look for anything that changes how the image is built.
- **New `NEXT_PUBLIC_*` build args:** check `.env.example` and `docs/deployment.md` for new ones. Confirm by key name that they exist in Infisical `staging` and `prod`. Never print values.
- **Changelog labels (frontend prod):** every product PR new to prod gets a What's new note by default. List them with `git log --format=%s origin/production..origin/main | grep -oE '#[0-9]+'`. Check that any change gated by a feature flag has `changelog:flag:<key>`, or its note shows to every member. Check that internal-only or mixed-audience PRs have `changelog:skip`. Add missing labels before merging the prod promotion; the build reads labels then, and a retry doesn't re-read them. Then read the **Changelog preview** comment on the FE prod promotion PR (posted by `changelog-preview.yml` once it is on production). The notes ship automatically: don't write a curated entry or hold the release for one unless the user asks for their own wording. If the draft is wrong or missing, tell the user and carry on. When they ask, merge a `fix/` PR to main with a curated entry for the planned version (paste the comment's snippet, give it a real title), update the promotion, and check the preview says main has a curated entry. Re-run after label changes: `gh workflow run changelog-preview.yml --ref production -f pr=<N>`. If the comment says the key couldn't be read, the Infisical prod identity rejects this workflow; tell the user.
- **Backend migrations:** look for `migrations/*.ts` in the diff. They run during the deploy. List them in the PR body.
- **Backend config:** look for new keys in `libs/shared-config/src/env.schema.ts`, and for workflow `yq` env injection. Check risky flags by name in Infisical project `william-system-2-0-m-l3s` (env `staging`/`production`, paths `/` and `/shared`).
  - Example: `POSTHOG_FLAG_SYNC_ENABLED` must never be on in both environments, because they share one PostHog project.

## 2. Actions: open the promotion PRs (head = `main`)

```sh
gh pr create --base staging    --head main --title "chore: promote main to staging (<date>, <themes>)"    --body-file <body>
gh pr create --base production --head main --title "chore: promote main to production (<date>, <themes>)" --body-file <body>
```

Run these for environments deploying through Actions. In local mode, reuse existing promotion PRs for review/evidence if available; do not create or merge them just to trigger deployment.

- **Body:** a bullet per included PR (`**#N (WIL-x):** what changed`), the migrations, and the checks to run after deploy. Prod bodies also list PRs that are already on staging but new to prod.
- **No AI attribution** anywhere in PR bodies.
- **Tracking:** link and watch all four PRs. Unwatch each one once it's merged and verified.

**Frontend `e2e` label:** a `main → staging` promotion always runs E2E. Add the `e2e` label to the prod promotion only when the release touches the build, headers, CSP or the deploy script. `deploy-production.yml` runs its own E2E smoke test anyway.

## 3. Review findings (Codex) on promotion PRs

Verify each finding against the code before answering. Reply on the thread with:

- what is confirmed
- whether it blocks the release, and why
- the follow-up fix

Don't claim facts you haven't checked, such as "no plan does X". If you made such a claim, edit the reply.

- **Non-blocking** (a narrow race, stale UI that a reload fixes, a missed upsell): ship it. Offer a follow-up PR to `main`.
- **Blocking** (data loss, wrong money, security): hold the prod promotion.
  1. Fix it in a `fix/<desc>` PR to `main`. Add a regression test that fails without the fix.
  2. Run the suite, typecheck and lint locally, then push once.
  3. Merge it, and the promotion PRs pick it up because their head is `main`.
  4. Open a small extra `main → staging` promotion so the fix is verified on staging before prod.

## 4. Merge order and gates

1. **Backend staging:** merge once Typecheck, Lint and Tests are green. Wait for the deploy run.
   - Verify that the migrations job succeeded.
   - Verify `stagingv2` `/health/live` returns 200.
   - Check `gcloud logging read` for severity>=ERROR or 5xx since the rollout.
2. **Frontend staging:** merge once the required check and E2E are green and backend staging is healthy. Wait for the deploy run.
   - Check the revision, image tag and traffic with `gcloud run services describe`.
   - Public pages (`/signin`, `/fuel`, `/fuel/nsw`) return 200. Signed-in routes (`/fuel-prices`, `/bills`, `/bank-accounts`) return 307 to sign-in.
   - Check the error logs.
3. **Backend prod:** merge, then wait.
   - All `Deploy *` and `Run migrations` jobs succeed.
   - `apiv2` health returns 200.
   - No errors in the logs.
4. **Frontend prod:** merge only after backend prod is healthy.
   - The deploy publishes release `vX.Y.Z` and opens the next `chore: sync production version` PR. Leave that PR open and merge it at the start of the next release.
   - Verify the revision, pages and logs, as on staging.
   - Verify the What's new changelog (below).

Wait in the background (`gh run watch <id> --exit-status`, `run_in_background`), not by polling. Report the outcome from the job list, not the wrapper's exit code. A wrapper that ends in `echo` exits 0 even when the run failed.

Chaining backend prod and frontend prod in one script is fine if it gates on the evidence: every Deploy and migration job succeeded **and** `apiv2` health is 200. Otherwise leave the frontend unmerged and say so.

### Changelog check (after frontend prod)

1. Read the build log for the changelog step: `gh run view <id> --log | grep -E "No release notes|could not generate"`.
   - `No member-facing PR ships`: fine if the release really was internal-only.
   - `Gemini judged none … worth announcing` or `could not generate`: notes are missing. Go to step 3.
2. Read the published snapshot:

   ```sh
   d=$(mktemp -d) && gh release download vX.Y.Z -p changelog-snapshot.json -D "$d" \
     && jq -r '.entries[0] | "\(.version) \(.date)", (.items[] | "- \(.kind): \(.text) \(.flag // "")")' "$d/changelog-snapshot.json"
   ```

   The newest entry must be `X.Y.Z` with items that match the release's member-facing PRs, and each gated item must carry the right flag. Also check `adminEntries` when the release has `feat(admin):`/`fix(admin):` PRs.
3. If the entry shows a gated change without its flag, or the user asks for different wording, open a `fix/` PR to `main` that adds a curated entry for `X.Y.Z` to `src/data/changelog.ts` (admin: `src/data/changelog-admin.ts`). A curated entry replaces the generated one for that version and ships with the next release. Check each line with `isReleaseCopy` from `scripts/release/changelog-copy.ts`, and run `bun test src/data/changelog`. Rules: `docs/changelog.md`.
4. Report the newest What's new version and its items in the final report.

## 5. Known failures and their fixes

| Symptom | Cause | Fix |
|---|---|---|
| Frontend E2E `csp` spec: `api.unknown` lists a new call such as `GET /me/subscription` | A new feature calls an endpoint the CSP fixture doesn't mock | Add the route to `e2e/fixtures/csp-signup.ts` or `csp-api.ts`. Run `E2E_BUILD=1 bunx playwright test --project=csp -g "<test>"` locally. Open a test-only `fix/` PR to `main` and merge it, and the promotions re-run. |
| Frontend E2E clicks a button that no longer exists | The UI was renamed by a feature PR, and E2E doesn't run on feature PRs | Update the spec selector to the new UI, run it locally, then open a `fix/` PR. |
| Backend "API contract" (oasdiff) fails on a promotion | The prod spec is older than `main`, and the breaking change was already accepted on the feature PR | Confirm the feature PRs had the `api-breaking-change` label, and that the frontend `api-spec.lock` pins the latest backend `openapi.yaml` commit. Add the label to the promotion with a comment. The check isn't required. |
| Backend Tests fail on a timing test such as "convert in linear time" | A slow runner | `gh run rerun <id> --failed` |
| Frontend prod "Build + push" exit 137 / `cannot allocate memory` in webpack compile | A stale restored `Linux-nextjs-prod-*` GHA cache (staging builds cold) | `gh cache list \| grep nextjs-prod`, then `gh cache delete <key>`, then `gh run rerun <id> --failed`. Next lever if that fails: the `NEXT_BUILD_CPUS` build-arg (turns on `webpackMemoryOptimizations`). |
| Frontend prod "Build + push" fails only in a post step: `No space left on device` (cache export) | Runner disk is full after the image was pushed | `gh run rerun <id> --failed`. It reuses the saved image. |
| Frontend E2E smoke cancelled at "Install Playwright Chromium" (10-minute timeout) | The download hung | `gh run rerun <id> --failed` |
| Frontend "Sync package version" fails: "Refusing to overwrite a version sync branch not owned by this workflow" | A leftover `chore/sync-production-version` branch with a manual commit | Confirm it's fully merged (`git merge-base --is-ancestor`). Delete it with `gh api -X DELETE repos/William-Bills/William-AI-2.0/git/refs/heads/chore/sync-production-version`; the pre-push hook blocks `git push --delete`. Then re-run the job. |
| Backend prod `Deploy jobs`/`Deploy api` fails: `Permission denied on secret: .../bills-prod-<NAME>` (other services deploy; api and jobs stay on the old image, health still 200) | A new key is mounted from Secret Manager, but `bills-api-prod` was never granted read access on it | An IAM change: ask the user, then `gcloud secrets add-iam-policy-binding bills-prod-<NAME> --project william-chat-gemini --member serviceAccount:bills-api-prod@william-chat-gemini.iam.gserviceaccount.com --role roles/secretmanager.secretAccessor`, then `gh run rerun <id> --failed`. Always read the job list: a green health check doesn't mean the api rolled out. |
| Backend "Release vX" job fails: `appId option is required` | The repo has no GitHub App ID secret | Deploys are unaffected. Report it, because only the user can add the secret. |

## 6. Optional local staging and production

Use this path for “deploy locally”, “from local”, or an explicitly selected local environment. Default deployments still use Actions. No actual rollout is authorized by a request to maintain these scripts.

Read the maintained runbooks for the selected repositories:

- Frontend: `/Users/kwan/Documents/William-AI-2.0/docs/deployment.md`, “Optional local staging and production releases”. Entry point: `scripts/build-and-deploy.sh` → `scripts/deploy-local.mjs`.
- Backend: `/Users/kwan/Documents/william-system-2.0/infra/local-release.md`. Entry point: `scripts/deploy-local.ts`. The old `deploy-staging-local.ts` delegates to staging.

### Prepare

- Use authenticated Docker Buildx, `gcloud`, `gh`, Infisical CLI, and the repo's pinned Bun version. Local authentication replaces Actions OIDC/WIF. GitHub credentials need tag/release and sync-PR access; backend production also needs Secret Manager permissions. Never print tokens or secret exports.
- Fetch and record each repo's exact source SHA. Default ref is `origin/main`; dirty files are never deployed. Use those same SHA values for staging and production. Inspect migrations, API compatibility, new config and risky flags as in the survey. Check live flags again after rollout, including `POSTHOG_FLAG_SYNC_ENABLED` across environments.
- Stop if an Actions deployment or another local release is running for the same environment. Scripts reject active Actions runs and lock a saved state directory; they do not provide a lock across machines. Never start a second deployment to work around a lock.
- Run `--dry-run` for the chosen environment/ref. It only reads local Git objects. Check the service/region/resource plan before mutation.

### Execute in release order

From the backend repo:

```sh
bun scripts/deploy-local.ts staging <backend-sha> --state-dir=/tmp/william-backend-staging-<release-id>
```

From the frontend repo, after backend staging is verified:

```sh
bash scripts/build-and-deploy.sh staging <frontend-sha> --state-dir=/tmp/william-web-staging-<release-id>
```

Verify staging, including release-specific changes and applicable E2E/CSP suites. Then run backend production and, only after it is healthy, frontend production:

```sh
# Backend repo
bun scripts/deploy-local.ts production <backend-sha> --state-dir=/tmp/william-backend-prod-<release-id>
# Frontend repo
bash scripts/build-and-deploy.sh production <frontend-sha> --state-dir=/tmp/william-web-prod-<release-id>
```

For mixed methods, use the corresponding Actions step for the other environment, preserving the same gates and deployment order. Do not merge a local environment's promotion or push its environment branch: that would start another Actions deployment. Record the local SHA/digests/revisions on existing promotion PRs instead. Environment branches may lag; compare the saved evidence/tag with the next release rather than assuming their heads are live.

### Evidence and recovery

- Run normal local checks for the exact source commit. Backend tests require local test DB/Redis. `--skip-checks` is only for an exact-commit retry with recorded passing checks; never use it to bypass a failing gate. Live verification still runs. Existing review blockers remain blockers in local mode.
- Scripts build/push `linux/amd64` and deploy immutable digests. Backend mirrors production root secrets to Secret Manager before migrations, runs migrate and nonblocking admin seed, then deploys all six services sequentially with jobs before API. Frontend validates canonical environment origins and includes its workflow's build args; build memory adjustments affect scratch copies only.
- Preserve the printed state directory. `release.json` contains the source, version/plan, digests and revisions. Retry with the same SHA, environment, selections and state directory; do not choose a new version after a partial rollout. Stop on migration/config/digest/version/health failure; diagnose before resuming. Backend `--only` is for partial repair, includes jobs when API is selected, and does not publish a release. Use the original full state for final full-rollout completion.
- Verify migrations, every service revision/image/100% traffic, public health, frontend routes/auth redirects and error logs, just as in Actions mode. Inspect saved auth evidence and release-specific functionality. For frontend production, run the changelog check in section 4 against the local build's output and the published release. Both `/fuel` cache forms must be purged; a purge failure only warns in scripts, so report and resolve it explicitly.
- Production publication uses the local GitHub identity, so missing Actions release App credentials do not block it. Tags identify the deployed source. Frontend reuses the existing release plan, publication and version-sync helpers. Backend tags/publishes after full rollout and opens a workspace version-sync PR instead of writing directly to protected branches. Leave new sync PRs open for the next release.
- Report deployed runtime separately from metadata publication: a tag/release/sync failure after rollout does not mean the runtime failed. Keep its state and retry the failed metadata step after diagnosing permissions/conflicts; do not force tags or overwrite unrelated sync branches.

## 7. Final report

Lead with what is live where:

- a table of backend and frontend, staging and prod
- the revision and version for each
- what was verified
- the newest What's new version and whether it covers this release

Then list:

- problems hit along the way and how each was fixed
- anything that needs the user (missing secrets, the open sync PR)
- the open non-blocking review findings, with an offer to fix them

Keep it short, with no internal labels.
