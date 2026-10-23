# RELATE migration: maintainer checklist

This is stage 1: bring the published evaluation framework into the lab
repository without interrupting the current website. The repository stays
private. The public site stays at https://guii-lab.github.io/RELATE/.

## What this branch contains

- The evaluation release from
  [`jessica-jh/RELATE@b9621ac`](https://github.com/jessica-jh/RELATE/commit/b9621ac509d579feb61ba1e94a58df4b443a2b22),
  unchanged at the repository root. Run its commands from this root; see
  [README.md](README.md).
- The original source commit as an ancestor, including its author and
  coauthor metadata. The lab's existing history is also preserved.
- A byte-for-byte copy of the original website in `docs/`, except three
  `.DS_Store` desktop metadata files. The original root website pages and
  assets remain. Its README is preserved at `docs/README.md`; the root
  README now describes the evaluation framework.
- A root `_config.yml` that excludes the evaluation code, data, migration
  notes, and `docs/` copy from the current Jekyll Pages build.
- A temporary PR check that builds both publishing folders with GitHub's
  Jekyll action and checks the resulting file contents and exclusions. It
  runs only for this migration branch, uses `contents: read`, and has no
  deployment or artifact-upload step.

No research results, site text, design, external links, repository visibility,
Pages settings, or source repository are changed by this branch. The public
Code links continue to point to the public personal repository while the lab
repository is private.

## For Shivam: merge first, switch Pages second, clean up last

1. **Wait for review and agreement to publish.** This PR starts as a draft.
   Both **Migration checks (no deployment)** builds must pass before marking
   it ready. They check the real Pages build; a plain local web server cannot
   check Jekyll exclusions.
   Merging into `main` automatically triggers the existing root-site Pages
   deployment. A draft PR itself does not deploy this site. Before merging,
   check Settings > Pages still says **Deploy from a branch**, **main**,
   **/(root)**, and that this PR's `_config.yml` is present. Its exclusions
   rely on the existing Jekyll build: do not add `.nojekyll` or upload the
   whole repository as a Pages artifact. If deployment has changed, stop and
   recheck the exclusions before merging.
2. **Use "Create a merge commit".** Once approved, mark the PR ready, choose
   **Create a merge commit** in the merge-button menu, and confirm. Do **not**
   choose **Squash and merge** or **Rebase and merge**: those would lose the
   original source commit's ancestry/SHA in `main`. Wait for the Pages run to
   succeed. The root site should still work at the same public URL. Check all
   five pages, fonts, charts, video, and Code/Paper links. The deployment
   artifact must contain no evaluation directories or `run.py`.
3. **Switch the publishing folder as a separate approved admin step.** In
   Settings > Pages > Build and deployment, keep **Deploy from a branch**
   and **main**, change **/(root)** to **/docs**, then Save. Wait for the new
   deployment to succeed. The URL stays https://guii-lab.github.io/RELATE/;
   do not add `/docs` to links. Check the same five pages and assets again.
   The root `_config.yml` is outside the new publishing source; `docs/`
   contains only the original site files, including the font license notices.
4. **Clean up only in a later PR after the docs deployment is verified.**
   Remove duplicated root site files and the transitional root `_config.yml`,
   plus the temporary `.github/workflows/migration-check.yml`, retaining
   `docs/` and all evaluation files. Until then, keep any approved
   site fixes synchronized between root and `docs/`. Avoid editing only one
   copy during the handover.

If the docs deployment fails, keep the duplicated root website and switch
Pages back to **main / (root)** as an approved admin rollback. Do not delete
the root copy while diagnosing it. Repository admin/maintainer permission
is needed for the Pages setting; ordinary write permission is sufficient for
PR merges subject to any branch rules in effect at merge time.

## License, data, and provenance boundaries

- The imported `LICENSE` is the source release's MIT license and retains
  `Copyright (c) 2026 The RELATE Authors`. It applies to the imported
  evaluation code; this migration does not newly license the existing website,
  artwork, video, paper, or other third-party material under MIT.
- Preserve the source README's separate CC BY-NC-ND 4.0 data declarations for
  `data/corpus/`, `deepseek_judge/`, `openai_judge/`, `annotation/`, and
  `analysis/data/`, plus the pinned CounselBench revision and attribution.
  Both copies of the website retain the font OFL notices.
- Only the existing public source release is imported. Do not add raw
  CounselBench text, regenerated stimuli/dialogues, credentials, or local
  outputs. In particular, rebuilt `data/corpus/situations.jsonl` is a tracked
  path: the existing `.gitignore` does not protect it from accidental commits.
  The release version contains IDs/topics only and must remain that way.
- A private repository can still have a public Pages site. The root exclusion
  file is therefore part of the first-stage migration, not optional cleanup.
  New non-site root paths must also be excluded until Pages serves `docs/`.
- Retain the personal repository and its public links. Switching the public
  Code links or changing repository visibility needs a separate decision.

## Evaluation notes

Run the source README's commands from the repository root. Config paths such
as `data/corpus/` and `outputs/` are relative to the working directory; analysis
and judge scripts also depend on their existing directory relationships.

Some original judge scripts have older default input names (`test1.json` and
`dialogues (1).jsonl`). When running those scripts later, explicitly pass
`--dialogues outputs/relate_main/dialogues.jsonl` after generating that file.
These inherited defaults are unchanged in this migration.

The README's mock quick start still downloads CounselBench-Eval. An offline
synthetic-fixture smoke test is a narrower pipeline check and must not be
represented as reproducing the research experiment. No paid model calls or
restricted-data regeneration are required to review this migration.

See the draft PR for the exact validation results and any unrun checks.

References: [Pages publishing source and permissions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site),
[Jekyll exclusions](https://jekyllrb.com/docs/configuration/options/),
[merge methods](https://docs.github.com/en/pull-requests/reference/pull-request-merges).
