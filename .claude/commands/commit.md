---
name: commit
description: Smart commit with code review and conventional commit messages. Only commits locally, does NOT push.
tools: ["Bash"]
color: green
model: opus
dependencies: ["code-review"]
---

# Smart Commit Command

Create conventional commits with automatic code review.

## Workflow

```
1. Check staged files
2. Run code review
3. Block if CRITICAL/HIGH issues
4. Generate commit message
5. Commit (no push)
```

---

## Step 1: Check Staged Files

```bash
# Get staged files
staged=$(git diff --cached --name-only)

if [ -z "$staged" ]; then
    echo "❌ No files staged. Use: git add <files>"
    exit 1
fi

echo "📦 Staged files:"
git diff --cached --name-status
echo ""
```

---

## Step 2: Run Code Review

```bash
echo "🔍 Running code review..."
wpf code-review --staged

if [ $? -eq 2 ]; then
    echo ""
    echo "❌ COMMIT BLOCKED - Fix CRITICAL/HIGH/MEDIUM issues first"
    exit 2
fi

echo "✅ Code review passed"
echo ""
```

---

## Step 3: Generate Commit Message

### Determine Commit Type
```bash
# Analyze files to determine type
files=$(git diff --cached --name-status)
diff=$(git diff --cached)

# Default type
type="chore"

# Check patterns
if echo "$files" | grep -q '^A'; then
    type="feat"
elif echo "$diff" | grep -qi 'fix\|bug'; then
    type="fix"
elif echo "$diff" | grep -qi 'refactor'; then
    type="refactor"
elif echo "$diff" | grep -qi 'test'; then
    type="test"
elif echo "$files" | grep -q '\.md$'; then
    type="docs"
fi
```

### Determine Scope
```bash
# Check file locations for scope
scope="core"

if echo "$files" | grep -q 'Models/'; then
    scope="models"
elif echo "$files" | grep -q 'Controllers/'; then
    scope="controllers"
elif echo "$files" | grep -q 'Services/'; then
    scope="services"
elif echo "$files" | grep -q 'Integrations/'; then
    scope="integrations"
elif echo "$files" | grep -q 'admin/'; then
    scope="admin"
elif echo "$files" | grep -q 'Migrations/'; then
    scope="database"
fi
```

### Build Message
```bash
# Get file list
changed=$(git diff --cached --name-only | head -5)

# Create message
subject="${type}(${scope}): "

# Add auto subject based on type
case $type in
    feat) subject="${subject}add new functionality" ;;
    fix) subject="${subject}resolve issue" ;;
    refactor) subject="${subject}refactor code" ;;
    test) subject="${subject}add/update tests" ;;
    docs) subject="${subject}update documentation" ;;
    *) subject="${subject}update code" ;;
esac

# Add body
body="\n\nFiles:\n${changed}\n\n$(git diff --cached --shortstat)"

message="${subject}${body}"
```

---

## Step 4: Preview & Commit

```bash
# Show preview
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "📝 Commit Message:"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo -e "$message"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo ""

# Confirm
read -p "Commit? [Y/n]: " confirm

if [[ $confirm =~ ^[Nn] ]]; then
    echo "❌ Cancelled"
    exit 0
fi

# Commit
echo -e "$message" > /tmp/commit_msg
git commit -F /tmp/commit_msg
rm /tmp/commit_msg

if [ $? -eq 0 ]; then
    echo ""
    echo "✅ Committed locally (not pushed)"
    echo ""
    echo "To push: git push"
else
    echo "❌ Commit failed"
    exit 1
fi
```

---

## Commit Types

- **feat**: New feature
- **fix**: Bug fix
- **improve**: Enhancement
- **refactor**: Code restructure
- **test**: Tests
- **docs**: Documentation
- **chore**: Maintenance
- **security**: Security fix

---

## Usage

```bash
# Normal usage
git add <files>

# Skip review (not recommended)
git commit -m "message"
```

---

## Notes

- ✅ Runs code review automatically
- ✅ Blocks on CRITICAL/HIGH issues
- ✅ Generates conventional commit message
- ✅ Only commits locally (no push)
- ✅ Shows preview before committing
