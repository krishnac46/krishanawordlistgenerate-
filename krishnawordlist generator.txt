#!/usr/bin/env python3
"""
wordlist_forge.py
Enforces a minimum of 10 crore (100,000,000) generated passwords/combinations
by default, combining interactive user details with a base wordlist (e.g., rockyou.txt).
"""

import argparse
import itertools
from pathlib import Path
import sys
import time

# 10 crore = 100,000,000 (enforced minimum by default)
TEN_CRORE = 100_000_000
MIN_PASSWORDS_DEFAULT = TEN_CRORE
MIN_COMBINATIONS_DEFAULT = TEN_CRORE
DEFAULT_FLUSH_SIZE = 50_000

COMMON_SYMBOLS = ["", "!", "@", "#", "$", "_", "."]
COMMON_SUFFIXES = ["", "1", "123", "1234", "2024", "2025", "2026", "2027", "2028", "01", "99"]

LEET_MAP = str.maketrans({
    "a": "@",
    "e": "3",
    "i": "1",
    "o": "0",
    "s": "$",
    "t": "7",
})


def prompt_list(label: str, fallback: list[str] | None = None) -> list[str]:
    raw = input(f"{label} (comma-separated): ").strip()
    items = [part.strip() for part in raw.split(",") if part.strip()]
    if not items and fallback:
        return fallback
    return items


def collect_interactive_details() -> tuple[list[str], list[str], list[str]]:
    print("\n--- Enter Additional Details (Minimum Output: 10 Crore / 100,000,000 Passwords & Combinations) ---")
    keywords = prompt_list(
        "Keywords / names / tags / orgs / places",
        fallback=["admin", "user", "pass", "login"],
    )
    numbers = prompt_list(
        "Years / PINs / lucky numbers",
        fallback=["2025", "2026", "123", "007"],
    )
    symbols = prompt_list(
        "Preferred symbols",
        fallback=COMMON_SYMBOLS,
    )
    if "" not in symbols:
        symbols = [""] + symbols
    return keywords, numbers, symbols


def term_variants(term: str) -> list[str]:
    base = term.strip()
    if not base:
        return []
    candidates = {
        base,
        base.lower(),
        base.upper(),
        base.capitalize(),
        base.lower().translate(LEET_MAP),
    }
    return [c for c in candidates if c]


def build_context_seeds(keywords: list[str], numbers: list[str], symbols: list[str]) -> list[str]:
    """Builds a bounded set of high-signal combinations from user-supplied details."""
    seen: set[str] = set()
    seeds: list[str] = []

    def add(val: str) -> None:
        if val and val not in seen and len(seen) < 250_000:
            seen.add(val)
            seeds.append(val)

    expanded_kw: list[str] = []
    for kw in keywords:
        expanded_kw.extend(term_variants(kw))

    num_pool = list(dict.fromkeys(numbers + COMMON_SUFFIXES))

    # Single keyword + number + symbol combinations
    for kw in expanded_kw:
        add(kw)
        for num in num_pool:
            add(f"{kw}{num}")
            add(f"{num}{kw}")
            for sym in symbols:
                add(f"{kw}{num}{sym}")
                add(f"{kw}{sym}{num}")
                add(f"{sym}{kw}{num}")

    # Pairwise keyword combinations
    for first, second in itertools.permutations(expanded_kw[:12], 2):
        add(f"{first}{second}")
        for sym in symbols[:4]:
            add(f"{first}{sym}{second}")
        for num in num_pool[:6]:
            add(f"{first}{second}{num}")

    return seeds


def iter_rockyou_lines(rockyou_path: Path):
    with rockyou_path.open("r", encoding="utf-8", errors="ignore") as handle:
        for line in handle:
            word = line.rstrip("\r\n")
            if word:
                yield word


