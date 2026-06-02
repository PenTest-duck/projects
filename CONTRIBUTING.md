# Contributing to o1-lab/projects

Thank you for your interest in contributing to the o1-lab projects repository! This guide will help you understand how to submit your contributions.

## How to Contribute

### Option 1: Fork and Pull Request (Recommended for External Contributors)

If you don't have write access to this repository, follow these steps:

1. **Fork the repository**
   - Click the "Fork" button on the repository page
   - This creates a personal copy of the repository under your account

2. **Clone your fork locally**
   ```bash
   git clone https://github.com/YOUR-USERNAME/projects.git
   cd projects
   ```

3. **Create a new branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or for bug fixes:
   git checkout -b fix/your-bug-fix
   ```
   
   Use descriptive branch names that clearly indicate what you're working on.

4. **Make your changes**
   - Edit files and commit your changes with clear, descriptive commit messages
   ```bash
   git add .
   git commit -m "Add description of what changed and why"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**
   - Go to the original repository: https://github.com/o1-lab/projects
   - You'll see a prompt to create a pull request from your fork
   - Click "Compare & pull request"
   - Fill in the PR title and description with details about your changes
   - Click "Create pull request"

### Option 2: Direct Push (For Invited Collaborators)

If you've been invited as a collaborator with write access:

1. **Clone the repository**
   ```bash
   git clone https://github.com/o1-lab/projects.git
   cd projects
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes and commit**
   ```bash
   git add .
   git commit -m "Describe your changes"
   ```

4. **Push to the repository**
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Create a Pull Request**
   - Go to https://github.com/o1-lab/projects/pulls
   - Click "New pull request"
   - Select your branch and create the PR for review

## Pull Request Guidelines

### Before Submitting

- Ensure your code follows the project's style and conventions
- Test your changes locally
- Keep commits clean and focused on a single feature or fix
- Update documentation if needed

### PR Title and Description

Provide a clear title and description that explains:
- **What** you changed
- **Why** you made this change
- **How** to test the changes (if applicable)

### Example PR Description

```markdown
## Description
Brief summary of the changes

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Documentation update
- [ ] Other (please describe)

## Testing
How to test these changes:
1. Step one
2. Step two
3. etc.

## Related Issues
Closes #(issue number if applicable)
```

## Getting Help

- **Questions?** Open a GitHub Discussion or Issue
- **Need access?** Contact the maintainers at o1-lab
- **Found a bug?** Open an Issue with details about how to reproduce it

## Code of Conduct

We're committed to providing a welcoming and inclusive community. Please be respectful and constructive in all interactions.

---

Thank you for contributing to o1-lab/projects! 🚀
