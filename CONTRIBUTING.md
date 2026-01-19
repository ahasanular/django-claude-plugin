# Contributing to Django Claude Code Plugins

Thank you for your interest in contributing to Django Claude Code Plugins! We welcome contributions from the community to help make this project better.

## 📋 Table of Contents

- [Code of Conduct](#-code-of-conduct)
- [How to Contribute](#-how-to-contribute)
- [Development Setup](#-development-setup)
- [Submitting Changes](#-submitting-changes)
- [Agent Development Guidelines](#-agent-development-guidelines)
- [Testing](#-testing)
- [Documentation](#-documentation)
- [Issue Reporting](#-issue-reporting)

## 🤝 Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md). Please read it to understand the expectations for all contributors.

## 🛠️ How to Contribute

### Reporting Issues

- Check existing issues to avoid duplicates
- Provide clear, reproducible steps
- Include relevant code samples and error messages
- Specify Django and Python versions

### Suggesting Features

- Open an issue with the "enhancement" label
- Describe the use case and benefits
- Provide examples if possible

### Code Contributions

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Write tests for new functionality
5. Update documentation
6. Submit a pull request

## 💻 Development Setup

```bash
# Clone your fork
git clone https://github.com/your-username/django-claude-plugin.git
cd django-claude-plugin

# Install development dependencies
# [Add specific setup commands here]

# Run tests
# [Add test command here]
```

## 📤 Submitting Changes

1. **Commit Messages**: Use clear, descriptive commit messages following [Conventional Commits](https://www.conventionalcommits.org/)
2. **Pull Requests**: Reference related issues and include a clear description of changes
3. **Code Review**: Be responsive to feedback and willing to make adjustments

## 🤖 Agent Development Guidelines

### Agent Structure

Each agent should include:

```markdown
---
name: agent-name
description: Clear description of what the agent does
model: opus  # or appropriate model
---

# Identity
[Agent's role and expertise]

# Goal
[Primary objective of the agent]

# Guidelines
1. **Specific Guideline 1**: [Detailed explanation]
2. **Specific Guideline 2**: [Detailed explanation]

# Constraints
- Constraint 1
- Constraint 2

# Examples
[Example scenarios and expected outputs]
```

### Best Practices

- Focus on Django-specific patterns and conventions
- Prioritize code safety and functionality preservation
- Include clear constraints to prevent over-reach
- Provide specific examples of transformations
- Document edge cases and limitations

## 🧪 Testing

### Test Requirements

- All new features must include tests
- Tests should cover both positive and negative cases
- Include edge case testing
- Maintain high test coverage

### Running Tests

```bash
# [Add test running commands here]
```

## 📚 Documentation

- Update README.md for new features
- Add usage examples
- Document configuration options
- Include migration guides for breaking changes

## 🐛 Issue Reporting

When reporting issues:

1. **Search existing issues** to avoid duplicates
2. **Provide clear reproduction steps**
3. **Include environment details**:
   - Django version
   - Python version
   - Plugin version
   - Operating system
4. **Add relevant code samples** (use code blocks)
5. **Describe expected vs actual behavior**

## 🎉 Recognition

Contributors will be recognized in:
- Release notes
- CONTRIBUTORS.md file
- GitHub contributors section

Thank you for helping improve Django Claude Code Plugins! 🚀
