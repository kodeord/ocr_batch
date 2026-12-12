# ocr_batch

A Jupyter notebook that runs OCR on PDF files through Mistral's Batch API. It
uploads each PDF, submits one batch job, waits for it to finish, and saves one
Markdown file per PDF (`<stem>_raw.md`) with a marker at the top of every page.

![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)
![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue)
![Status: learning project](https://img.shields.io/badge/status-learning%20project-lightgrey)

> **Unofficial.** A personal learning project, not affiliated with or endorsed
> by Mistral AI. Shared as is, without warranty of any kind (see
> [LICENSE](LICENSE)). The notebook uploads your PDFs to Mistral's API, which
> bills OCR per page to your own account, and OCR output can contain errors.
> Do not send confidential documents or personal data you are not allowed to
> share.

The model is pinned to `mistral-ocr-4-1` in Section 2, not the moving alias
`mistral-ocr-latest`.

## What a result looks like

Mistral returns each page's running header and footer separately from its text
(`EXTRACT_HEADER` and `EXTRACT_FOOTER`, both on by default), so page numbers
and chapter titles stay out of the body. With `PAGE_MARKERS = True`, the
notebook reads the printed page number from them and starts every page with a
marker:

````markdown
# report.pdf

```
Source:    report.pdf
Pages:     12
Extracted: 2026-11-30 14:20:05
Model:     mistral-ocr-4-1  (batch)
Features:  header, footer
```

---

<!-- pdf 1 -->

Title page text …

---

<!-- pdf 2 · p. 1 -->

First numbered page …
````

`pdf N` is the page's position in the PDF file, and `p. P` the number printed
on the page. A printed number is kept only when it equals the PDF page or
shares its offset (printed number minus PDF page) with at least one other page.
A lone number — a misread, a paragraph number in the header — is left out, and
the marker is then just `<!-- pdf N -->`, so a page you cite from is the page
it says. The label before the printed number follows `PAGE_LABEL_LANG` in
Section 2, from a table of the EU and EEA languages: `"en"` gives `p.`, `"de"`
`S.`, `"fr"` `p.`, `"nl"` `blz.`, `"no"` `s.`. One line switches it.

## Requirements

- Python 3.11 or newer (pandas 3 needs it)
- the packages in `requirements.txt`: mistralai (3.11 or newer, below 4),
  pandas, polars, pypdf, tqdm and jupyterlab
- your own API key from [console.mistral.ai](https://console.mistral.ai), on
  an account that pays for API use (OCR is billed per page; see
  [mistral.ai/pricing](https://mistral.ai/pricing))

Written and tested on macOS with Python 3.13 (mistralai 3.11.0, pandas 3.1.2,
polars 2.2.0, pypdf 7.3.1, tqdm 4.70.1, jupyterlab 4.6.7). It has not been
tried on Linux or Windows: the commands for bash and PowerShell below are given
as a help, untested. Polars makes the table of PDFs (mostly to try Polars);
pandas writes the log CSV and the results table.

Make a virtual environment and install the packages:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

On Windows, in PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\pip install -r requirements.txt
```

Windows limits a path to 260 characters unless long paths are turned on. A
long PDF name in a deep folder can pass that in `data\out_md\`, so keep the
folder short, or turn long paths on in Windows.

## The API key

Make a key at [console.mistral.ai](https://console.mistral.ai) (Mistral Studio:
API Keys, under your profile). API use is not free: Mistral's Free mode covers
only Vibe, not the API (so Mistral's documentation said in December 2026). You
need a paid plan that includes API use, such as Pro or Team, or prepaid
pay-as-you-go credits. Use beyond the plan's monthly allowance is paid from
those credits; when they run out, such requests fail with HTTP 402. Plans and
prices change, so check them before you start, and read the data-use terms of
your plan: whether what you send may be used to train Mistral's models, and
how to opt out.

The notebook reads the key from `MISTRAL_API_KEY` (or `mistral_api_key`), with
any spaces and line breaks around it stripped. Set it in the terminal you start
Jupyter from, without it showing on the screen or in the shell history, and
start Jupyter in the same terminal:

zsh (macOS):

```zsh
read -rs "MISTRAL_API_KEY?Key: " && export MISTRAL_API_KEY
```

```zsh
.venv/bin/jupyter lab
```

bash (Linux):

```bash
read -rsp "Key: " MISTRAL_API_KEY && export MISTRAL_API_KEY
```

```bash
.venv/bin/jupyter lab
```

PowerShell 7 (Windows):

```powershell
$env:MISTRAL_API_KEY = Read-Host "Key" -MaskInput
```

```powershell
.venv\Scripts\jupyter lab
```

The key is then set until the terminal is closed. Never put the key in the
notebook. Without a key, Sections 1–4 still run, and
Sections 6, 7 and 8 stop before they send anything.

## How to run it

Make the input folder `data/inp_pdf` next to the notebook, put the PDFs
directly in it (subfolders, and hidden files such as the `._name.pdf` file
macOS writes beside each PDF on a FAT or exFAT disk, are ignored), open
`ocr_batch.ipynb`, and run it cell by cell. The notebook asks
questions as it goes and is not meant to run unattended.

| Section | What it does |
|---|---|
| 1 · Setup & Validation | imports, logging; checks `data/inp_pdf/`, creates `data/out_md/` and `data/logs/` |
| 2 · Configuration | model, API key, upload and polling limits, overwrite and page-marker settings |
| 3 · Discover PDFs | lists the PDFs in `data/inp_pdf/` (any case of `.pdf`) and counts their pages with pypdf |
| 4 · Select Files | all PDFs (`y`), or pick some by number (`n`) |
| 5 · Functions | upload, signed URLs, the batch JSONL, polling, saving, the log and the job files |
| 6 · Run OCR Batch | shows the number of files and pages, asks `y / n`, then uploads, submits, polls, saves and cleans up |
| 7 · Resume a batch job | optional: fetches a job after a timeout, a network drop or a kernel crash |
| 8 · Abort a batch job | optional: cancels a job that is still queued or running |

## Configuration

The main settings are in Section 2:

| Setting | Default | What it does |
|---|---|---|
| `MODEL_OCR` | `"mistral-ocr-4-1"` | the pinned OCR model |
| `MAX_FILES` | `None` | at most this many files per run, counted after the ones already done are set aside |
| `OVERWRITE` | `False` | `False` skips a PDF whose `<stem>_raw.md` exists, before it is uploaded |
| `UPLOAD_MAX_ATTEMPTS` / `UPLOAD_BACKOFF_SEC` | `3` / `10` | tries per upload, signed URL or download of the results on 408, 429, 5xx or a network error, and the pause (× the attempt) between them |
| `EXTRACT_HEADER` / `EXTRACT_FOOTER` | `True` / `True` | keep running headers and footers out of the text, and read the printed page numbers from them |
| `PAGE_MARKERS` | `True` | a `<!-- pdf N · p. P -->` marker at the top of every page |
| `PDF_PAGE_LABEL` | `"pdf"` | the first label in a marker |
| `PAGE_LABEL_LANG` | `"en"` | the language of the printed label (`p.`), from a table of the EU and EEA languages |
| `INCLUDE_IMAGE_BASE64` | `False` | off, since the notebook saves no images and the responses stay small |
| `DELETE_UPLOADS_AFTER` | `True` | delete the uploaded PDFs and the batch input from Mistral once the job is over |
| `BATCH_POLL_INTERVAL` / `BATCH_POLL_TIMEOUT` | `30` / `3 * 3600` | seconds between status checks, and the longest wait (3 hours) |
| `BATCH_POLL_MAX_FAILS` | `5` | failed status checks in a row (offline, say) before polling gives up |

## How it works

- **A confirmation before anything is spent.** Section 6 shows the number of
  files and pages it will send and asks `y / n` first. Try a few files first
  with `MAX_FILES`.
- **Safe re-runs.** A PDF whose `<stem>_raw.md` exists in `data/out_md/` is
  skipped before it is uploaded (unless `OVERWRITE = True`). `MAX_FILES`
  counts only the files left, so a second run takes the next ones.
- **Crash-safe and resumable.** Each `_raw.md` and each job file is written
  to a `.part` file first and then renamed, so a stop mid-write never leaves a
  partial file. As soon as a job is submitted, its ID, the file names and the
  uploads are saved in `data/logs/ocr_jobs/<job_id>.json`. If the kernel dies or
  polling times out, set `RESUME_JOB_ID = "latest"` in Section 7 to fetch the
  results without paying for the OCR again. A job already fetched is not
  fetched twice unless `REFETCH = True`.
- **Retries where they help.** Uploads (the PDFs and the batch file), signed
  URLs and the downloads of the results are tried again on HTTP 408, 429, 5xx
  and network errors. Creating the job is not: a timeout there may have
  created it all the same, and a second job would be billed too. A 401 or 403
  (the key) or a 402 (an account that cannot pay for API use) stops the
  uploads at once, and the files left are logged as not sent. If the run stops
  before a job is created, the uploads made so far are deleted again. A status
  check that fails on 408, 429, 5xx or the network is tried again up to
  `BATCH_POLL_MAX_FAILS` times in a row; any other HTTP error (the key, no such
  job) stops polling at once.
- **One file at a time on the way back.** A result line that cannot be saved
  is logged for that file, and the rest are still saved. A job that ends in
  `TIMEOUT_EXCEEDED` or `CANCELLED` still has its finished files saved, and
  Mistral's reasons for the others go into the log. If a result cannot be
  saved (a full disk, say), or the log cannot be written, the job is not
  marked as fetched, so `RESUME_JOB_ID = "latest"` finds it again; the files
  saved the first time are skipped.
- **Hashed `custom_id`s.** Each request is keyed by the first 24 hex characters
  of the SHA-256 of the file name; the job file maps them back, so the results
  get their names even if the PDFs have moved.
- **A row per file.** Every finished run, and every run whose job could not
  be submitted, appends one row per file (name, status, pages) to
  `data/logs/ocr_batch_log.csv`; a file without output has the reason in its
  status. The CSV is in UTF-8 with a BOM so Excel shows letters such as
  ä, é and ł in the names. The last line prints ✅ only when the job
  succeeded and every file has output; otherwise ⚠️ names what is missing.

## Privacy and cost

- Every PDF you send is uploaded to Mistral's file store and processed by the
  Batch API, which is billed per page to your account.
- Whether what you send may be used to train Mistral's models depends on the
  data-use terms of your plan; read them, and opt out where you can (see
  [The API key](#the-api-key)).
- With `DELETE_UPLOADS_AFTER = True`, the uploaded PDFs and the batch input
  JSONL are deleted from Mistral's file store once the results are saved. If
  polling stops while the job is still running, they are kept until Section 7
  finishes it. The job's output and error files stay at Mistral, where the
  console shows them.
- The PDFs, the Markdown, the log and the job files stay in `data/` next to
  the notebook. The `.gitignore` keeps `data/` out of git.
- Saved cell outputs show local paths and job IDs, and `.gitignore` does not
  touch them: clear the outputs before you commit the notebook.
- Do not send confidential documents or personal data you are not allowed to
  share.

## Layout

```text
ocr_batch.ipynb                  the notebook
README.md
requirements.txt
LICENSE                          GNU GPL v3.0
.gitignore                       keeps data/, .env and .venv/ out of git
data/                            made by you and the notebook; not in the repository
├── inp_pdf/                     source PDFs (directly here; subfolders are ignored)
├── out_md/                      <stem>_raw.md per PDF
└── logs/
    ├── ocr_batch_log.csv        one row per file, appended across runs
    ├── ocr_batch_request.jsonl  the JSONL sent to the Batch API
    └── ocr_jobs/                one JSON per job, which Section 7 resumes from
```

## AI assistance

I designed this notebook and wrote much of it myself, with help from AI coding
assistants. I reviewed, tested and adjusted what they produced. Parts follow
Mistral's documentation examples ([docs.mistral.ai](https://docs.mistral.ai)).
It is provided as is; see the disclaimer at the top.

## License

[GPL-3.0-only](LICENSE) © 2026 [kodeord](https://github.com/kodeord)

You may use, study, change and share the code. If you pass on copies, changed
or not, they come under the same license, with the source and with the
copyright and license notices kept. There is no warranty: see the disclaimer at
the top, and sections 15 and 16 of the license.
