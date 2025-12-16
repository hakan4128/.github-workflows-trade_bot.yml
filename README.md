# .github-workflows-trade_bot.yml
name: Trade Bot Schedule

on:
  schedule:
    - cron: '*/5 * * * *'  # Her 5 dakikada bir
  workflow_dispatch:  # Manuel çalıştırmak için

jobs:
  run-trade-bot:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repo
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.12'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install yfinance requests python-telegram-bot==20.3 pandas

      - name: Run Trade Bot
        run: |
          python trade_bot.py
Commit mesajı yaz: Add workflow for trade bot
