# Simple Banking App

Small Python practice script I built in Google Colab to test basic banking operations and print a transaction statement table using `pandas`.

## What it does
- Starts with a ₹1000 opening balance
- Lets you check balance, deposit money, withdraw money, and view a statement table
- Warns when a withdrawal is ₹5000 or more
- Stops when you enter `5`

## How I ran it
Opened `simple_banking_app.ipynb` in Google Colab, ran the cell, and typed menu choices (`1`–`5`) in the prompt.

## Things I noticed / might add later
- Right now data resets when the notebook stops running, so saving to a `.csv` file would be a good next step.
- Need to handle non-number inputs cleanly if someone types text instead of an amount.
