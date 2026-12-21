# Contributing & Updating / 贡献与持续更新指南

Thank you for helping keep the **SubmitBench** open backlink directory list accurate and spam-free!

## For Community Contributors / 社区提交新目录

### Option 1 — Submit on SubmitBench (Recommended)
1. Open [https://submitbench.com/directories](https://submitbench.com/directories) and click **Submit a Directory**.
2. Paste the directory URL; our weekly verification job checks HTTP 200 liveness, deduplicates against the existing 540+ catalog, and audits `rel` attributes.

### Option 2 — GitHub Issue or Pull Request
1. Open an [Issue](https://github.com/huangicewe/submitbench-directories/issues/new?template=submit-directory.md) with the directory name, submission URL, category, pricing (`free` / `freemium`), and observed `rel`.
2. Or edit the matching file under `directories/*.md` and open a PR.

### Acceptance Criteria / 收录标准
- **Accepted ✓**: Live HTTP 200 startup, AI, SaaS, developer, launch, or niche directories offering a real `free` or `freemium` submission path.
- **Rejected ✗**: Dead/parked domains, spam link farms, mandatory paid-only paywalls disguised as free.

## For Maintainer — One-Command Sync / 站长后续一键同步更新

Whenever new directories are added or audited in the SubmitBench app workspace:

```bash
# Regenerate all Markdown tables, CSV, and JSON into your local clone of submitbench-directories
pnpm export:github-readme --out /path/to/submitbench-directories

# Review diff and push to GitHub
cd /path/to/submitbench-directories
git add . && git commit -m "chore: sync verified directories snapshot" && git push
```

You can also edit any `directories/*.md` file directly in the GitHub Web UI for quick manual additions.
