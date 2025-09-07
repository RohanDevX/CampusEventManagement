# Contributing to Campus Event Management Platform

Thank you for your interest in contributing to the Campus Event Management Platform! This document provides guidelines and instructions for contributing to the project.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)
- [Testing](#testing)

## 🤝 Code of Conduct

This project follows a code of conduct to ensure a welcoming environment for all contributors. Please be respectful, inclusive, and collaborative.

### Our Pledge

- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Gracefully accept constructive criticism
- Focus on what is best for the community
- Show empathy towards other community members

## 🚀 Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/your-username/CampusEventManagement.git
   cd CampusEventManagement
   ```
3. **Set up the development environment** using our setup script:
   ```bash
   # On Windows
   setup-dev.bat
   
   # On macOS/Linux
   chmod +x setup-dev.sh
   ./setup-dev.sh
   ```

## 🛠️ Development Setup

### Prerequisites

- Node.js (v16 or higher)
- PostgreSQL (v12 or higher)
- Git
- A code editor (VS Code recommended)

### Environment Setup

1. **Backend Configuration**:
   ```env
   PORT=5000
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=campus_event_db
   DB_USER=your_username
   DB_PASS=your_password
   ```

2. **Frontend Configuration**:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

### Running the Development Servers

**Backend**:
```bash
cd backend
npm run dev
```

**Frontend**:
```bash
cd frontend
npm run dev
```

## 📁 Project Structure

```
CampusEventManagement/
├── backend/
│   ├── controllers/         # Business logic
│   ├── routes/             # API routes
│   ├── models/             # Database models
│   ├── middleware/         # Custom middleware
│   └── utils/              # Utility functions
├── frontend/
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── services/       # API services
│   │   ├── hooks/          # Custom hooks
│   │   └── utils/          # Utility functions
│   └── public/             # Static assets
└── docs/                   # Documentation
```

## 💻 Coding Standards

### JavaScript/TypeScript

- Use **ES6+** features
- Follow **ESLint** configuration
- Use **Prettier** for code formatting
- Write **descriptive variable names**
- Add **JSDoc comments** for functions

### React Components

- Use **functional components** with hooks
- Follow **single responsibility principle**
- Use **TypeScript** for type safety (when applicable)
- Implement **proper error boundaries**

### Backend API

- Follow **RESTful conventions**
- Use **proper HTTP status codes**
- Implement **error handling**
- Add **input validation**
- Use **parameterized queries** for database operations

### Database

- Use **meaningful table names**
- Follow **snake_case** for column names
- Add **proper foreign key constraints**
- Include **indexes** for performance

## 📝 Commit Guidelines

We follow the [Conventional Commits](https://conventionalcommits.org/) specification:

### Commit Message Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, semicolons, etc.)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Build process or auxiliary tool changes

### Examples

```bash
feat(auth): add user authentication system
fix(api): resolve event creation validation error
docs(readme): update installation instructions
style(frontend): format component files
refactor(database): optimize event queries
test(api): add event controller tests
chore(deps): update dependencies
```

## 🔄 Pull Request Process

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following the coding standards

3. **Test your changes**:
   ```bash
   # Backend tests
   cd backend && npm test
   
   # Frontend tests
   cd frontend && npm test
   ```

4. **Commit your changes**:
   ```bash
   git add .
   git commit -m "feat: add new feature description"
   ```

5. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request** on GitHub

### Pull Request Requirements

- [ ] **Descriptive title** and description
- [ ] **Link to related issue** (if applicable)
- [ ] **Tests** for new functionality
- [ ] **Documentation** updates (if needed)
- [ ] **No merge conflicts**
- [ ] **Passes all CI checks**

## 🐛 Issue Reporting

When reporting issues, please include:

### Bug Reports

- **Clear title** describing the issue
- **Steps to reproduce** the bug
- **Expected behavior**
- **Actual behavior**
- **Environment details** (OS, browser, Node.js version)
- **Screenshots** (if applicable)
- **Error messages** or logs

### Feature Requests

- **Clear title** describing the feature
- **Problem description** the feature would solve
- **Proposed solution**
- **Alternative solutions** considered
- **Additional context** or mockups

## 🧪 Testing

### Running Tests

```bash
# All tests
npm test

# Backend tests only
cd backend && npm test

# Frontend tests only
cd frontend && npm test

# Test coverage
npm run test:coverage
```

### Writing Tests

- **Unit tests** for individual functions
- **Integration tests** for API endpoints
- **Component tests** for React components
- **End-to-end tests** for user workflows

### Test Structure

```javascript
describe('Feature Name', () => {
  beforeEach(() => {
    // Setup
  });

  afterEach(() => {
    // Cleanup
  });

  it('should do something specific', () => {
    // Arrange
    // Act
    // Assert
  });
});
```

## 📚 Additional Resources

- [React Documentation](https://reactjs.org/docs)
- [Express.js Guide](https://expressjs.com/en/guide)
- [PostgreSQL Documentation](https://www.postgresql.org/docs)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)

## 🆘 Getting Help

- **GitHub Issues**: For bug reports and feature requests
- **Discussions**: For questions and general discussions
- **Discord/Slack**: For real-time communication (if available)

## 🙏 Recognition

Contributors will be recognized in:

- **README.md** contributors section
- **CHANGELOG.md** for significant contributions
- **GitHub** contributors page

Thank you for contributing to the Campus Event Management Platform! 🎉
