# Tutorial Template

Use this template when writing the output tutorial in Phase 5. Adapt section names to fit the content, but maintain the consistent structure across all topics.

---

## Output File Structure

```markdown
# [Tutorial Title]

[1-2 paragraph introduction: what you'll learn, who this is for, what you'll be able to do after]

> **Source**: [Video title and channel for attribution]

## Table of Contents

- [Prerequisites](#prerequisites)
- [Topic 1: Name](#topic-1-name)
- [Topic 2: Name](#topic-2-name)
- ...
- [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)
- [Troubleshooting](#troubleshooting)
- [Glossary](#glossary)

---

## Prerequisites

[Consolidate ALL dependencies needed across all topics into one section]

- **Required tool 1** (minimum version): `install-command`
- **Required tool 2**: `install-command`
- **Platform note**: [Primary OS used, any cross-platform considerations]
- **Account/access requirements**: [API keys, subscriptions, plans needed]

**Verify your setup:**
\```bash
tool1 --version   # Should show vX.Y+
tool2 --version   # Should show vA.B+
\```

---

## Topic N: [Name]

### What it does

[One paragraph explaining what this topic covers and why it matters.
Focus on the problem it solves, not the implementation details.]

### Setup

[Every dependency, config file, directory, and command needed.
Include complete file contents -- no fragments.]

\```json
{
  "complete": "config file",
  "not": "a fragment"
}
\```

> **Windows note**: [Platform-specific instructions if applicable]

### How to invoke

[Exact steps to trigger/use this feature. Numbered list.]

1. Step one
2. Step two
3. Step three

### Examples

**Example 1: [Basic — descriptive name]**

[Complete, copy-pasteable example with explanation]

**Example 2: [Intermediate — descriptive name]**

[Builds on Example 1, shows more realistic usage]

**Example 3: [Advanced — descriptive name]** *(optional)*

[Real-world application or combination with other topics]

### Verify it worked

[How to confirm the feature is functioning correctly]

\```bash
verification-command    # Expected output: ...
\```

### Tips

- [Power-user advice]
- [Common gotcha and how to avoid it]
- [Cross-reference to another topic if relevant]

---

## Quick Reference Cheat Sheet

| # | Topic | Setup Command | Invoke |
|---|-------|--------------|--------|
| 1 | Name  | `setup-cmd`  | `invoke-cmd` |
| 2 | Name  | `setup-cmd`  | `invoke-cmd` |
| ... | ... | ... | ... |

---

## Troubleshooting

### Issue: [Descriptive problem name]

**Symptom**: [What the user sees]
**Cause**: [Why it happens]
**Fix**: [Exact steps to resolve]

### Issue: [Next problem]

...

[Include 5-7 issues. Focus on problems that:]
[- Are likely for beginners]
[- Are platform-specific (especially Windows vs macOS/Linux)]
[- Have non-obvious solutions]
[- Would cause silent failures]

---

## Glossary

| Term | Definition |
|------|-----------|
| **Term 1** | Clear, concise definition |
| **Term 2** | Clear, concise definition |
| ... | ... |

[Define every technical term introduced in the tutorial]
[Order alphabetically]
[Target 10-20 terms]
```

---

## Adaptation Notes

**For single-topic deep-dives:**
- Replace numbered topics with progressive sections (Basics, Intermediate, Advanced)
- Each section still gets Setup, Examples, Verify

**For comparison/review videos:**
- Add a "Decision Matrix" section before the individual topic sections
- Each option gets its own section with Setup, Examples, Verify
- Add a "Which Should You Choose?" summary section

**For conference talks:**
- Extract actionable insights as topics
- Add more context in "What it does" (talk audience may have different assumed knowledge)
- Link to slides/repo if referenced in the talk

**For live coding/demo videos:**
- Structure as a linear walkthrough with checkpoints
- Each checkpoint gets a "Verify" step
- Include the complete final code at the end

## Section Consistency Rules

1. Every topic MUST have: What it does, Setup, How to invoke, Examples (2+), Verify, Tips
2. Use the SAME heading names across all topics (don't vary between "Setup" and "Installation")
3. Config blocks must show the COMPLETE file, not fragments
4. Examples must be copy-pasteable without modification
5. Verification must produce observable output the reader can check
