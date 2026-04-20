---
name: opus-4-7-prompt-converter
description: Convert an existing prompt or system prompt to Claude Opus 4.7 prompting conventions. Use when the user asks to migrate, port, update, refactor, or adapt a prompt for Opus 4.7, mentions upgrading from Opus 4.5 or 4.6, says their prompt "stops early" or "overtriggers tools" or "doesn't generalize" after switching to 4.7, or pastes a system prompt and asks to make it 4.7-ready. Trigger even when the user says "modernize this prompt" or "clean up this prompt for the latest Claude" without naming 4.7 explicitly. Preserves all technical specs (schemas, APIs, formats, field names, tool signatures) verbatim during conversion.
---

# Opus 4.7 Prompt Converter

Convert an existing prompt or system prompt to follow Anthropic's official Opus 4.7 prompting conventions, without losing any technical specification the original prompt depended on.

## When to use this skill

The user wants to:

- Migrate a prompt from Opus 4.5 or 4.6 to Opus 4.7
- Diagnose why a prompt that worked on an older Claude now under-performs, stops early, or skips tool calls on 4.7
- Refactor aggressive "CRITICAL / MUST / ALWAYS" prompt scaffolding into calmer 4.7-appropriate language
- Shorten a long prompt while keeping it 4.7-correct

## Core behavior shift on 4.7

Six behavior changes drive every conversion decision:

1. **More literal instruction following.** The model will not silently generalize an instruction from one item to another, and will not infer requests that weren't made.
2. **Response length calibrates to perceived task complexity** rather than defaulting to a fixed verbosity.
3. **Fewer tool calls by default**, more reasoning instead.
4. **More direct, opinionated tone**, with less validation and fewer emoji than 4.6.
5. **More regular progress updates** during long agentic traces, already well calibrated.
6. **Fewer subagents spawned by default**, but steerable through prompting.

The single guiding principle: prompts that worked on 4.5 or 4.6 often degrade on 4.7 not because the model is worse, but because it now does exactly what the prompt literally says. Every rule stated loosely, expecting generalization, should be restated with explicit scope.

## Conversion workflow

Follow these steps in order. Do not skip step 1.

### Step 1: Identify technical specs that must survive verbatim

Before touching anything else, scan the source prompt and mark every block that carries technical meaning. These get preserved exactly, character for character, in the converted prompt:

- JSON schemas, TypeScript interfaces, protobuf definitions, any data shape contracts
- API endpoints, HTTP methods, header names, query parameter names
- Tool/function signatures, parameter names, required vs optional fields, enum values
- File path conventions, naming patterns, directory structure rules
- Exact regex patterns, parsing rules, delimiter characters
- Version strings, model identifiers, build flags, feature flags
- Error codes, status codes, return codes
- Mathematical formulas, algorithm pseudocode, unit definitions
- Domain-specific vocabulary (field names, product names, internal jargon) where a synonym would break downstream systems

**Technical specs are never "compressed," "cleaned up," or "rephrased."** They are copied across verbatim into the converted prompt. The literalism shift in 4.7 actually helps here: the model will follow exact field names more reliably than before, which is the opposite of what you want to undermine with creative rewording.

If a technical spec appears multiple times in the source (e.g., a schema repeated in different sections), keep it in one canonical location and reference it from other sections by name.

### Step 2: Restructure into the canonical skeleton

Reorganize the prompt content into this order:

```xml
<role>One-sentence identity.</role>

<context>
Background, reference documents, data.
Long documents and data live here, near the top.
</context>

<task>
The primary objective in plain language.
</task>

<constraints>
Scope, limits, non-negotiables.
</constraints>

<format>
Output structure, if non-standard.
</format>

<examples>
Three to five few-shot examples in <example> tags.
</examples>
```

Ordering matters. Place long documents and data above instructions and queries, not below. This can improve quality by up to 30% on multi-document inputs. When multiple documents are present, wrap each in `<document index="n">` with `<document_content>` and `<source>` subtags.

Use consistent, descriptive XML tag names. Nest when hierarchy is natural.

### Step 3: Remove pre-4.7 scaffolding

Strip these patterns from the source prompt:

**Aggressive capitalization.** "CRITICAL: You MUST use this tool" was written to fight undertriggering on older models. On 4.7 it causes overtriggering. Downgrade to: "Use this tool when..."

**Forced interim updates.** "After every N tool calls, summarize progress" is no longer needed. 4.7 already does this well by default.

**"If in doubt, use X" patterns.** These now overtrigger. Replace with "Use X when it would enhance your understanding."

**Redundant reminders.** Three differently-worded versions of the same rule collide with 4.7's literal reading. Keep one clear statement.

