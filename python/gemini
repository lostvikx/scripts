#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.12"
# dependencies = [
#     "google-genai>=2.28.0",
# ]
# ///

"""Ask the Gemini 3.8 Flash LLM a question and save the response as markdown."""

import argparse
import logging
import os
import re
import sys
from pathlib import Path

from google import genai
from google.genai import types

# This script does no function calling, so silence the SDK's AFC advisory.
logging.getLogger("google_genai").setLevel(logging.ERROR)

MODEL = "gemini-3.8-flash"

# The Gemini 3 family rejects several legacy sampling parameters (temperature,
# top_p, top_k, candidate_count, ...), so we send none and rely on the
# default thinking_level (MEDIUM) instead.
HTTP_OPTIONS = types.HttpOptions(
    timeout=120_000,
    retry_options=types.HttpRetryOptions(
        attempts=5,
        initial_delay=1.0,
        max_delay=8.0,
        http_status_codes=[429, 500, 502, 503, 504],
    ),
)

RESPONSE_RE = re.compile(r"^gemini_response_(\d+)\.md$")


def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        prog="gemini",
        description=f"Ask the {MODEL} LLM a question.",
    )
    parser.add_argument("question", nargs="?", help="A question to ask the LLM.")
    parser.add_argument(
        "-q",
        "--quiet",
        action="store_true",
        help="Suppress the status messages.",
    )
    parser.add_argument(
        "--no-save",
        action="store_true",
        help="Print the response instead of saving it to a file.",
    )
    return parser.parse_args()


def read_env_file(path: Path) -> dict[str, str]:
    """Parse a simple KEY=VALUE file, tolerating `export` prefixes and quotes."""
    values: dict[str, str] = {}
    if not path.is_file():
        return values

    for line in path.read_text().splitlines():
        line = line.removeprefix("export ").strip()
        if not line or line.startswith("#"):
            continue
        name, sep, value = line.partition("=")
        if sep:
            values[name.strip()] = value.strip().strip("'\"")
    return values


def load_api_key() -> str:
    """Read GEMINI_API_KEY from the environment, falling back to ~/.env."""
    key = os.environ.get("GEMINI_API_KEY") or read_env_file(Path.home() / ".env").get(
        "GEMINI_API_KEY"
    )
    if not key:
        print("Error: GEMINI_API_KEY environment variable is not set.")
        print('Please set it using: export GEMINI_API_KEY="YOUR_API_KEY"')
        sys.exit(1)
    return key


def ask_gemini(question: str, api_key: str) -> str:
    """Send the question to Gemini and return the response text."""
    client = genai.Client(api_key=api_key, http_options=HTTP_OPTIONS)
    try:
        response = client.models.generate_content(model=MODEL, contents=question)
    except genai.errors.APIError as err:
        print(f"Error: Gemini API request failed: {err.message or err}")
        sys.exit(1)
    except Exception as err:  # network/transport failures
        print(f"Error: Could not reach the Gemini API: {err}")
        sys.exit(1)

    text = response.text
    if not text or not text.strip():
        print(
            "Error: Could not retrieve a response from Gemini API or response was empty."
        )
        sys.exit(1)

    return text


def next_response_path(directory: Path) -> Path:
    """Return ./gemini_response_NN.md with the lowest free NN, zero-padded to 2."""
    used = set()
    for entry in directory.iterdir():
        match = RESPONSE_RE.match(entry.name)
        if match:
            used.add(int(match.group(1)))

    index = 1
    while index in used:
        index += 1
    return directory / f"gemini_response_{index:02d}.md"


def main() -> None:
    args = parse_args()

    if not args.question:
        print("Error: A question is required.", file=sys.stderr)
        sys.exit(1)

    api_key = load_api_key()

    if not args.quiet:
        print("Generating response...")

    text = ask_gemini(args.question, api_key)

    if args.no_save:
        if not args.quiet:
            print()
        print(text)
        return

    path = next_response_path(Path.cwd())
    path.write_text(text, encoding="utf-8")

    if not args.quiet:
        print(f"Saved to: {path}")


if __name__ == "__main__":
    main()
