# Agent Runbook — Publish an HTML page to a shareable URL

> **For a Claude Code / RAISE agent.** Goal: take an HTML file (or draft one) and publish it to GitHub Pages, then hand the user a live URL their team can open.
>
> Raw URL (fetchable): `https://raw.githubusercontent.com/joncooper-cirrius/publish-html-guide/main/AGENT-PUBLISH.md`
> Human guide: https://joncooper-cirrius.github.io/publish-html-guide/

---

## 0. Scope

**You DO:** create the GitHub repo, add `robots.txt` + a `noindex` meta tag, scan for sensitive content, commit + push, enable GitHub Pages, verify the URL is live, and return it. You can also draft the `index.html` if asked.

**You DO NOT:** install `git`/`gh` (assume present; if missing, ask the user), authenticate `gh` (that's the user's GitHub login — verify it's done), or publish sensitive content publicly (see §1).

**Rules:** be idempotent; confirm the §1 decisions before creating anything; never publish a public page containing secrets, client data, or PII.

---

## 1. Decisions — ask the user first

| Decision | Guidance |
|---|---|
| **Repo / page name** | e.g. `q3-brief`. Becomes the URL: `https://<user>.github.io/<name>/`. |
| **Is the content sensitive?** (client data, PII, credentials, financials, NDA) | **If YES → do NOT publish publicly.** Stop and recommend the private path (§6). Only continue the public flow on an explicit "it's fine to be link-public." |
| **Source HTML** | A finished `index.html`, or ask whether to draft one. |

---

## 2. Verify prerequisites

```bash
git --version            # else: ask user to install git
gh --version             # else: ask user to install GitHub CLI
gh auth status           # else: ask user to run `gh auth login`
gh auth setup-git        # safe to re-run; makes git use gh's credential
gh api user --jq .login  # capture the owner/username for the final URL
```

---

## 3. Assemble the folder

```bash
DIR="$HOME/cirrius-shares/REPO_NAME"      # any working dir OUTSIDE a synced/private repo
mkdir -p "$DIR"
```
- Ensure the homepage file is exactly `"$DIR/index.html"` (the repo root homepage). If drafting, write a single self-contained file (inline CSS, no external deps).
- Ensure the HTML `<head>` contains: `<meta name="robots" content="noindex, nofollow">`. Add it if missing.
- Write `"$DIR/robots.txt"`:
```
User-agent: *
Disallow: /
```

---

## 4. Sensitive-content pre-flight (mandatory before any public push)

Scan everything about to be published. If anything matches, **stop and review with the user** before continuing.

```bash
grep -rniE 'ghp_|gho_|github_pat_|api[_-]?key|secret|client_secret|password|BEGIN [A-Z]+ PRIVATE KEY|[0-9]{3}-[0-9]{2}-[0-9]{4}|confidential|proprietary|NDA' "$DIR" \
  && echo ">>> POTENTIAL SENSITIVE CONTENT — confirm with user before publishing" \
  || echo "no obvious sensitive content"
```
Also sanity-check for client names / internal data the user may not want world-readable.

---

## 5. Publish (public, anyone-with-the-link)

```bash
git -C "$DIR" init -q
git -C "$DIR" add -A
git -C "$DIR" commit -q -m "publish"
git -C "$DIR" branch -M main

OWNER=$(gh api user --jq .login)
gh repo create "$OWNER/REPO_NAME" --public --source="$DIR" --remote=origin --push

# enable Pages (main / root)
gh api -X POST "repos/$OWNER/REPO_NAME/pages" -f 'source[branch]=main' -f 'source[path]=/'
```
If push hits an auth error: `git -C "$DIR" -c credential.helper='!gh auth git-credential' push -u origin main`, then retry.

---

## 6. Private alternative (when §1 says sensitive)

Do **not** run §5. Instead advise the user (and offer to do the repo part):
- Private repo: `gh repo create REPO_NAME --private --source="$DIR" --push` — then share the file/PDF through an access-controlled channel (Drive/SharePoint).
- Or export to PDF and post where access is already controlled.
- Public GitHub Pages on a private repo needs GitHub Team/Enterprise — flag that it requires org-level setup.

---

## 7. Verify

```bash
OWNER=$(gh api user --jq .login)
URL="https://$OWNER.github.io/REPO_NAME/"
for i in $(seq 1 20); do
  code=$(curl -s -o /dev/null -w "%{http_code}" "$URL")
  echo "try $i: HTTP $code"; [ "$code" = "200" ] && break; sleep 6
done
gh repo view "$OWNER/REPO_NAME" --json visibility --jq .visibility   # confirm expected
curl -s "$URL" | grep -qi 'noindex' && echo "noindex present"
```
Confirm: HTTP 200, visibility is what the user chose, page content renders, `noindex` present.

---

## 8. Hand back to the user
- Give them the live URL: `https://<owner>/REPO_NAME` → `https://<owner>.github.io/REPO_NAME/`.
- **To update later:** edit the file in `$DIR`, then `git -C "$DIR" commit -am "update" && git -C "$DIR" push` — same URL refreshes in ~1 min.
- **To take down:** `gh repo delete <owner>/REPO_NAME` or disable Pages.

---

## Quick reference — full public publish in one block
```bash
DIR="$HOME/cirrius-shares/REPO_NAME"; OWNER=$(gh api user --jq .login)
printf 'User-agent: *\nDisallow: /\n' > "$DIR/robots.txt"   # ensure robots.txt
git -C "$DIR" init -q && git -C "$DIR" add -A && git -C "$DIR" commit -q -m publish && git -C "$DIR" branch -M main
gh repo create "$OWNER/REPO_NAME" --public --source="$DIR" --remote=origin --push
gh api -X POST "repos/$OWNER/REPO_NAME/pages" -f 'source[branch]=main' -f 'source[path]=/'
echo "Live shortly at: https://$OWNER.github.io/REPO_NAME/"
```
