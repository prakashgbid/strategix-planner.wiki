# Contributing to Strategix

We welcome contributions! This guide will help you get started.

## Getting Started

1. Fork the repository
2. Clone your fork
3. Create a feature branch
4. Make your changes
5. Submit a pull request

## Development Setup

```bash
# Clone the repo
git clone https://github.com/prakashgbid/strategix-planner.git
cd strategix-planner

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in development mode
pip install -e ".[dev]"

# Run tests
pytest
```

## Code Style

- Follow PEP 8
- Use type hints
- Write docstrings
- Keep functions small and focused

## Testing

All code must have tests:

```python
def test_feature():
    """Test description"""
    assert feature() == expected
```

Run tests:
```bash
pytest
pytest --cov=strategix  # With coverage
```

## Pull Request Process

1. Update documentation
2. Add tests for new features
3. Ensure all tests pass
4. Update CHANGELOG.md
5. Submit PR with clear description

## Code Review

PRs require:
- Passing tests
- Code review approval
- Documentation updates

## Commit Messages

Follow conventional commits:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `test:` Tests
- `refactor:` Code refactoring

## Questions?

- Open an issue for bugs
- Start a discussion for features
- Check existing issues first
