# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains **Anthropic's Prompt Engineering Interactive Tutorial** - a comprehensive, hands-on course teaching prompt engineering techniques with Claude through Jupyter notebooks. The course progresses from beginner to advanced topics across 9 chapters plus an appendix.

There is also a [Google Sheets version](https://docs.google.com/spreadsheets/d/19jzLgRruG9kjUQNKtCg1ZjdD6l6weA6qRXG5zLIAhC8/edit?usp=sharing) of this tutorial that is more user-friendly. An [answer key](https://docs.google.com/spreadsheets/d/1jIxjzUWG-6xBVIa2ay6yDpLyeuOh_hR_ZB75a47KX_E/edit?usp=sharing) is also available.

## Repository Structure

The repository contains **three different versions** of the same tutorial, each using different API approaches:

### 1. `Anthropic 1P/` - Direct Anthropic API
- Uses the Anthropic Python SDK directly
- Requires an Anthropic API key from the [Anthropic Console](https://console.anthropic.com/)
- Dependencies: `anthropic` package
- Setup: Users must manually set their API key in `00_Tutorial_How-To.ipynb`

### 2. `AmazonBedrock/anthropic/` - Bedrock with Anthropic SDK
- Uses Amazon Bedrock via the `AnthropicBedrock` client
- Requires AWS credentials and Bedrock access
- Dependencies: See `AmazonBedrock/requirements.txt`
- Setup: Run `AmazonBedrock/anthropic/00_Tutorial_How-To.ipynb` first

### 3. `AmazonBedrock/boto3/` - Bedrock with boto3
- Uses Amazon Bedrock via native boto3 SDK
- Requires AWS credentials and Bedrock access
- Dependencies: See `AmazonBedrock/requirements.txt`
- Setup: Run `AmazonBedrock/boto3/00_Tutorial_How-To.ipynb` first

### Supporting Directories
- `AmazonBedrock/utils/`: Contains `hints.py` with hint strings for exercises
- `AmazonBedrock/cloudformation/`: CloudFormation template for AWS deployment

## Tutorial Structure

Chapters are numbered and should be completed in order:

**Beginner:**
- Chapter 1: Basic Prompt Structure
- Chapter 2: Being Clear and Direct
- Chapter 3: Assigning Roles

**Intermediate:**
- Chapter 4: Separating Data from Instructions
- Chapter 5: Formatting Output & Speaking for Claude
- Chapter 6: Precognition (Thinking Step by Step)
- Chapter 7: Using Examples (Few-Shot Prompting)

**Advanced:**
- Chapter 8: Avoiding Hallucinations
- Chapter 9: Complex Prompts from Scratch (Industry Use Cases)

**Appendix:**
- 10.1: Chaining Prompts
- 10.2: Tool Use
- 10.3: Empirical Performance Evaluations (Bedrock) / Search & Retrieval (1P)
- 10.4: Search and Retrieval (Bedrock only)

## Working with the Tutorial

### Setup for Anthropic 1P Version
```bash
pip install anthropic
```
Then edit `Anthropic 1P/00_Tutorial_How-To.ipynb` to add your API key and run all cells.

### Setup for AmazonBedrock Version
```bash
cd AmazonBedrock
pip install -r requirements.txt
```
Then run `AmazonBedrock/anthropic/00_Tutorial_How-To.ipynb` or `AmazonBedrock/boto3/00_Tutorial_How-To.ipynb` to configure AWS region and model settings.

### Common Workflow
1. Each version requires running the `00_Tutorial_How-To.ipynb` notebook first to set up environment variables (`%store` magic)
2. Work through numbered notebooks sequentially (01, 02, 03, etc.)
3. Each notebook has lesson content, exercises, and an "Example Playground" area
4. Use `Shift + Enter` to execute cells
5. The tutorial uses Claude 3 Haiku with temperature 0 for deterministic results

### Helper Functions
All tutorial notebooks use a `get_completion()` helper function that:
- Sends prompts to Claude via the Messages API
- Returns Claude's text response
- Uses consistent settings (max_tokens=2000, temperature=0.0)

**Anthropic 1P signature:**
```python
def get_completion(prompt: str)
```

**Bedrock signature:**
```python
def get_completion(prompt, system='')
```

## Key Architecture Notes

### Model Configuration
- Default model: `claude-3-haiku-20240307` (1P) or `anthropic.claude-3-haiku-20240307-v1:0` (Bedrock)
- Model name stored via IPython `%store` magic and shared across notebooks
- Temperature set to 0.0 for reproducibility in educational context

### Exercise Structure
- Exercises use grading functions to check for specific keywords or patterns
- Hints available in `AmazonBedrock/utils/hints.py` as strings (e.g., `exercise_1_1_hint`)
- Exercises use variable substitution patterns like `{TOPIC}`, `{QUESTION}`, `{EMAIL}`, etc.

### Bedrock-Specific Details
- AWS region dynamically detected via `boto3.Session()`
- Region and model name stored with `%store` for cross-notebook persistence
- Two client options: `AnthropicBedrock` (from `anthropic` package) or native `boto3`

## Contributing

This repository follows AWS open source contribution guidelines. See `AmazonBedrock/CONTRIBUTING.md` for details:
- Work against the latest source on `main` branch
- Check for existing issues/PRs before starting
- Ensure local tests pass
- Use clear commit messages
- Follow the [Amazon Open Source Code of Conduct](https://aws.github.io/code-of-conduct)
