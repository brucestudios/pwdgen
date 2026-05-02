# pwdgen

A simple, secure password generator written in Python.

## Features

- Generate cryptographically secure random passwords
- Customizable length and character sets
- Option to exclude ambiguous characters
- Command-line interface for easy use
- No dependencies beyond Python standard library

## Installation

```bash
git clone https://github.com/brucestudios/pwdgen.git
cd pwdgen
```

## Usage

```bash
# Generate a password of default length (16)
python pwdgen.py

# Generate a password of specific length
python pwdgen.py -l 32

# Exclude ambiguous characters (0, O, 1, l, I)
python pwdgen.py --no-ambiguous

# Include only letters and numbers
python pwdgen.py --letters-only

# Include special characters
python pwdgen.py --special
```

## Options

- `-l, --length`: Password length (default: 16)
- `--no-ambiguous`: Exclude ambiguous characters
- `--letters-only`: Generate only letters (both cases)
- `--numbers-only`: Generate only numbers
- `--special`: Include special characters
- `--help`: Show help message

## Example Outputs

```
$ python pwdgen.py
xK9#mP2$qW8@nL5*

$ python pwdgen.py -l 20 --no-ambiguous
Tr8gH2bV9qW3eR5tY7uI

$ python pwdgen.py --special --length 12
!aB3#dF9$hJk%
```

## Security

This password generator uses Python's `secrets` module, which is designed for cryptographic purposes. The random numbers generated are suitable for managing data such as passwords, account authentication, security tokens, and related secrets.

## License

MIT

## Author

brucestudios