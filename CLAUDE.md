# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Anthropic's Prompt Engineering Interactive Tutorial: a set of Jupyter notebooks that teach prompt engineering through lessons and graded exercises, in three parallel tracks:

- `Anthropic 1P/` — uses the Anthropic Python SDK directly against the Anthropic API.
- `AmazonBedrock/anthropic/` — the same course content adapted for Claude on Amazon Bedrock, called via the Anthropic SDK's Bedrock client.
- `AmazonBedrock/boto3/` — the same content again, called via raw `boto3` `bedrock-runtime` `invoke_model` requests.

There is no application code, build step, or test suite — the "product" is the notebook content itself (lessons, prompts, and grading functions embedded in cells).

## Structure and numbering

Each track has the same chapter sequence, numbered by filename prefix so ordering is directory-listing order:

- `00_Tutorial_How-To.ipynb` — setup: install deps, store API key/model name (and `AWS_REGION` for Bedrock) via IPython's `%store`, define `get_completion()`.
- `01`–`09` — chapters (Basic Prompt Structure → Being Clear and Direct → Assigning Roles → Separating Data and Instructions → Formatting Output and Speaking for Claude → Precognition/Thinking Step by Step → Using Examples/Few-Shot → Avoiding Hallucinations → Complex Prompts from Scratch).
- `10_1`–`10_4` (`10.1`–`10.3` in `Anthropic 1P/`) — appendix: Chaining Prompts, Tool Use, Empirical Performance Evaluations, Search & Retrieval.

When editing one track's chapter, check whether the same fix applies to the corresponding chapter in the other track(s) — content is intentionally duplicated, not shared or generated from a single source.

## Notebook conventions

- Each notebook cell that runs `00_Tutorial_How-To.ipynb` must be executed first in a session; it stores `API_KEY`/`MODEL_NAME` (and `AWS_REGION` for the Bedrock/boto3 track) via `%store` so later notebooks can `%store -r` them, and defines the `get_completion(prompt, system='')` helper every subsequent cell in that track calls.
- Exercises follow a fixed pattern: a `PROMPT` (and sometimes `SYSTEM_PROMPT`) variable the learner edits, a call to `get_completion`, and a local `grade_exercise(text)` function (regex/substring check on the response) whose result is printed — this is the only form of "testing" in this repo.
- Hints and solution text for exercises live outside the notebooks in `AmazonBedrock/utils/hints.py`, imported via `from utils import hints`. `Anthropic 1P/hints.py` exists but is currently empty.
- The Bedrock/boto3 track's `get_completion` builds the request body manually (`anthropic_version`, `messages`, `system`, etc.) and calls `client.invoke_model`; the Anthropic-SDK-based tracks (`Anthropic 1P/`, `AmazonBedrock/anthropic/`) call `client.messages.create(...)` directly.
- Course notebooks use Claude 3 Haiku at `temperature=0.0` for deterministic output.

## Working with notebooks

- Edit `.ipynb` files as JSON (or via a notebook-aware tool) — don't hand-edit cell source as if it were a plain script, since indentation/newlines are stored as JSON string arrays per cell.
- `AmazonBedrock/requirements.txt` pins the Bedrock track's dependencies (`awscli`, `boto3`, `botocore`, `anthropic`); the `Anthropic 1P/` track only needs `pip install anthropic` (done inline in its how-to notebook).
- `AmazonBedrock/cloudformation/workshop-v1-final-cfn.yml` provisions the AWS-side workshop environment for the Bedrock tracks; it is infrastructure setup, not application code.
