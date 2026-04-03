# Reticulo Video Engine

## Install
python3.11 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

## Run
python runner/main.py

## Output
- output.json
- FFmpeg command logged only (dry-run)

## Enable Rendering
Modify renderer to execute FFmpeg command.

## Extend
Add LangChain in chains/ if needed.
