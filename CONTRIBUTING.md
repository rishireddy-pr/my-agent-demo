# Contributing Guidelines

Thank you for considering contributing to this project! By participating in this project, you agree to abide by the following guidelines:

## How to Contribute

1. **Fork the repository** – Click the "Fork" button at the top right of the repository page.
2. **Clone your fork** –
   ```bash
   git clone https://github.com/<your-username>/my-agent-demo.git
   cd my-agent-demo
   ```
3. **Create a new branch** – Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/awesome-feature
   ```
4. **Make your changes** – Follow the existing code style and add tests if applicable.
5. **Commit your changes** – Write clear, concise commit messages.
   ```bash
   git add .
   git commit -m "Add awesome feature"
   ```
6. **Push to your fork** –
   ```bash
   git push origin feature/awesome-feature
   ```
7. **Open a Pull Request** – Navigate to the original repository and open a PR against the `main` branch. Provide a clear description of your changes and reference any related issues.

## Code Style

- Use **PEP 8** style for Python code.
- Run `flake8` and `black` locally before submitting.
- Keep line length to a maximum of 88 characters.

## Testing

- Write unit tests for new functionality.
- Ensure all tests pass locally:
  ```bash
  pytest
  ```

## Reporting Issues

If you encounter a bug or have a feature request, please open an issue with:
- A clear title.
- A concise description.
- Steps to reproduce (for bugs).
- Expected vs. actual behavior.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

---

Happy coding!