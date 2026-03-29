# Contributing to Flow Cytometry Panel Designer

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the project.

## 🎯 Ways to Contribute

### 1. Report Bugs
- Check if the bug has already been reported
- Provide a clear description of the issue
- Include steps to reproduce
- Specify your browser and operating system
- Attach screenshots if applicable

### 2. Suggest Features
- Describe the feature and its use case
- Explain why it would be useful
- Provide examples if possible
- Check if similar features exist

### 3. Update Documentation
- Fix typos and grammar errors
- Clarify confusing sections
- Add examples and use cases
- Improve formatting and organization

### 4. Update Pricing Information
- Research current market prices
- Update the price tables in `flow-panel-database.md`
- Include source and date of information
- Note any significant price changes

### 5. Add Literature References
- Suggest new authoritative papers
- Include full citation information
- Explain relevance to the project
- Provide DOI or link if available

### 6. Translate Documentation
- Translate documentation to other languages
- Create new language files (e.g., `README.zh-CN.md`)
- Ensure accuracy and clarity
- Maintain formatting consistency

### 7. Improve Code
- Fix bugs and improve performance
- Enhance user interface
- Add new features
- Optimize algorithms

## 📋 Contribution Process

### Step 1: Fork the Repository
```bash
# Click the "Fork" button on GitHub
# Clone your fork locally
git clone https://github.com/YOUR_USERNAME/flow-cytometry-panel-designer.git
cd flow-cytometry-panel-designer
```

### Step 2: Create a Branch
```bash
# Create a new branch for your contribution
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### Step 3: Make Changes
- Make your changes to the relevant files
- Follow the coding style and conventions
- Test your changes thoroughly
- Update documentation if needed

### Step 4: Commit Changes
```bash
# Stage your changes
git add .

# Commit with a clear message
git commit -m "Brief description of changes

- Detailed explanation of what changed
- Why the change was made
- Any relevant issue numbers (#123)"
```

### Step 5: Push and Create Pull Request
```bash
# Push your branch to your fork
git push origin feature/your-feature-name

# Create a pull request on GitHub
# Provide a clear description of your changes
# Reference any related issues
```

## 📝 Commit Message Guidelines

### Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types
- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, etc.)
- **refactor**: Code refactoring
- **perf**: Performance improvements
- **test**: Adding or updating tests
- **chore**: Build process, dependencies, etc.

### Examples
```
feat(panel-designer): add spectral overlap calculator

docs(database): update antibody pricing for 2024

fix(ui): correct fluorochrome badge colors

docs(guide): improve troubleshooting section
```

## 🎨 Code Style Guidelines

### HTML
- Use semantic HTML5 elements
- Indent with 4 spaces
- Use lowercase for tags and attributes
- Include alt text for images

### CSS
- Use CSS variables for colors and sizes
- Follow BEM naming convention for classes
- Group related properties
- Use meaningful class names

### JavaScript
- Use camelCase for variables and functions
- Use const by default, let when needed
- Add comments for complex logic
- Keep functions focused and small

## 📚 Documentation Guidelines

### Markdown
- Use clear, concise language
- Include examples where helpful
- Use proper heading hierarchy
- Add table of contents for long documents

### Code Examples
- Provide complete, runnable examples
- Include expected output
- Add comments explaining key parts
- Test examples before submitting

## 🧪 Testing

### Before Submitting
1. Test in multiple browsers (Chrome, Firefox, Safari, Edge)
2. Test on different screen sizes (desktop, tablet, mobile)
3. Verify all links work correctly
4. Check for spelling and grammar errors
5. Validate HTML and CSS

### Testing Checklist
- [ ] Feature works as intended
- [ ] No console errors
- [ ] Responsive design maintained
- [ ] Documentation updated
- [ ] No breaking changes

## 📊 Data Updates

### Updating Prices
1. Research current market prices from official sources
2. Update `flow-panel-database.md` with new prices
3. Include date of update
4. Note any significant changes
5. Provide source information

### Adding Literature
1. Verify the paper is authoritative and relevant
2. Include full citation information
3. Add to appropriate section in `flow-panel-database.md`
4. Include DOI or link
5. Briefly explain relevance

## 🔍 Review Process

### What Reviewers Look For
- Code quality and style consistency
- Documentation clarity and completeness
- Accuracy of information
- Compatibility with existing code
- Performance impact
- User experience

### Feedback
- Be open to constructive feedback
- Respond to comments and questions
- Make requested changes
- Ask for clarification if needed

## ✅ Checklist Before Submitting

- [ ] Changes follow project guidelines
- [ ] Code is tested and working
- [ ] Documentation is updated
- [ ] Commit messages are clear
- [ ] No unnecessary files are included
- [ ] Changes don't break existing functionality
- [ ] Spelling and grammar are correct

## 🚀 After Your Contribution

### Merged
- Your contribution will be merged into the main branch
- You'll be credited in the project
- Your changes will be available to all users

### Not Merged
- Reviewers will provide feedback
- You can make requested changes
- Feel free to ask questions
- Don't be discouraged - keep contributing!

## 📞 Questions?

- Check existing issues and discussions
- Read the documentation
- Ask in a new issue
- Contact the maintainers

## 🙏 Thank You!

Your contributions help make this project better for everyone. We appreciate your time and effort!

---

**Happy contributing!** 🎉
