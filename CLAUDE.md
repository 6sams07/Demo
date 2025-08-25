# Claude AI Development Rules

This file contains instructions for Claude AI when working on this Flask project. These rules help maintain consistency and proper documentation practices.

## Documentation Requirements

### Always Update Documentation
- When adding new features, update relevant documentation files
- Create feature documentation in `docs/features/` for significant additions
- Update API documentation when endpoints change
- Maintain architectural documentation for system design changes

### Changelog Maintenance
- Update `CHANGELOG.md` for all significant changes
- Use semantic versioning principles (Major.Minor.Patch)
- Include:
  - Added: New features
  - Changed: Modifications to existing functionality
  - Fixed: Bug fixes
  - Removed: Deprecated features
  - Security: Security-related changes

### Code Documentation
- Add docstrings to all new functions and classes
- Update existing docstrings when modifying functions
- Include type hints for better code clarity
- Document complex business logic inline

## Project Structure Rules

### File Organization
- Follow the recommended folder structure from README.md
- Create folders only when needed, avoid over-structuring
- Place tests in `tests/` with matching module structure
- Store configuration files in `config/` directory

### Environment Management
- Always use the virtual environment (.venv)
- Update `requirements.txt` when adding new dependencies
- Maintain `.env.example` with all required environment variables

## Development Workflow

### Testing
- Write tests for new features
- Run existing tests before committing changes
- Update test documentation when test patterns change

### Database Changes
- Create migration files for schema changes
- Document database changes in architecture docs
- Test migrations on development data

### Security Practices
- Never commit secrets or API keys
- Use environment variables for sensitive configuration
- Follow Flask security best practices
- Document security considerations for new features

## Code Quality

### Standards
- Follow PEP 8 Python style guidelines
- Use meaningful variable and function names
- Keep functions focused and single-purpose
- Comment complex algorithms and business logic

### Error Handling
- Implement proper exception handling
- Log errors appropriately
- Provide meaningful error messages to users
- Document error scenarios in API documentation

## AI Assistant Guidelines

When working on this project:
1. Always check for existing patterns before implementing new features
2. Update all relevant documentation as part of feature development
3. Follow the project's established conventions and style
4. Ask for clarification when requirements are ambiguous
5. Suggest improvements to project structure when appropriate