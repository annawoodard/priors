# priors

A literature library that coding agents (Claude Code, Codex) keep for you, in
plain markdown and git, so you can ask any model you like about your papers.

- **Ingest** papers into notes where every claim quotes the paper and every
  citation is checked against OpenAlex, an open catalog of scholarly papers.
  Literature reviews pasted from a deep-research tool such as ChatGPT or
  Gemini Deep Research get the same treatment.
- **Ask** questions and get answers that cite the notes they used, and say so
  when the library doesn't cover the question.
- **Mentor mode**: describe a problem, get approaches from any field and
  decade, with what it would take to use each in your domain.

## How it is organized

The library is a hierarchy, and each level summarizes the one below it:

| level | folder | what a page holds |
| --- | --- | --- |
| area | `map/` | the subproblems, what's settled and what's contested, open problems |
| topic | `topics/` | the papers on one question, how they connect, where they disagree |
| paper | `papers/<id>/note.md` | the paper's claims, each quoting it, and what it means for your domain |
| full text | `papers/<id>/paper.txt` | the extracted text, beside the PDF |

Each page names its parents in a short header. An agent searches every level
at once, then reads down from the matching topic, so a broad question gets a
synthesis and a narrow one gets checked against the paper's own words. The
cross-paper connections live on topic pages, written once, so no agent has to
rebuild them from scratch for each question. `priors index` writes `index.md`,
the whole tree at one line per page, and fails if a page can't be reached
from the map or a link is broken. There's no database.

`DESIGN.md` says how it works, why it's shaped this way, and what's still open.

## Set up

Needs Python 3.9+, `pyyaml`, `git-lfs`, and `pdftotext` from poppler.

```bash
git clone https://github.com/annawoodard/priors ~/priors
pip install -e ~/priors
priors init ~/my-library --owner Sam --domain "prostate MRI"
cd ~/my-library && git init -b main && git lfs install --local
```

Then edit `priors.yaml`: who you are, your domain, how agents should run
`priors` on this machine, and how paywalled PDFs get into the library, since
agents can't download them. Keep the library repo private if it will hold publisher
PDFs.

## Use

Open an agent in the library folder. It reads `AGENTS.md`, which points it at
`priors.yaml` and the procedures in this repo. Then ask, for example:

- "Ingest papers/2401.18059-raptor." (after saving the PDF as
  `papers/<id>/paper.pdf`)
- "Ingest the inbox." (after pasting a review into `inbox/<name>.md`)
- "Mentor mode: my labels are noisy and I can't afford to relabel."
- "What does the library say about label noise?"

The command line does the mechanical parts:

```
priors index [--check]     rebuild index.md and check the tree
priors lookup get <doi>    metadata from OpenAlex; see `priors lookup -h`
priors share <page>        bundle a page, its subtree and PDFs for a collaborator
priors import <bundle>     merge a collaborator's bundle into this library
priors fetch-prompt [page] prompt for a local agent to download missing PDFs
priors where               print the library and engine paths
```

From another repo, set `PRIORS_LIBRARY=/path/to/library` and agents there can
query the library too.

## License

MIT. See `LICENSE`.
