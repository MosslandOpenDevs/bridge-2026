# Contributing

The conventions below were already being followed; they had just never been
written down, which is why commits before August 2026 look different from the
ones after.

## Licensing

This project is under the **Business Source License 1.1** — source-available,
not open source. It converts to Apache 2.0 on the Change Date (2029-07-05).
Read `LICENSE` before contributing: by opening a pull request you agree your
contribution is licensed on those terms. If you expected OSS because the
repository is public, this is the part to check first.

## Setup

Requires **Node.js ≥ 22** and **pnpm 9**. npm cannot install `oracle` — its
packages reference each other with `workspace:*`, which npm rejects.

```bash
cd oracle && pnpm install --frozen-lockfile && pnpm build && pnpm test
```

**Before you add an LLM key**, read the "Autonomous loop" section of
`oracle/apps/api/.env.example`. A key on its own spends only when you ask for a
deliberation: the loop that deliberates on detected issues by itself (five LLM
calls each, every `ISSUE_DETECT_INTERVAL` seconds) and promotes confident
results to live proposals is off unless `AUTO_DELIBERATE_ENABLED=1` and
`AUTO_PROPOSAL_ENABLED=1` are set. Without a key, everything falls back to a
rule-based path and costs nothing. `GET /api/llm/usage` reports what has
actually been spent.

The test suite blanks the LLM keys in the server it spawns, so `pnpm test` will
not bill you even with a populated `.env`. Keep it that way.

## Commits

Conventional commits with a scope: `type(scope): subject`.

Types in use: `fix`, `feat`, `docs`, `test`, `build`, and `ops` for deploy and
operational tooling. `ops` is not a standard conventional-commits type; it is
ours, and it is fine.

Write the subject in the imperative and lower case, describing the effect
rather than the edit — `make the ecosystem bar read right in screen readers`,
not `update Footer.tsx`.

**The body is where the value is.** Lead with *why*: what was wrong, what it
caused, and why this fix rather than another. Include the evidence that it
works — a measurement, a before/after, a test result. The best commits in this
history read like short incident reports, and that is the bar.

Every commit should be one concern. If the body needs the word "also", it is
probably two commits.

### AI co-authorship

Assistant-written commits carry a `Co-Authored-By` trailer. Use **one** stable
string. The history currently holds seven spellings of the same tool, so
`git shortlog` reports it as seven different contributors — if you are
configuring an assistant, pin the trailer rather than letting it name whichever
model happened to run.

### Your email is public

Commit metadata on a public repository is permanent. Set a noreply address
before your first commit:

```bash
git config --global user.email <id>+<username>@users.noreply.github.com
```

GitHub → Settings → Emails → "Keep my email address private" and "Block
command line pushes that expose my email".

### Deployment details stay private

The same permanence applies to what you write about the servers. This
repository, its commit messages, and its PR descriptions and comments are all
public, so none of them should name how production is laid out: host names,
user names, home paths, IP addresses (LAN, tailnet or public), which ports are
open, whether a firewall is on. Write `<app-host>` or `<proxy-ip>`, or an
RFC 5737 documentation address such as `192.0.2.10` when an example needs a
real-looking value, and keep the evidence itself in the private ops notes.

A commit message cannot be changed once it is on `main`. PR text can be edited,
but every earlier version stays readable in its "edited" history until someone
with write access deletes it. The `public-identifiers` check fails on IPv4
literals and tailnet names in files, in the commits of a push or PR, and in the
PR title and body, and prints only where it found them.

## Pull requests

Branch from `main`, open a PR, keep it reviewable. Most PRs here touch ten
files or fewer; one merged at 177 files and 51k changed lines, which nobody
could review as a unit and nobody could revert in part. If a change is large,
split it — the individual commits inside that PR were fine, it was the envelope
that was wrong.

Say what you verified and how. "Tests pass" is weaker than "16/16 e2e green,
and the noise-escalation rate went from 19.4% to 0 over 3,000 trials".

CI runs two jobs: `oracle` and `deploy-script`. **Their names are
load-bearing** — the deploy poller matches `DEPLOY_REQUIRED_CHECKS` against
them, so renaming one means updating the server's configuration in the same
change. The separate `public-identifiers` check is not part of that gate.

`main` deploys. A merge is a production release.

---

Authoring: **AI-assisted · human-reviewed** (contributor guidance revised in September 2026) · [AI-Generated Content Labelling Policy v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)
