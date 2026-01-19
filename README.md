# Django Claude Code Plugins

A collection of Claude Code plugins tailored for Python / Django development.

## 🚀 Introduction

Django Claude Code Plugins provide intelligent code analysis and optimization tools specifically designed for Django developers. These plugins help maintain code quality, enforce best practices, and improve maintainability while preserving all functionality.

## 📦 Plugins

### django-simplifier

A code simplification agent that refines Python / Django code for clarity, consistency, and maintainability while preserving functionality.

**Features:**

- Applies Django conventions and Python best practices
- Reduces unnecessary complexity and nesting
- Improves readability through clear naming and structure
- Focuses on recently modified code by default
- Preserves all original functionality
- Enforces PEP-8 compliance and type hinting
- Optimizes Django ORM usage

### django-security-analyzer

A security analysis agent that identifies vulnerabilities and provides actionable recommendations to improve application security.

**Features:**

- Detects common Django vulnerabilities (SQLi, XSS, CSRF)
- Analyzes authentication and authorization patterns
- Checks template security and data validation
- Provides severity-based security reports
- Offers specific code examples for fixes

### django-performance-optimizer

A performance optimization agent that identifies bottlenecks and provides data-driven recommendations.

**Features:**

- Detects N+1 query problems and inefficient ORM usage
- Recommends caching strategies and optimizations
- Analyzes algorithm complexity and memory usage
- Provides measurable performance impact estimates
- Suggests async processing and batch operations

## 🛠️ Installation

### Install from GitHub

To install this plugin, use the Claude Code CLI to install directly from this repository:

```bash
/plugin install https://github.com/ahasanular/django-claude-plugin
```

### Local Development

If you have cloned this repository locally and want to test changes:

```bash
/plugin install .
```

## 🎯 Usage

### Basic Usage

```bash
> Review recent Django code changes using the django-simplifier agent
> Analyze security vulnerabilities using django-security-analyzer
> Optimize performance bottlenecks using django-performance-optimizer
```

### Advanced Usage Examples

```bash
# Code Quality
> Analyze the entire Django project structure with django-simplifier
> Optimize Django ORM queries in models.py using django-simplifier
> Check PEP-8 compliance and type hints in views.py
> Refactor Django templates for better maintainability

# Security Analysis
> Run comprehensive security scan on the entire project
> Check for SQL injection vulnerabilities in database queries
> Analyze authentication and authorization patterns
> Verify template security and XSS protection

# Performance Optimization
> Identify N+1 query problems in the codebase
> Recommend caching strategies for slow endpoints
> Analyze database query performance
> Suggest async processing for heavy tasks
```

## 📂 Project Structure

```
django-claude-plugin/
├── .claude-plugin/          # Plugin configuration
│   └── config.yaml          # Plugin settings
├── agents/                  # Agent definitions
│   ├── django-simplifier.md         # Code simplification agent
│   ├── django-security-analyzer.md  # Security analysis agent
│   └── django-performance-optimizer.md # Performance optimization agent
├── README.md                # Project documentation
├── CONTRIBUTING.md          # Contribution guidelines
├── CODE_OF_CONDUCT.md       # Community guidelines
└── [Additional files]
```

## 🔧 Configuration

Create a `.claude-plugin` configuration file to customize plugin behavior:

```yaml
# Example .claude-plugin/config.yaml
plugins:
  django-simplifier:
    enabled: true
    model: opus
    focus: recent_changes
    strictness: high
```

## 🤝 Contributing

We welcome contributions! Please see our [Contribution Guidelines](CONTRIBUTING.md) for more information.

## License

[MIT License](LICENSE)

## 🔗 Related Resources

- [Laravel Claude Code](https://github.com/laravel/claude-code) - Inspired from this project
- [Django Best Practices](https://docs.djangoproject.com/en/stable/misc/design-philosophies/)
- [PEP-8 Style Guide](https://peps.python.org/pep-0008/)

## 📞 Support

For issues, questions, or feature requests, please open an issue on GitHub.

---

**Maintained with ❤️ by [Md. Ahasanul Arafath](https://ahasanularafath.com/)
