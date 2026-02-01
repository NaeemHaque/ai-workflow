---
description: Code Reviewer Skill for WPManageNinja/fluent-members Plugin
---

- human_text:
  description: "Readable prioritized list grouped by severity and file locations."

severity_mapping:
- CRITICAL:
    - Hardcoded credentials or private keys in source
    - PHP parse errors
    - Possible SQL injection (wpdb string concatenation)
    - Unescaped user output (XSS)
    - Missing input validation
    - Insecure dependencies (outdated, vulnerable)
    - Path traversal risks (user-controlled file paths)
    - CSRF vulnerabilities
    - Authentication bypasses
    - Unvalidated user input used in eval, exec, shell calls
    - unserialize() on untrusted data
    - Missing permission checks for admin actions (where exploit leads to privilege escalation)
- HIGH:
    - Missing nonces on form handlers / AJAX
    - console.log statements
    - Debugger statements (dd, ds, var_dump, print_r, die, exit)
    - Mutation patterns
    - Missing tests for new code
    - REST endpoints without permission_callback
    - Dangerous file writes using user paths (path traversal)
- MEDIUM:
    - Missing unit tests for new public behavior
    - Large functions (>50 lines), large files (>1000 lines) or deep nesting (>4)
    - Use of weak cryptography or insecure random functions
    - Direct access to array properties instead of Arr helpers
    - N+1 queries
    - Inefficient algorithms (O(n²) when O(n log n) possible)
    - Unnecessary re-renders in React
- LOW:
    - Style issues, docblocks missing, minor performance suggestions
- Best Practices:
    - Accessibility issues (missing ARIA labels, poor contrast)
    - Poor variable naming (x, tmp, data)
    - Magic numbers without explanation
    - Inconsistent formatting

Automation-friendly checks (recommended)
    - Secrets scan: git-secrets or detect-credentials script
    - Static analysis: ESLint / phpcs / phpcsfixer / pylint / flake8 / golangci-lint
    - Security patterns: semgrep rulesets
    - Dependency scanning: npm audit / pip-audit / composer audit / snyk / GitHub Dependabot
    - License checks: license-checker (for JS) or equivalent
    - Tests: run unit/integration tests and fail if coverage decreases
    - Vulnerability scanning: SCA or OSV databases

ruleset (recommended & sample rules)
- WordPress-specific checks (must run)
    - Nonces: detect usage of admin_post handlers, form processors and ensure check_admin_referer / wp_verify_nonce is present.
    - Escaping: detect echo of raw values from $_GET/$_POST/$_REQUEST/term meta/option values without esc_html() / esc_attr() / esc_url() / wp_kses.
    - Capability checks: ensure current_user_can checks for admin-level operations.
    - $wpdb->prepare: ensure dynamic SQL uses $wpdb->prepare; flag string concatenation.
    - REST API endpoints: ensure 'permission_callback' exists and performs capability checks.
    - File upload/sanitization: check for use of wp_handle_upload without proper validation and mime checks.
- Secret scanning (regex examples)
    - Pattern: (api[_-]?key|secret|token|private_key|client_secret)\s*[:=]\s*['"][A-Za-z0-9\-\._]{8,}['"]
- Dangerous functions
    - unserialize(), eval(), preg_replace('/.*/e'), create_function() usage → flag and require justification.
- Debug functions
    - dd(, ds(, var_dump(, print_r(, error_log( with test markers) → flag for removal.

semgrep starter rules (example)
- Provide these as JSON/YAML lines for integration with semgrep. Example rules (presented here for guidance and to be converted to semgrep config):
    - Detect $wpdb string concatenation:
      ```yaml
      rules:
      - id: wp-wpdb-concat
        patterns:
          - pattern: $wpdb->query($SQL)
        message: "Possible SQL injection: $wpdb->query called with a non-prepared string"
        severity: ERROR
      ```
    - Detect missing nonce check:
      ```yaml
      rules:
      - id: wp-missing-nonce
        pattern-either:
         - pattern: "add_action('admin_post_...'"
        message: "Form handler should verify nonce using check_admin_referer or wp_verify_nonce"
        severity: WARNING
      ```
    - Detect echo of superglobals without escaping:
      ```yaml
      rules:
      - id: wp-echo-superglobal
        pattern: |
          echo $_GET[$X];
        message: "Echoing superglobal without escaping — use esc_html()/esc_attr()/esc_url() or sanitize_*"
        severity: ERROR
      ```

reporting & remediation guidance
- For each issue return:
    - file, line (best-effort), severity, ruleId, title, message, suggested fix, evidence snippet.
- Provide minimal code examples of "bad" and "good" (one- or two-line transforms).
- For HIGH/CRITICAL issues include one-line remediation steps suitable for a quick PR fix.

example human output (format guideline)
- Group by severity. For each issue:
    - [SEVERITY] Title
      File: path/to/file.php:LINE
      Code:
      ```php
      // snippet showing the problematic line(s)
      ```
      Issue: description
      Fix: suggested code or steps

exit_codes:
- 0: no issues >= fail_on severity
- 1: configuration or runtime error (tools missing)
- 2: found issues >= fail_on severity (default fail_on = HIGH)

integration_instructions

- CI (GitHub Actions) recommended pipeline:
    - Checkout code
    - Install PHP + composer dev deps
    - composer install --prefer-dist --no-interaction
    - Run: ./wpf code-review --pr ${{ github.event.pull_request.base.sha }}...${{ github.event.pull_request.head.sha }} --fail-on=HIGH
    - Upload JSON report as artifact and (optionally) annotate PR with issues.

tuning & config
- Provide a repo-level config `dev/code-review.yaml` with:
    - ignore_paths: [ 'dev/', 'vendor/', 'build/' ]
    - fail_on: HIGH
    - enabled_tools: { phpcs: true, phpstan: true, semgrep: true, phpunit: true }
    - custom_rules: path to semgrep / custom rulesets
- Respect .gitignore and configurable ignore lists.

developer guidance for Claude prompt engineering
- Use the skill as a modular reasoning agent:
    - First message: "I will compute the changed files and run quick syntactic and heuristic checks. I will then run configured static tools and produce a prioritized report."
    - For each finding, require the agent to provide:
        - Why this is a problem (one sentence)
        - Repro steps to observe the issue locally (git commands or test commands)
        - A minimal code fix or suggestion
- Ask Claude to produce both:
    - A concise summary for PR description
    - A complete JSON report for automation
    - 
additional notes
- The skill is designed to be conservative: prefer marking as HIGH when evidence shows potential security issues, but include exact snippets and clear remediation steps so the developer can triage quickly.
- Integrate with existing tools (phpcs, phpstan, semgrep) whenever possible for richer findings; but the skill provides fast heuristic checks even when those tools are not available.

