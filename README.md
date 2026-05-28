# Rename-files
A repository containing `rename_files.py`; A Python script for recursively renaming files within a directory tree using a two-column string-replacement mapping file (TXT, CSV, or TSV). Designed for batch renaming scenarios where filenames share a common structure and need to be updated systematically — for example, correcting sample IDs embedded in sequencing output filenames (because these things happen sometimes).


---

 
## Features
- **Recursive directory scan**: Walks (down) all subdirectories and renames matching files in place.
- **Substring replacement**: Replaces any occurrence of the mapping's `WRONG` string within a filename with the `CORRECT` string.
- **Extension filtering**: Only targets files with user-specified extensions (supports double extensions (e.g. `.fastq.gz`)).
- **Auto-detected delimiters**: Mapping file format (TSV, CSV, or whitespace-delimited TXT) is inferred from file extension or content.
- **Rename dependency resolution**: Correctly handles chains and cycles of dependent renames (see [How It Works](#how-it-works))
- **Pre-flight clash detection**: Identifies all conflicts before any files are touched.
- **Dry-run mode**: Prints the full execution plan without making any changes


---

 
## Requirements
- Python 3.10+
- No external dependencies (standard library only)


---

 
## Installation
```bash
git clone https://github.com/<your-username>/rename_files.git
cd rename_files
```

> No installation step is required. Run directly with Python:
 
```bash
python rename_files.py --help
```
 
---


## Usage
```
python rename_files.py -d {DIRECTORY} -m {MAPPING_FILE} --ext EXT[,EXT,...] [options]
```
 
### Required arguments
| Argument | Description |
|---|---|
| `-d` / `--dir` | Root directory to search recursively |
| `-m` / `--map` | Path to two-column mapping file (TXT/CSV/TSV) containing incorrect and correct strings (see below) |
| `--ext` / `--extension` | Comma-delimited list of file extensions to target |
 
### Optional arguments
| Argument | Description |
|---|---|
| `--no-header` | Treat the first row of the mapping file as data (default assumes a header row) |
| `--dry-run` | Print planned renames without making any changes |
| `--log LOG_FILE` | Write log output to a file in addition to stdout |

 
---


## Mapping file format
The mapping file must have two columns:
 
| WRONG | CORRECT |
|---|---|
| `old_string` | `new_string` |
 
- The first column contains the substring to find in filenames
- The second column contains the replacement string
- Rows where `WRONG == CORRECT` are skipped with a warning (self-mappings)
- Duplicate `WRONG` entries log a warning and the last entry wins
- Supported formats: `.tsv` (tab-delimited), `.csv` (comma-delimited), `.txt` (auto-detected)
- A header row is assumed by default; use `--no-header` if the file has none


---


## Examples
**Dry run first (recommended before a live rename):**
```bash
python rename_files.py \
    -d /data/sequencing_run \
    -m sample_map.tsv \
    --ext fastq.gz \
    --dry-run
```
 
**Live rename, writing a log file:**
```bash
python rename_files.py \
    -d /data/sequencing_run \
    -m sample_map.tsv \
    --ext fastq.gz \
    --log rename_$(date +%Y%m%d).log
```

**Multiple extension types, including double extensions:**
```bash
python rename_files.py \
    -d /data/run_output \
    -m mapping.csv \
    --ext fastq.gz,fq,fa,fasta,csv
```


---


## How it works
### Step 1 — Scan
The script walks the target directory recursively and identifies all files matching the specified extensions. For each file, it checks whether any `WRONG` string from the mapping appears in the filename. Files that would not change are noted and skipped.
 
### Step 2 — Dependency resolution
Before any renaming occurs, all prospective renames are modelled as a directed graph (one node per filename, one edge per rename). Three structural cases are resolved:
- **Simple rename**: The target filename is free (does not exist on disk and is not itself being renamed). Executed directly.
- **Chain**: Renaming A requires B's name, but B is also being renamed to C, which is being renamed to a free slot:
    ```
    A → B → C → [free]
    ```
  Resolved by executing in reverse order — C is renamed first, freeing its slot for B, which then frees its slot for A.
- **Cycle**: A closed loop with no free 'end':
    ```
    A → B → C → A
    ```
  Resolved by staging one node to a temporary name (`__rename_tmp_<uuid>__`), unwinding the rest of the chain, then renaming the temporary file to its final destination. No temporary files are left on disk after       execution.
 
- **Unresolvable clash** — the target filename already exists on disk *and* is not itself part of the rename plan (i.e. it is a static file that happens to share the target name). These are logged as errors and skipped.
 
### Step 3 — Execute (or dry-run)
Operations are executed in the resolved order. If any rename fails (e.g. with an OS error) mid-chain, all remaining operations in that directory are aborted to avoid leaving files in a partially-renamed state.

 
---

> Created by Dan Parsons @NHMUK
