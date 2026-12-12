# Open Type Faster

Terminal typing trainer. Tracks WPM, accuracy, and suggests words to practice.

## Setup

```bash
pip install -r requirements.txt
```

**Workshop / China-hosted environments:** PyPI is not reachable from there, so plain
`pip install` hangs. Do not retry it with longer timeouts. Install through the mirror instead:

```bash
pip install -i https://mirrors.aliyun.com/pypi/simple/ --trusted-host mirrors.aliyun.com \
  --break-system-packages -r requirements.txt
```

The dependencies (`rich`, `typer`, `readchar`, `pytest`) may already be installed; check with
`python3 -c "import rich, typer, readchar"` before installing anything.

## Run

```bash
python3 main.py                          # 25-word test (default)
python3 main.py --words 50               # custom word count
python3 main.py --time 60                # 60-second timed test
python3 main.py --difficulty hard        # easy | medium | hard | mixed
python3 main.py --mode practice          # focus on your weak words
python3 main.py history                  # last 10 sessions
python3 main.py stats                    # all-time stats
```

## Tests

```bash
python3 -m pytest tests/
```
