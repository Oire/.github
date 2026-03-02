# Contributing to Oire Software

Thank you for your interest in contributing! We welcome bug fixes, documentation improvements, and accessibility enhancements. For new features, please open an issue first so we can discuss the approach before you invest time into it.

## Accessibility requirements

Accessibility is a hard requirement for all contributions. Please read the [Code of Conduct](CODE_OF_CONDUCT.md#accessibility-first) for details. In short:

* All UI code must be usable with screen readers and keyboard navigation.
* Images in issues and PRs must include meaningful alt text.
* Documentation must use proper headings and semantic structure.

If you're unsure whether your change is accessible, ask — we're happy to help.

## How to contribute

1. Fork the repository.
2. Create a branch for your change (`git checkout -b my-fix`).
3. Make your changes and commit them with a clear, descriptive commit message.
4. Push to your fork and open a pull request against `master`.
5. Describe what your PR does and link any related issues.

## Development setup

Our projects primarily use:

* **.NET** (C#) — build with `dotnet build`, test with `dotnet test`.
* **PHP** — dependencies managed with Composer (`composer install`).

Check the individual repository's README for specific setup instructions.

## Code style

* Follow the existing conventions in the codebase you're contributing to.
* For PHP projects, see our [PHP Code Style](https://github.com/Oire/php-code-style) standard.
* For .NET projects, follow the `.editorconfig` in the repository.

## Reporting bugs

Use the **Bug Report** issue template. Include steps to reproduce, expected behavior, and your environment (OS, runtime version, screen reader if applicable).

## Suggesting features

Use the **Feature Request** issue template. Describe the problem or use case, your proposed solution, and any alternatives you've considered.

## License

By contributing, you agree that your contributions will be licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
