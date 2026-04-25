# Contributing to Blender MCP Quality Skill

Thank you for your interest in improving the Blender MCP Quality Skill! This guide will help you get started.

## How to Contribute

### Reporting Issues

If you find a pattern that doesn't work correctly in Blender 5.1, please open an issue with:

1. **The prompt** you sent to the AI
2. **The error or unexpected behavior** (screenshots help!)
3. **Your Blender version** (`Help → About Blender`)
4. **Which AI assistant** you used (OpenCode, Claude Code, Cursor, etc.)

### Submitting Changes

1. **Fork** this repository
2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b fix/your-fix-description
   ```
3. **Make your changes** to `SKILL.md` or supporting files
4. **Test your changes** — run the modified patterns in Blender 5.1 to verify they work
5. **Submit a pull request** with a clear description of what you changed and why

### What We're Looking For

- 🐛 **Bug fixes** — Incorrect API calls, wrong enum values, deprecated patterns
- 📝 **New sections** — Geometry Nodes, Grease Pencil, particle systems, physics, shape keys
- ✅ **API verification** — Cross-checking examples against [official 5.1 docs](https://docs.blender.org/api/5.1/)
- 🧪 **Test prompts** — Complex prompts that stress-test the skill and reveal gaps
- 📖 **Documentation** — Improving explanations, adding edge cases, clarifying examples

### Code Style

- Use Python code blocks with proper indentation (4 spaces)
- Include comments explaining **why**, not just **what**
- Mark deprecated patterns with `# WRONG` comments
- Add entries to the **Common Mistakes** table (Section 12) for new pitfalls
- Always specify which Blender version an API applies to

### Verification

Before submitting, verify your changes against the official API:
- [Blender 5.1 Python API](https://docs.blender.org/api/5.1/)
- [Blender 5.1 API Change Log](https://developer.blender.org/)

## Code of Conduct

Be respectful, constructive, and helpful. We're all here to make AI + Blender better.

## Questions?

Open a discussion or issue — we're happy to help!
