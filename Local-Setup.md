
# Local Setup

## Prerequisites

Browser Use requires Python 3.11 or higher. We recommend using [uv](https://docs.astral.sh/uv/) for Python environment management.

```bash
git clone https://github.com/browser-use/browser-use
cd browser-use

# create a virtual environment, activate it, and install dependencies
uv venv --python 3.11
source .venv/bin/activate
uv sync
```

## Configuration

Set up your environment variables:

```bash
# Copy the example environment file into place and put in your LLM API keys.
cp .env.example .env
# open .env in your editor
```
```bash
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
```

> [!NOTE]
> You can use any LLM model supported by LangChain. See [LangChain Models](/customize/langchain-models) for available options and their specific API key requirements.

## Development

After setup, you can:

- Run tests with `pytest`
- Build the package with `hatch build`
- Try the examples in the `examples/` directory (e.g. `python ./examples/use-cases/google_sheets.py`)

## Getting Help

If you run into any issues:

1. Check our [GitHub Issues](https://github.com/browser-use/browser-use/issues)
2. Join our [Discord community](https://link.browser-use.com/discord) for support