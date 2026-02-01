# Coding Standards - Follow @techjewel

## Reference
- Author: `@techjewel`
- Repository: `/Volumes/Projects/dev/wp-content/plugins/fluent-cart`

## Instructions

Before writing any code, analyze @techjewel's contributions in the fluent-cart repository to understand:

### 1. Update Reference Repository
```bash
cd /Volumes/Projects/dev/wp-content/plugins/fluent-cart
git pull
```

### 2. Find Similar Code by @techjewel
```bash
# Search commits for relevant features
git log --author="techjewel" --grep="keyword" -10

# List files they've modified
git log --author="techjewel" --name-only --pretty=format: | grep '\.php$' | sort -u
```

### 3. View Their Code
```bash
# Open and read the relevant files
cat path/to/file.php

# Or view specific commit
git show <commit-hash>
```

### 4. Match Their Patterns
- Copy their code style exactly
- Use same naming conventions
- Follow same file structure
- Match indentation and formatting

## Instructions for Code Analysis

1. **Code Structure & Organization**
   - File and folder naming conventions
   - Class and function organization patterns
   - Module structure and separation of concerns

2. **Naming Conventions**
   - Variable naming style (camelCase, snake_case, etc.)
   - Function/method naming patterns
   - Class naming conventions
   - Constant naming patterns

3. **Code Style**
   - Indentation style (tabs vs spaces, size)
   - Bracket placement and spacing
   - Line length preferences
   - Comment style and documentation patterns

4. **Programming Patterns**
   - Preferred design patterns
   - Error handling approaches
   - Data validation methods
   - API response structures
   - Database query patterns
   - Use of helper functions and utilities
   
5. **Framework/Technology Specific Patterns**
   - How they use specific frameworks or libraries
   - Configuration management style
   - Dependency injection patterns
   - Hooks/filters usage (if WordPress/PHP)

## Implementation Guidelines

- **ALWAYS** review recent commits by @techjewel before implementing similar features
- Match the exact code style, indentation, and formatting
- Use the same architectural patterns and file organization
- Follow the same commenting and documentation approach
- Replicate the same error handling and validation strategies
- Use similar naming conventions for variables, functions, and classes

## Verification Steps

Before finalizing any code:
1. Compare your code structure with @techjewel's similar implementations
2. Write code that looks like @techjewel wrote it 
3. Ensure naming conventions match exactly 
4. Verify formatting and style consistency 
5. Check that architectural patterns align

## When in Doubt

If you're unsure about a specific pattern:
1. Search for similar implementations by @techjewel in fluent-cart
2. Use the most recent example as the reference
3. Prioritize consistency over personal preferences