def stream_combinations(
    rockyou_path: Path,
    output_path: Path,
    seeds: list[str],
    symbols: list[str],
    min_passwords: int = MIN_PASSWORDS_DEFAULT,
    min_combinations: int = MIN_COMBINATIONS_DEFAULT,
    flush_size: int = DEFAULT_FLUSH_SIZE,
) -> int:
    # Enforce 10 crore (100,000,000) floor on both passwords and combinations
    target_count = max(TEN_CRORE, min_passwords, min_combinations)
    written = 0
    buffer: list[str] = []
    start_time = time.monotonic()

    output_path.parent.mkdir(parents=True, exist_ok=True)

    def flush_buffer(fh) -> None:
        nonlocal buffer
        if buffer:
            fh.write("\n".join(buffer) + "\n")
            buffer = []

    def emit(candidate: str, fh) -> bool:
        nonlocal written
        if written >= target_count:
            return False
        buffer.append(candidate)
        written += 1
        if len(buffer) >= flush_size:
            flush_buffer(fh)
            if written % 5_000_000 == 0:
                elapsed = max(time.monotonic() - start_time, 0.001)
                rate = int(written / elapsed)
                print(f"[+] Written: {written:,} / {target_count:,} ({rate:,} lines/sec)")
        return True

    has_rockyou = rockyou_path.exists()
    active_seeds = seeds if seeds else ["pass", "user", "admin", "2026"]
    active_syms = symbols if symbols else COMMON_SYMBOLS

    with output_path.open("w", encoding="utf-8", buffering=1024 * 1024) as out_fh:
        # Phase 1: Direct interactive context combinations
        for seed in active_seeds:
            if not emit(seed, out_fh):
                break

        # Phase 2: Combine rockyou.txt entries with context seeds and symbols
        if written < target_count and has_rockyou:
            seed_slice = active_seeds[:2000]
            sym_slice = [s for s in active_syms[:6] if s]

            for word in iter_rockyou_lines(rockyou_path):
                if not emit(word, out_fh):
                    break
                for seed in seed_slice:
                    if not emit(f"{word}{seed}", out_fh):
                        break
                    if not emit(f"{seed}{word}", out_fh):
                        break
                if written >= target_count:
                    break
                for sym in sym_slice:
                    if not emit(f"{word}{sym}", out_fh):
                        break
                if written >= target_count:
                    break

        # Phase 3: Extended seed + rockyou combinations if still below target_count
        if written < target_count and has_rockyou:
            extended_seeds = active_seeds[2000:25000] or active_seeds
            for word in iter_rockyou_lines(rockyou_path):
                for seed in extended_seeds:
                    if not emit(f"{word}_{seed}", out_fh):
                        break
                    if not emit(f"{seed}_{word}", out_fh):
                        break
                if written >= target_count:
                    break

        # Phase 4: Deterministic multi-pass combination loop so minimum 10 crore is always met
        pass_num = 1
        while written < target_count:
            if has_rockyou:
                for word in iter_rockyou_lines(rockyou_path):
                    for seed in active_seeds[:500]:
                        if not emit(f"{word}{seed}{pass_num}", out_fh):
                            break
                    if written >= target_count:
                        break
            else:
                for first, second in itertools.product(active_seeds[:500], repeat=2):
                    if not emit(f"{first}{second}{pass_num}", out_fh):
                        break
            pass_num += 1

        flush_buffer(out_fh)

    return written


def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Generate a minimum of 10 crore (100,000,000) passwords and combinations."
    )
    parser.add_argument(
        "-r", "--rockyou",
        type=Path,
        default=Path("rockyou.txt"),
        help="Path to rockyou.txt (default: ./rockyou.txt)",
    )
    parser.add_argument(
        "-o", "--output",
        type=Path,
        default=Path("combined_10cr.txt"),
        help="Output wordlist path (default: ./combined_10cr.txt)",
    )
    parser.add_argument(
        "--min-passwords",
        type=int,
        default=MIN_PASSWORDS_DEFAULT,
        help="Minimum number of passwords to generate (default & floor: 100000000 / 10 crore)",
    )
    parser.add_argument(
        "--min-combinations",
        type=int,
        default=MIN_COMBINATIONS_DEFAULT,
        help="Minimum number of combinations to generate (default & floor: 100000000 / 10 crore)",
    )
    return parser.parse_args()


def main() -> int:
    args = parse_args()
    effective_target = max(TEN_CRORE, args.min_passwords, args.min_combinations)

    if args.min_passwords < TEN_CRORE or args.min_combinations < TEN_CRORE:
        print(
            f"[!] Minimum count is locked at 10 crore ({TEN_CRORE:,}). Using {effective_target:,}.",
            file=sys.stderr,
        )

    keywords, numbers, symbols = collect_interactive_details()
    seeds = build_context_seeds(keywords, numbers, symbols)
    print(f"[*] Minimum target: {effective_target:,} | Built {len(seeds):,} context seeds.")

    total = stream_combinations(
        rockyou_path=args.rockyou,
        output_path=args.output,
        seeds=seeds,
        symbols=symbols,
        min_passwords=args.min_passwords,
        min_combinations=args.min_combinations,
    )
    print(f"[✓] Done. Wrote {total:,} entries to {args.output}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())