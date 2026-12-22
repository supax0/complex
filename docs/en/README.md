<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# complex

**Mathematical functions of complex numbers**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The standard library provides the complex number type and its arithmetic. This package adds the functions that work on it, from the modulus to powers and trigonometry.

## Features

- Modulus, argument, polar form and inverse
- Exponential, logarithm, square root and powers
- Sine and cosine
- Approximate comparison, and tests for finite and not-a-number values
- The modulus does not overflow for large components

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add complex
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `complex` | `مركب` | The functions, over 64-bit floating-point components |

## Notes

- The logarithm and square root use the principal branch, cut along the negative real axis.

## License

[MIT](../../LICENSE)
