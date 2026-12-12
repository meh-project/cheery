# cheery

`cheery` is a command-line scanner for vetting directory hierarchies and public Git repositories for hardcoded secrets, credential files, Git hygiene gaps, and common LLM information leaks.

It redacts all matched secrets in terminal and JSON output, suppresses common false positives (placeholders, documentation examples, and cryptographic test vectors such as Wycheproof), offers interactive fixes where safe, and prints concrete manual remediation steps for everything else.

## Features

- **Secret detection**: AWS, Anthropic, OpenAI, Google/Gemini, GitHub, GitLab, Stripe live keys, Slack tokens and webhooks, Discord webhooks, npm, PyPI, SendGrid, Hugging Face, JWTs, embedded URL/database credentials, PEM private keys, generic secret assignments, and context-aware high-entropy literals.
- **LLM slip-ups & information leaks**: Hardcoded local home paths (`/Users/<name>/`, `/home/<name>/`, `C:\Users\<name>\`), internal hostnames, disabled TLS verification, full environment dumps (`process.env`, `os.environ`), plus optional `--strict` checks for private RFC 1918 IPs and email addresses.
- **Sensitive files & Git hygiene**: Detects `.env*`, SSH keys, `.pem`/`.key`/keystores, credential stores, Terraform state, and SQLite files; flags sensitive files that are tracked in Git or missing from `.gitignore`.
- **Public Git repository scanning**: Pass a GitHub link or plain Git URL (`https://github.com/owner/repo`, `https://github.com/owner/repo/tree/branch`, `git@...`) to shallow-clone into a temporary directory, scan, and clean up automatically.
- **False-positive control**: Built-in awareness of Wycheproof/KAT cryptographic test vectors and common synthetic placeholders, plus `.cheeryignore` and inline `cheery:ignore [RULE-ID]` comments.
- **Interactive fixing & guidance**: `--fix` (and `--dry-run`) can append patterns to `.gitignore`, untrack sensitive files (`git rm --cached`), generate sanitised `.env.example` files, and replace hardcoded home paths or generic secret literals. Non-auto-fixable issues include provider-specific rotation and Git history remediation steps.

## Build & Test

```sh
mehc build
mehc test -v scan
```

## Usage

```sh
# Scan the current directory
./cheery

# Scan a specific path or public Git repository
./cheery ./path/to/project
./cheery https://github.com/owner/repo

# Preview automatic fixes without modifying files
./cheery --dry-run .

# Interactively apply available fixes
./cheery --fix .

# Machine-readable JSON output for CI
./cheery --json --fail-on high .

# Include cryptographic test vectors / test fixtures and stricter heuristics
./cheery --include-tests --strict .
```

### Options

| Flag | Description |
| --- | --- |
| `-f, --fix` | Offer to apply available automatic fixes interactively |
| `-n, --dry-run` | Preview automatic fixes without modifying files |
| `-y, --yes` | Apply automatic fixes without prompting (with `--fix`) |
| `-j, --json` | Output scan results as JSON |
| `-s, --strict` | Enable stricter heuristics (private IPs, emails, lower entropy threshold) |
| `-t, --include-tests` | Include test fixtures and cryptographic test vectors (e.g. Wycheproof) |
| `-G, --no-git` | Skip Git tracked and untracked file hygiene checks |
| `-m, --min-severity` | Minimum severity to report (`info`, `low`, `medium`, `high`, `critical`; default `low`) |
| `-F, --fail-on` | Minimum severity for non-zero exit code (`info`..`critical`, or `none`; default `low`) |
| `-C, --no-color` | Disable ANSI colours in terminal output |
| `-V, --version` | Print version and exit |

### Suppressing False Positives

- **Inline**: Add `cheery:ignore` (all rules) or `cheery:ignore RULE-ID` on the flagged line or the line immediately above it.
- **Directory/file patterns**: Create a `.cheeryignore` file in the scan root with one path, directory (`testdata/`), or glob pattern per line.

## Install & Package

```sh
mehc install --prefix /usr/local
mehc package
```
