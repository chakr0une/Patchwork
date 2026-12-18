# Patchwork

Patchwork is a command-line AI coding agent. Give it a task in plain language and it can inspect files, read and write files, and run Python scripts in the included calculator project. It sends tool results back to the model so it can continue working and provide a final response.

The agent is useful for small, iterative coding tasks where you want a model to work with a real project directory through a limited set of file and Python tools.

## Features

- Lists files and directories, including file sizes and directory status.
- Reads text files, truncating results beyond 10,000 characters.
- Runs Python files and captures standard output and standard error.
- Writes or overwrites files and creates parent directories when needed.
- Repeats model and tool turns up to 20 iterations.
- Includes a small command-line calculator project as an example workspace.

The agent's tools use `./calculator` as their working directory. File paths supplied to the tools are relative to that directory.

## Requirements

- Python 3.13 or newer.
- [uv](https://docs.astral.sh/uv/) to install dependencies and run commands.
- An OpenRouter API key and an internet connection to use the AI agent.
- A `python` executable available on `PATH` to run Python files through the agent.
- A Unix-like shell for the shell commands below (for example, bash or zsh).

The project dependencies are `openai` 2.44.0 and `python-dotenv` 1.1.0. `uv.lock` pins the full dependency set.

## Installation

1. Install Python 3.13 or newer if it is not already installed.
2. Install uv if needed:

   ```bash
   python -m pip install uv
   ```

3. From the project root, install the locked dependencies:

   ```bash
   uv sync
   ```

4. Create a `.env` file in the project root and add your OpenRouter key:

   ```bash
   printf '%s\n' 'OPENROUTER_API_KEY=your-openrouter-api-key' > .env
   ```

   Replace the sample value with your key. The agent loads this file when it starts.

## Usage

### AI coding agent

Run from the project root:

```bash
uv run main.py "Describe the task you want the agent to do"
```

The prompt is the required positional argument. `--verbose` is the only supported flag; it prints the prompt, token counts, tool arguments, and tool results:

```bash
uv run main.py "Read lorem.txt and summarize it" --verbose
```

The agent uses the OpenRouter endpoint `https://openrouter.ai/api/v1` and the model identifier `openrouter/free`; these are set in `main.py`, not configurable through CLI options. The loop stops when the model returns a response without tool calls, or fails with exit code 1 after 20 iterations.

### Included calculator

The calculator can be run directly without an API key:

```bash
uv run python calculator/main.py "3 + 5"
```

Expressions are whitespace-separated numbers and operators. Supported operators are `+`, `-`, `*`, and `/`. The result is printed as JSON. With no expression, the program prints usage help.

### Function APIs

The tool functions can also be imported and called directly. Each takes `working_directory` as its first argument; paths are relative to it.

```python
get_files_info(working_directory: str, directory: str = ".") -> str
get_file_content(working_directory: str, file_path: str) -> str
run_python_file(
    working_directory: str,
    file_path: str,
    args: list[str] | None = None,
) -> str
write_file(working_directory: str, file_path: str, content: str) -> str
```

For agent integrations, `call_function(tool_call, verbose: bool = False) -> dict` dispatches a model tool-call object and returns an OpenAI-style `tool` message. The declarations sent to the model are in `available_functions` in `call_function.py`.

### Tests and helper scripts

Run the calculator's unit tests from the project root:

```bash
uv run python calculator/tests.py
```

The root-level scripts below are runnable examples that print function results; they are not unittest test suites:

```bash
uv run python test_get_files_info.py
uv run python test_get_file_content.py
uv run python test_run_python_file.py
```

`test_write_file.py` is also runnable, but it overwrites `calculator/lorem.txt` and `calculator/pkg/morelorem.txt`. Run it only if you are comfortable changing those sample files:

```bash
uv run python test_write_file.py
```

## Examples

### 1. Calculate an expression

```bash
uv run python calculator/main.py "3 + 5"
```

Expected output:

```json
{
  "expression": "3 + 5",
  "result": 8
}
```

### 2. Ask the agent to list the calculator files

```bash
uv run main.py "List the files in the calculator project"
```

The agent calls `get_files_info` with the default directory (`.`), then responds with the file and directory listing. File sizes depend on the current contents of the project.

### 3. Read the included text file

```bash
uv run python -c 'from functions.get_file_content import get_file_content; print(get_file_content("calculator", "lorem.txt"))'
```

Expected output:

```text
wait, this isn't lorem ipsum
```

The equivalent agent request is `uv run main.py "Use get_file_content to read lorem.txt"`.

### 4. Run the calculator through the Python-file tool

```bash
uv run python -c 'from functions.run_python_file import run_python_file; print(run_python_file("calculator", "main.py", ["3 + 5"]))'
```

Expected output:

```text
STDOUT: {
  "expression": "3 + 5",
  "result": 8
}
```

### 5. Write a file inside the agent workspace

```bash
uv run python -c 'from functions.write_file import write_file; print(write_file("calculator", "examples/hello.txt", "Hello from Patchwork!"))'
```

Expected output:

```text
Successfully wrote to "examples/hello.txt" (21 characters written)
```

This creates or overwrites `calculator/examples/hello.txt`. The tool rejects paths outside its working directory.

## Configuration

The agent reads this environment variable using `python-dotenv`:

| Variable | Required | Purpose |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | Yes, for the agent | Authenticates requests to OpenRouter. |

Example `.env` file:

```dotenv
OPENROUTER_API_KEY=your-openrouter-api-key
```

`.env` is excluded by `.gitignore`.

The calculator and individual file tools do not require this key. The file-reading limit is set by `MAX_CHARS = 10_000` in `functions/config.py`. The agent's working directory (`./calculator`), OpenRouter base URL, model identifier, and 20-iteration limit are currently fixed in source code.

## Project structure

```text
.
├── main.py                       # Agent CLI and model/tool conversation loop
├── call_function.py              # Tool schemas, dispatch map, and tool-call handler
├── prompts.py                    # System prompt sent to the model
├── .python-version               # Selects Python 3.13 for uv
├── .gitignore                    # Excludes virtual environments and .env
├── pyproject.toml                # Python version and direct dependencies
├── uv.lock                       # Locked dependency versions
├── functions/
│   ├── config.py                 # File read character limit
│   ├── get_files_info.py         # List files and directories
│   ├── get_file_content.py       # Read a file
│   ├── run_python_file.py        # Execute a Python file
│   └── write_file.py             # Write a file
├── test_*.py                     # Runnable examples for the tool functions
└── calculator/
    ├── main.py                   # Calculator CLI
    ├── tests.py                  # Calculator unittest suite
    ├── README.md                 # Existing calculator note
    ├── lorem.txt                 # Sample text file
    └── pkg/
        ├── calculator.py         # Expression parser and arithmetic
        ├── render.py             # JSON result formatting
        └── morelorem.txt         # Additional sample text file
```

## Troubleshooting / FAQ

### `OPENROUTER_API_KEY not found`

Create `.env` in the project root and set `OPENROUTER_API_KEY`, or export that variable in your shell before starting the agent.

### OpenRouter request fails

Check that the key is valid, that the machine can reach OpenRouter, and that the configured `openrouter/free` model is available. The agent needs network access for each model request.

### A tool reports that a path is outside the permitted directory

Agent tool paths are relative to `./calculator`, not the repository root. Use a path such as `main.py` or `pkg/calculator.py`. The tools check that requested paths remain within their working directory.

### A Python file cannot be run

`run_python_file` accepts `.py` files within the working directory, invokes `python`, captures output, and applies a 30-second timeout. Check the file path and extension, and make sure `python` is on `PATH`.

### The agent stops after many tool calls

The agent allows up to 20 model iterations. If it has not produced a final response by then, it prints an error and exits with status 1. Try narrowing the request.

### Calculator prints an error

Use a non-empty expression with spaces between numbers and supported operators, for example `"10 / 2"`. Invalid tokens, incomplete expressions, and division by zero are reported as errors.
