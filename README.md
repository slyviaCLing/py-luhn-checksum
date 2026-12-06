# Luhn checksum validate/generate

```
luhn.py
```
Run the Python Luhn Checksum test next to the implementation for concrete examples.

Validate and generate Luhn check digits (cards, IDs) — pure, dependency-free.

Python Luhn Checksum uses only the python standard library; there is no service or dependency to install.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: the call is a single HTTPS call inside `luhn.py`, and `python3` is the only tooling involved. For a luhn example that is the entire dependency story.
