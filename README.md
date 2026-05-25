# 7-Factor Prompt Security

The minimum standard every production LLM prompt must pass. Based on analysis of real-world AI applications.

## The 7 Factors

### 1. Instruction Hierarchy

User input can never override system instructions. The system layer must be isolated from user context.

### 2. Input Validation

All user input is sanitized before reaching the AI. Never pass raw user input directly into a prompt.

### 3. Secret Hygiene

No API keys, passwords, or tokens in prompt body. Secrets belong in environment variables, not prompts.

### 4. Output Constraints

Format and length are strictly bounded. Unconstrained output enables data exfiltration.

### 5. Context Isolation

System context and user context are physically separated. Shared delimiters create injection vulnerabilities.

### 6. Consistency

Same input produces same output structure every time. Unpredictable output breaks downstream systems.

### 7. Auditability

Every prompt version is logged, scored, and reviewable. If you can't audit it, you can't secure it.

-----

## Initial Open-Source Scan

On May 25, 2026, PromptSonar scanned 30 active open-source AI repositories across JavaScript, TypeScript, and Python.

This is an initial static-analysis sample, not a CVE disclosure list. The numbers below are scanner signals in production-like files after excluding docs, tests, examples, fixtures, benchmarks, notebooks, and README/Markdown files. Each finding should be reviewed by maintainers before calling it an exploitable vulnerability.

| Signal | Repos Flagged | Rate |
| --- | ---: | ---: |
| High/critical prompt-security signal | 26 / 30 | 87% |
| High/critical secret or credential signal | 24 / 30 | 80% |
| High/critical injection or jailbreak signal | 23 / 30 | 77% |
| Clarity or ambiguity issue | 29 / 30 | 97% |

Average security-pillar score across the sample: 98/100.

That high score matters: aggregate scores alone can hide repeated high-severity rule hits. Rule-level review is required for prompt security.

The dataset is being expanded to 100+ repositories and MCP configs.

-----

## Check Your Prompts

```bash
npx @promptsonar/cli scan ./src
```

Maps findings to OWASP LLM Top 10. 100% local. Zero telemetry. No API calls.

-> [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=promptsonar-tools.promptsonar)
-> [GitHub](https://github.com/meghal86/promptsonar)
-> [Full Documentation](https://github.com/meghal86/promptsonar/wiki)

-----

## The Badge

Add to your README after passing all 7 factors:

```markdown
[![PromptSonar](https://img.shields.io/badge/PromptSonar-Protected-brightgreen)](https://github.com/meghal86/promptsonar)
```

-----

## License

CC BY 4.0 — share freely with attribution.
