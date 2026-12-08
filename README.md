# KAKUNI JLPT public delivery

This repository contains only public, static delivery files for KAKUNI JLPT.
GitHub Pages serves the `docs/` directory from the `main` branch.

## Public endpoints

- Site: `https://esiance-works.github.io/KAKUNI-JLPT/`
- Privacy: `https://esiance-works.github.io/KAKUNI-JLPT/privacy/`
- Terms: `https://esiance-works.github.io/KAKUNI-JLPT/terms/`
- Account deletion: `https://esiance-works.github.io/KAKUNI-JLPT/delete-account/`
- Remote exam catalog: `https://esiance-works.github.io/KAKUNI-JLPT/remote-exams/catalog.json`

The initial catalog is intentionally empty. Bundled Test 02 is not a published remote exam.

## Publication boundary

This repository must contain only files required for public delivery. Do not add:

- application source code;
- HTML masters or internal generated source modules;
- generation or QA scripts and work files;
- API keys, signing material, credentials, or private configuration.

## Listening release rule

A Listening section is never published partially. Publish an ExamSet version only after every Listening question in that version has completed audio generation, SSML adjustment, and human listening QA.

- Keep every previously published ExamSet version available.
- Use a new version number for every correction or completed Listening addition.
- Verify that vocabulary, grammar, and reading did not change unintentionally.
- Upload audio as GitHub Release assets, not as Pages files.
- Use absolute HTTPS Release asset URLs in the ExamSet JSON so the host can later move to R2 or S3 without changing the app schema.
- Upload the ExamSet JSON before updating `catalog.json`; update the catalog last.

Release asset URL format:

```text
https://github.com/Esiance-Works/KAKUNI-JLPT/releases/download/<tag>/<asset-file>
```

## GitHub Pages setting

Configure Pages as `Deploy from a branch`, branch `main`, directory `/docs`.
