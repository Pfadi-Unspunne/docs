# Conventions

There are a few conventions that should be followed when developing and maintaining our projects. These conventions help ensure consistency, readability, and maintainability.

## Conventional Commit Messages

When committing changes to the repositories, all the commits should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification. This means that commit messages should be structured in a specific way, including a type, scope, and description.

Also all the commit messages should be written in the imperative mood, as if giving a command. For example, use "fix bug" instead of "fixed bug" or "fixes bug".
### Example commit message:

```
# with a specified scope
feat(auth): add login functionality
docs(readme): update installation instructions
chore(deps): update dependencies to latest versions

# without a specified scope
fix: correct typo in README
feat: add feature xy 
docs: update README with new instructions
chore: update dependencies to latest versions
```

## Branches

Every change is made on its own branch, created from `main`. Branch names
follow [Conventional Branch](https://conventionalbranch.org/) and are
written in lowercase with hyphens:

```
feature/login
bugfix/registration-link-expiry
hotfix/broken-deploy
release/v1.0.0
chore/update-dependencies
```

When the work is done, open a pull request into `main`.

## Code Conventions

When writing code, it is important to follow the code conventions for that specific language. This includes naming conventions, formatting, and other best practices. Generally, you can follow the conventions usually known in the community for that specific language. When developing in TypeScript, you should follow the [TypeScript Style Guide](ts_style_guide.md) and Coding Conventions. 

## File Naming

Generally, file names should be in `snake_case` format. This means all letters should be lowercase and words should be separated by underscores. Also, all the characters should be Unicode characters. So, you should not use `äöü` or other special characters in your file name. When handling file paths, you should always ensure that the file path matches the file name exactly. This means capitalization should be handled correctly because some file systems are case-sensitive.


When handling file paths, you should always use relative paths instead of absolute paths. This means that you should use `./` or `../` to navigate to the correct file path instead of using the full path from the root directory. This helps ensure that the code is portable and can be run on different machines without issues.
