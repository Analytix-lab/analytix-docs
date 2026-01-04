# Contributing to AnalytiX

Thank you for your interest in contributing to AnalytiX!

## How to Contribute

### Reporting Bugs

When reporting bugs, please include:

1. **Clear Description:** What happened vs. what you expected
2. **Steps to Reproduce:** Detailed steps to trigger the bug
3. **Environment:** Browser/OS, SDK version, network (mainnet/devnet)
4. **Screenshots/Logs:** Visual evidence or error logs
5. **Severity:** Impact assessment (critical, high, medium, low)

**Where to Report:**
- GitHub Issues for code-related bugs
- support@analytix.io for urgent security issues
- Discord for quick questions

**Bug Report Template:**
```
**Description:**
[Clear description of the bug]

**Steps to Reproduce:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Expected Behavior:**
[What should happen]

**Actual Behavior:**
[What actually happens]

**Environment:**
- SDK Version: [version]
- Network: [mainnet/devnet]
- Browser/OS: [details]

**Additional Context:**
[Screenshots, logs, etc.]
```

### Suggesting Features

Feature suggestions are welcome:

1. **Check Existing Issues:** Search for similar suggestions first
2. **Create Issue:** Use the "Feature Request" template
3. **Provide Context:** Explain the problem it solves
4. **Describe Solution:** How you envision it working
5. **Discuss:** Engage with community feedback

**Feature Request Template:**
```
**Problem:**
[What problem does this solve?]

**Proposed Solution:**
[How should it work?]

**Alternatives Considered:**
[Other approaches you've thought about]

**Additional Context:**
[Use cases, examples, etc.]
```

### Code Contributions

**Getting Started:**
1. Check existing issues and pull requests
2. Discuss major changes in an issue first
3. Fork the repository
4. Create a feature branch
5. Make your changes
6. Add tests
7. Submit pull request

**Code Standards:**
- Follow existing code style
- Write clear, self-documenting code
- Add comments for complex logic
- Maintain test coverage
- Update documentation

**Pull Request Requirements:**
- Clear description of changes
- Link to related issues
- Tests added/updated
- Documentation updated
- No breaking changes (or clearly documented)

### Documentation

Documentation improvements are highly valued:

**Types of Contributions:**
- Fix typos and errors
- Clarify unclear sections
- Add missing information
- Improve examples
- Translate to other languages

**Documentation Standards:**
- Clear, concise writing
- Code examples where applicable
- Keep formatting consistent
- Update related sections

**Where to Contribute:**
- This repository (markdown files)
- API documentation
- SDK documentation
- Tutorials and guides

## Development Setup

### Prerequisites

**Required:**
- Node.js 18+ (for JavaScript/TypeScript)
- Python 3.9+ (for Python SDK)
- Rust 1.70+ (for Rust SDK)
- Git
- Solana CLI tools (for on-chain development)

**Recommended:**
- Docker (for local development)
- VS Code or preferred IDE
- Solana wallet for testing

### Installation

**Clone the repository:**
```bash
git clone https://github.com/analytix/protocol.git
cd protocol
```

**JavaScript/TypeScript:**
```bash
npm install
# or
yarn install
```

**Python:**
```bash
pip install -r requirements.txt
# or
pipenv install
```

**Rust:**
```bash
cargo build
```

**Environment Setup:**
```bash
cp .env.example .env
# Edit .env with your configuration
```

### Running Tests

**JavaScript/TypeScript:**
```bash
npm test
# or
yarn test
```

**Python:**
```bash
pytest
# or
python -m pytest
```

**Rust:**
```bash
cargo test
```

**Test Coverage:**
```bash
# JavaScript
npm run test:coverage

# Python
pytest --cov

# Rust
cargo tarpaulin
```

## Code Style

**JavaScript/TypeScript:**
- Use ESLint configuration
- Follow Prettier formatting
- TypeScript strict mode
- Prefer const/let over var

**Python:**
- Follow PEP 8
- Use Black for formatting
- Type hints for function signatures
- Docstrings for public functions

**Rust:**
- Use rustfmt for formatting
- Follow Rust style guide
- Comprehensive error handling
- Documentation comments

**General:**
- Meaningful variable names
- Functions do one thing
- Keep functions small
- Comment complex logic
- Write self-documenting code

## Pull Request Process

1. **Fork the repository**
2. **Create a feature branch:** `git checkout -b feature/amazing-feature`
3. **Make your changes:** Write code, add tests, update docs
4. **Commit changes:** Use clear commit messages
5. **Push to branch:** `git push origin feature/amazing-feature`
6. **Open Pull Request:** Fill out PR template
7. **Address feedback:** Respond to review comments
8. **Get approval:** At least one maintainer approval required
9. **Merge:** Maintainer will merge when ready

**PR Requirements:**
- All tests passing
- Code coverage maintained
- Documentation updated
- No merge conflicts
- Clear description

## Commit Messages

Follow conventional commits format:

```
type(scope): subject

body (optional)

footer (optional)
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Test additions/changes
- `chore`: Maintenance tasks

**Examples:**
```
feat(api): add analyst filtering endpoint

Add new endpoint to filter analysts by domain and status.
Includes pagination and sorting options.

Closes #123
```

```
fix(scoring): correct calibration calculation

Fixed bug in calibration bucket calculation that was
causing incorrect scores for analysts with high confidence.

Fixes #456
```

## Code Review

**Review Process:**
1. Automated checks run (CI/CD)
2. Maintainer reviews code
3. Feedback provided
4. Changes requested if needed
5. Approval when ready
6. Merge by maintainer

**Review Criteria:**
- Code quality and style
- Test coverage
- Documentation completeness
- Performance considerations
- Security implications

**Responding to Reviews:**
- Address all comments
- Ask questions if unclear
- Make requested changes
- Update PR description if needed

## License

By contributing to AnalytiX, you agree that your contributions will be licensed under the same license as the project (MIT License).

**You retain copyright** to your contributions, but grant the project a license to use, modify, and distribute your contributions.

## Questions?

**Get Help:**
- **GitHub Discussions:** For questions and discussions
- **Discord:** Real-time chat and community support
- **Email:** dev@analytix.io for development questions
- **Documentation:** Check existing docs first

**Community:**
- Join our Discord server
- Follow us on Twitter
- Star the repository
- Share with others