**Meta-justification.** Explaining why a rule matters to Anthropic or to Claude's training is waste. State the rule; keep "why" only when it helps the model generalize to the domain.

**Self-verification mitigations for improved capabilities.** 4.7 is better at chart, figure, and slide-layout self-checking. Lines like "double-check the layout before returning" are probably no longer needed. Remove and re-baseline.

**Anti-laziness scaffolding generally.** If the prompt was written to push older models into more thoroughness or more tool use, those patches likely cause overtriggering now.

**Prescriptive step-by-step plans when thinking is available.** General instructions like "think thoroughly" often produce better reasoning than a hand-written step-by-step plan. Keep prescriptive steps only when you need a specific sequence for external reasons (pipeline, audit, format).

### Step 4: Apply 4.7-specific rewrites

For each behavior shift, add explicit guidance where the source relied on inference:

**Literalism.** Wherever the source said "apply this to sections" or "handle all scenes," rewrite as "apply this to every section, not just the first" or "handle each scene, iterating through the full list." Name the scope.

**Verbosity calibration.** If downstream systems expect a consistent output shape, state it explicitly. Use positive framing: "Provide concise, focused responses. Skip non-essential context." Positive examples of well-calibrated length outperform "don't do X" instructions.

**Tool use.** If the model skipped tools you expect it to use, name the trigger conditions for each tool. "Use the X tool when Y condition is present" beats "use tools when helpful."

**Subagent spawning.** If you want parallelism, name it: "Spawn multiple subagents in the same turn when fanning across items or reading multiple files. Don't spawn for work you can complete directly in one response."

**Tone.** 4.7 is more direct and less validation-forward than 4.6. If your product voice needs warmth, add: "Use a warm, collaborative tone. Acknowledge the user's framing before answering."

### Step 5: Apply general principles

These apply to 4.7 the same as to prior models, and still produce the largest marginal gains:

- Be clear and direct. Specific about output format and constraints.
- Add rationale when the reason isn't obvious. Claude generalizes better from rationale than from bare rules.
- Tell the model what to do, not what not to do. Positive instructions outperform negative framings.
- Match prompt style to desired output style. Less markdown in the prompt produces less markdown in output.
- Use three to five few-shot examples. Relevant (mirroring the real use case), diverse (covering edge cases), and structured (wrapped in `<example>` tags).
- Set a role in one sentence at the top.

### Step 6: Verify technical specs survived

Before returning the converted prompt, diff the technical specs against step 1's list. Every field name, every enum value, every path, every schema must be present and unchanged. If anything was rephrased, restore the original.

## Output format

When delivering the converted prompt to the user, present it in this order:

1. The **converted prompt** in a code block, ready to paste.
2. A short **change summary**: what was removed (scaffolding), what was added (explicit scope), what was restructured, and an explicit statement that all technical specs were preserved verbatim.
3. **Open questions**, if any (ambiguous instructions in the source that couldn't be resolved without the user).

## Anti-patterns to avoid during conversion

- **Never rephrase technical terms.** `user_id` stays `user_id`, not `user identifier`.
- **Never compress examples.** Few-shot examples earn their keep by being concrete. Keep them full.
- **Never merge distinct rules for brevity.** Two rules that happen to share a topic usually shouldn't become one combined rule; that creates ambiguity.
- **Never strip safety constraints or domain-specific edge case handling.** These look like bloat but aren't.
- **Never add new instructions that weren't in the source.** Conversion is translation, not rewriting from scratch. If you spot a gap, flag it as an open question in the output summary instead of silently patching it.

## Quick checklist

```
□ Technical specs identified and marked for verbatim preservation
□ Prompt restructured into role / context / task / constraints / format / examples
□ Long documents placed at the top, inside XML tags
□ Aggressive capitalization downgraded
□ Forced interim-update scaffolding removed
□ "If in doubt" patterns removed
□ Redundant reminders consolidated
□ Instructions that relied on generalization now state explicit scope
□ Tool trigger conditions named explicitly
□ Subagent policy stated if parallelism is wanted
□ Positive framings used throughout
□ Three to five diverse examples present
□ Technical specs verified verbatim against step 1 list
```

## One-paragraph distillation

On Opus 4.7: state every instruction literally and scope it explicitly, place long documents at the top of the system prompt, use three to five diverse examples wrapped in XML, tell the model what to do rather than what not to do, match prompt style to desired output style, strip out every "CRITICAL / MUST / ALWAYS" scaffolding written to fight older models' laziness, and preserve every technical specification character for character from the source prompt. Calm, concise prompting outperforms forceful prompting on 4.7, but only when the technical contract with downstream systems stays intact.

---

**Source docs**: [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) and [What's new in Claude Opus 4.7](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-7).
