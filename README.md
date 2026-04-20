# Opus-4.7-prompt-converter

A Claude skill that converts existing prompts and system prompts to follow Anthropic's official Opus 4.7 prompting conventions, without breaking any technical specification the original prompt depended on.

## Why this exists

Claude Opus 4.7 shipped on April 16, 2026 with six behavior shifts that matter for prompt design:

1. More literal instruction following. The model will not silently generalize an instruction from one item to another, and will not infer requests that weren't made.
2. Response length calibrates to perceived task complexity rather than a fixed verbosity.
3. Fewer tool calls by default, more reasoning instead.
4. More direct, opinionated tone with less validation and fewer emoji than 4.6.
5. More regular progress updates during long agentic traces, already well calibrated.
6. Fewer subagents spawned by default, but steerable through prompting.

The practical consequence: prompts written for Opus 4.5 or 4.6 often degrade on 4.7 not because the model is worse, but because it now does exactly what the prompt literally says. Aggressive "CRITICAL / MUST / ALWAYS" scaffolding that was needed to fight older models' laziness now causes overtriggering. Instructions that relied on the model generalizing across items now apply only to the first item named.

This skill ports a prompt across that gap.

## What it does

Given a source prompt written for an earlier Claude model, the skill:

1. Identifies every technical specification in the source (schemas, API signatures, field names, paths, enums, regex, error codes, domain vocabulary) and marks it for verbatim preservation.
2. Restructures the prompt into the canonical skeleton (role, context, task, constraints, format, examples).
3. Strips pre-4.7 scaffolding (aggressive capitalization, forced interim updates, "if in doubt" patterns, redundant reminders, meta-justification).
4. Adds 4.7-specific rewrites where the source relied on inference (explicit scope, named tool trigger conditions, subagent policy, positive framings).
5. Verifies all technical specs survived the conversion character for character.
6. Returns the converted prompt with a change summary and any open questions.

## What it preserves verbatim

Technical specs never get rephrased, compressed, or "cleaned up." These are copied across exactly:

- JSON schemas, TypeScript interfaces, protobuf definitions
- API endpoints, HTTP methods, header and parameter names
- Tool and function signatures, required vs optional fields, enum values
- File paths, naming conventions, directory structure rules
- Regex patterns, parsing rules, delimiter characters
- Version strings, model identifiers, build flags
- Error codes, status codes, return codes
- Domain-specific vocabulary where a synonym would break downstream systems

## Installation

### As a Claude skill

Clone or download this repo, then place the `SKILL.md` file (with the folder it sits in) into your Claude skills directory.

```bash
git clone https://github.com/YOUR_USERNAME/Opus-4.7-prompt-converter.git
```

In Claude Code or any environment with skill support, the skill auto-triggers when the user asks to convert, migrate, or port a prompt to Opus 4.7.

### As reference material

You can also read `SKILL.md` directly as a standalone guide for manual prompt conversion. The workflow and checklist work the same whether a model or a human follows them.

## When it triggers

The skill is written to trigger on both explicit and symptomatic requests:

- "Convert this prompt to 4.7"
- "Migrate my system prompt from Opus 4.6 to 4.7"
- "My prompt stops early after upgrading to 4.7"
- "The agent is skipping tool calls now"
- "The prompt doesn't generalize across items anymore"
- "Modernize this system prompt for the latest Claude"

## Source docs

All conversion rules are drawn directly from Anthropic's official documentation:

- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [What's new in Claude Opus 4.7](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-7)

No guesswork, no folklore. If Anthropic updates their guidance and this skill drifts, open an issue.

## License

MIT
