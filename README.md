# wtfix

**What The Fix?** Put `wtfix` in front of a command that fails and get the cause and a suggested fix, right in your terminal.

`wtfix` runs your command, catches the error output and sends it to Google Gemini. You get back three things:

1. What broke
2. Why it broke (file, line and the mistake behind it)
3. A command or a corrected snippet to try

If the command succeeds, nothing is sent anywhere.

## Installation

You need Python 3.9 or newer.

```bash
git clone https://github.com/erenbezgin/wtfix.git
cd wtfix
pip install .
```

## Set your API key

Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey) and set it as an environment variable.

```bash
# Linux / macOS
export GEMINI_API_KEY="your-key-here"
```

```powershell
# Windows PowerShell
$env:GEMINI_API_KEY = "your-key-here"
```

## Usage

Run a command through `wtfix`:

```bash
wtfix python app.py
wtfix npm run build
wtfix go build ./...
```

Or pipe in an error you already have:

```bash
cat error.log | wtfix
python app.py 2>&1 | wtfix
```

`wtfix` exits with the same code as the command it ran.

## Good to know

- **Privacy:** the error output is sent to the Gemini API. Check it for passwords, tokens or private paths before using `wtfix` on sensitive projects.
- **Language:** the section headings in the answer are currently in Turkish.
- **Model:** the default is `gemini-2.5-flash`. If the API says the model is not available, change `MODEL_ID` in `wtfix/cli.py` to a current Gemini model.
- **stderr only:** when you wrap a command, only its stderr is analyzed. If a tool prints its errors to stdout, use the pipe form.
- **Suggestions can be wrong:** read a suggested command before you run it.

## Built with

[Typer](https://typer.tiangolo.com/), [Rich](https://rich.readthedocs.io/) and the [Google Gen AI SDK](https://github.com/googleapis/python-genai).

## License

[MIT](LICENSE)
