# Contributing

Thanks for helping improve Proxy Scraper and Checker. Bug reports, documentation fixes, and focused code changes are welcome.

## Before you start

- For a bug, include the command you ran, your Python version and operating system, and the complete error output. Remove proxy addresses or other sensitive details first.
- For a larger feature or behavior change, open an issue before starting work so the scope can be agreed on.
- Keep pull requests focused and describe the user-facing change, any compatibility impact, and how you checked it.

## Set up locally

Use Python 3.7 or newer. From the repository root, install the runtime and development dependencies:

```bash
python -m pip install -r requirements.txt
python -m pip install -r dev_requirements.txt
```

## Check your changes

Run the linter and confirm both command-line interfaces load:

```bash
python -m flake8 .
python proxyScraper.py --help
python proxyChecker.py --help
```

The CI workflow also runs the scraper and checker against public proxy sources. Those integration steps require network access and can be affected by third-party source availability.

## Open a pull request

1. Create a branch for your change.
2. Make a focused change and run the checks above.
3. Open a pull request against `master`. Summarize the problem and solution, include relevant issue links, and note any checks you could not run.
4. Respond to review feedback and update the pull request until it is ready to merge.

Please do not include live proxy lists, credentials, or other sensitive data in issues or pull requests.
