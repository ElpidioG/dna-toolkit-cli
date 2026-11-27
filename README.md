# DNA Toolkit CLI

A menu-driven terminal app: paste a DNA sequence and choose what to do with it.

**Status:** in progress · Level 1 · Pure Python · Project 1 of my [bioinformatics portfolio](https://github.com/ElpidioG?tab=repositories)

## Features

- [ ] Validate input (only A, C, G, T) with clear error messages
- [ ] Count each nucleotide and show GC content (%)
- [ ] Complement, reverse complement and RNA transcription
- [ ] Session history of analyzed sequences
- [ ] pytest tests for every function

## Tech stack

- Python 3 (standard library only)
- pytest

**Concepts:** Strings, dictionaries, functions, input validation, unit testing

## Run locally

```bash
git clone https://github.com/ElpidioG/dna-toolkit-cli.git
cd dna-toolkit-cli
pip install -r requirements.txt
python main.py
```

Run the tests with `pytest`.

## Project structure

```
dna-toolkit-cli/
├── main.py             # CLI entry point
├── tests/              # pytest tests
├── requirements.txt
└── README.md
```

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
