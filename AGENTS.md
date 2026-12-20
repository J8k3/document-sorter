# AGENTS.md (document-sorter)

Read the workspace root `AGENTS.md` first, including its C#/.NET section. This file covers what is specific to this repo. The repo is public.

## What this is

`dcsrt`, a PDF classifier (2019): it extracts text from scanned PDFs, matches it against keyword rules in a Codex JSON file and moves each file to its rule's destination folder. A `training` mode suggests keywords from sample documents. `dcsrt-viewer` is a Windows Forms front end for testing rules against single documents. Usage is in `README.md`.

## Layout

| Folder | What it is | Target |
|---|---|---|
| `dcsrt` | The CLI (`analysis` default verb, `training`) | `net10.0` |
| `dcsrt-viewer` | Windows Forms viewer, references `dcsrt` | `net10.0-windows` |
| `dcsrt.Tests` | NUnit tests, with `Resources/typographic_terms.pdf` | `net10.0` |

- Text extraction uses iText 9 (`itext`, `itext.bouncy-castle-adapter`); fuzzy matching uses FuzzySharp, spelling correction SymSpell (`frequency_dictionary_en_82_765.txt`), stemming Annytab.Stemmer, logging NLog, timing MiniProfiler.
- `dcsrt/Properties/itextkey.xml` is git-ignored and copied to the output if present. It is a license key file: never commit it.
- `dcsrt/exiftool.exe` (Windows binary) is tracked and copied to the output; `example_exiftool.cmd` shows how it was used to tag scans.
- `Directory.Build.props` sets the version, company and copyright for all projects.
- The `packages.config` files in `dcsrt-viewer` and `dcsrt.Tests` are leftovers from the old net48 projects; the SDK projects use `PackageReference` and ignore them.
- Paths in the README and examples are Windows paths; the tool itself is cross-platform apart from the viewer.

## Building and testing

Needs the .NET 10 SDK. On macOS or Linux, the viewer needs Windows targeting turned on. On the share, build with `-m:1`: a parallel build fails with an SMB file lock on `dcsrt.dll` (MSB3248).

```
dotnet build dcsrt.sln -c Release -m:1 -p:EnableWindowsTargeting=true
dotnet test dcsrt.Tests/dcsrt.Tests.csproj -c Release --no-build
```

Verified on macOS (2026-12-20): the solution builds with 0 warnings, and `dotnet dcsrt.dll --help` lists the `analysis` and `training` verbs. 48 of 50 tests pass on macOS: `FileAnalysisResponse_DestinationFilePath_BuildsCorrectPath` and `ExtractTextFromPDFTest` use Windows path separators and fail on any non-Windows machine (workspace item 24n). All 50 pass on Windows.

CI (`.github/workflows/dotnet-desktop.yml`, windows-latest, .NET 10.0.x, Debug and Release) restores, builds `dcsrt.sln` and runs the tests on pushes and pull requests to `main`. That is the authoritative test run.

## Landing and releases

- Default branch `main`. Work on a branch, open a PR, merge after CI is green.
- There are no releases. If one is ever published, its assets must carry a GitHub artifact attestation as the root `AGENTS.md` describes, and tag only when I say so.
