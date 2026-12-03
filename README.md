# wordlist_forge.py

A streaming Python wordlist generator that enforces a **minimum of 10 crore (`100,000,000`)** generated passwords and combinations by default (`TEN_CRORE = 100_000_000`), combining interactive user details with a base wordlist such as `rockyou.txt`.

## Disclaimer

Use this tool strictly on systems, lab environments, or accounts where you have explicit written authorization to test password strength or perform security assessments. Unauthorized access or testing is illegal and unethical.

## Key Features

* **Locked 10-Crore Minimum (`100,000,000`):** Sets `MIN_PASSWORDS_DEFAULT` and `MIN_COMBINATIONS_DEFAULT` to `100_000_000` (10 crore) and floors any lower flag value at `100,000,000`.
* **Interactive Context Prompts:** Collects comma-separated keywords/names/tags, years/PINs/lucky numbers, and preferred symbols at runtime, expanding terms across casing variants and common leetspeak (`@`, `3`, `1`, `0`, `$`, `7`).
* **Four-Phase Streaming & Combination Loop:**
  1. Emits direct context seeds built from your interactive details.
  2. Pairs `rockyou.txt` entries with context seeds and symbols.
  3. Generates underscore-joined `rockyou.txt` and extended seed combinations if needed.
  4. Runs a deterministic numbered combination loop (`pass_num`) if `rockyou.txt` is shorter or absent so the `100,000,000` minimum is always reached.
* **Bounded Memory & Buffered Output:** Streams `rockyou.txt` line-by-line, uses a `1 MB` file buffer, flushes every `50,000` lines (`DEFAULT_FLUSH_SIZE`), and reports throughput every `5,000,000` lines.

## Requirements

* **Python:** Python 3.10+ (uses standard library modules only: `argparse`, `itertools`, `pathlib`, `sys`, `time`).
* **Base Wordlist:** Optional `rockyou.txt` (if absent, generation falls back to context seed combinations up to the `100,000,000` minimum).
* **Disk Space:** Plan for roughly **0.9 GB to 1.4+ GB** of free disk space for `100,000,000` lines depending on average password length and line endings (`\n` vs. `\r\n`), plus extra headroom on the target drive.

## Usage

### Run with Default 10-Crore (`100,000,000`) Minimum

```bash
python3 wordlist_forge.py --rockyou rockyou.txt --output combined_10cr.txt