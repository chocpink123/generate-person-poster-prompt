---
name: generate-person-poster-prompt
description: Use this skill when the user wants to turn a complex person-related image generation requirement into a structured prompt for poster, report, analysis card, makeover, before/after, style recommendation, grooming, beauty, skincare, hair, fitness, fashion, or similar portrait-based generated designs. It is especially useful when the prompt needs fixed layout, visual hierarchy, identity consistency, template variables, readable text, and minimal but precise iteration.
---

# Generate Person Poster Prompt

## Overview

Create production-ready image-generation prompts for complex portrait-based posters and analysis reports. The skill turns raw requirements into a concise, structured prompt with clear layout, content, identity, variable, and visual rules.

## Workflow

1. Extract the purpose, target audience, required sections, input image role, variable values, and output format.
2. Identify likely failure points before writing the prompt: identity drift, unreadable text, variable mismatch, over-diagnosis, layout clutter, repeated rules, and unsupported image inputs.
3. Preserve the user's requested structure unless they ask for redesign. Make the smallest changes needed to improve generation reliability.
4. Write the prompt in modular sections: goal, core image instructions, layout, content rules, section rules, visual direction, output.
5. When editing an existing prompt, list what changed and avoid adding new sections the user did not request.

## Prompt Structure

Use this order by default:

```text
Create a [format] [scene/report/poster] using the uploaded portrait as the source image.

Primary goal:
[One sentence describing product category, tone, audience, and final use.]

Core instructions:
- Use the uploaded portrait as the exact identity reference.
- Preserve identity, facial structure, age appearance, skin tone, pose, angle, styling, lighting direction, and realism.
- Change only the requested feature or presentation layer.

Layout:
- [Canvas ratio and title]
- [Top/middle/bottom section structure]
- [Required cards, panels, rows, columns, thumbnails, or indicators]

Content rules:
- Base analysis only on clearly visible cues.
- Keep wording concise, premium, legible, and easy to scan.
- Do not invent unsupported sections, metrics, claims, or diagnoses.

Section rules:
- [Precise component-level rules]
- [Variables placed directly into fields]
- [Selection/highlight behavior]

Visual direction:
- [Palette and typography]
- [Grid, spacing, cards, dividers, icon style]
- [Domain-specific look and exclusions if needed]

Output:
Generate the final fully designed poster with all sections filled in and visually balanced.
```

## Style Of Writing

- Be explicit and compact. Prefer one strong sentence over three repeated soft constraints.
- Use schema-like wording for structure: `Card X should contain`, `Rows should display`, `Use {{field.path}}`.
- Avoid nested bullet logic when the relation can be written inline.
- Do not add examples that may bias the generated content unless the user asks for examples.
- Use "should" for style guidance and "must" only for hard output, variable, or layout requirements.
- Preserve the user's terms and labels exactly when they are product-facing.

## Person Image Rules

- Treat the uploaded image as an image input handled by the generation system, not a text variable, unless the user explicitly says the image is passed as a variable.
- Do not write file variables for the portrait unless the environment exposes a real image variable and the user asks to use it.
- For before/after, preview thumbnails, style simulations, or recommendations, state that all portrait-based images should preserve the same identity, face angle, crop, expression, lighting, and realism.
- Specify what may change. For example: hairstyle only, skin quality only, outfit only, background only.
- For transformations, avoid language that encourages a new face, new age, new ethnicity, or exaggerated beautification.

## Variable Rules

- Template variables should use double braces: `{{field.path}}`.
- Variable names should match the upstream JSON path whenever possible, such as `{{skinType.value}}`, `{{texture.value}}`, or `{{skinStatus.redness}}`.
- Do not describe workflow internals such as "from the previous text report" or "from analysis_text" inside the image prompt.
- Place variables directly where the final visual text should appear.
- If a variable is a raw value that needs display formatting, say what to do with it briefly: `display only a numeric age range that includes {{skinAge}}`.
- Remove instructions that ask the image model to judge a field when that field is already supplied as a variable.

## Layout Rules

- Define fixed section order early.
- State exact repeated counts: number of rows, cards, indicators, recommendations, thumbnails, or callouts.
- For selected states, say what is selected and how, without adding visible helper text such as "Selected" unless requested.
- For compact report posters, prefer clean cards, stacked rows, horizontal indicators, and restrained dividers.
- For dense visual reports, avoid asking for too many long paragraphs or tiny labels.
- When text fidelity matters, request large legible English text and short phrases.

## Content Rules

- Split analysis and poster generation when possible: the text model decides fields; the image model renders them.
- If the image prompt receives analysis variables, use those variables and do not re-analyze those fields.
- For recommendations, specify count, format, and tone, not detailed content unless it is supplied.
- For ranges, tell the image model the exact display form: numeric range only, short phrase only, one-word label only.
- Avoid medical, legal, or diagnostic overreach in consumer wellness/beauty contexts.

## Visual Rules

- Describe palette with adjectives, not hex values, unless the user explicitly needs exact design tokens.
- Use domain-relevant style language: editorial report, clinical grooming card, premium beauty analysis, structured diagnostic-style poster.
- Keep colors generic in reusable prompts. Do not hardcode project-specific colors, brands, or visual motifs.
- Specify typography hierarchy only where it matters: serif headings, sans-serif body text, large title, compact body copy.
- If icons are expected, define their style once: consistent thin linear icons, same stroke weight, aligned with the report aesthetic.
- Avoid conflicting palette terms. For example, do not combine warm cream luxury language with cool gray clinical direction unless the user explicitly wants both.

## Iteration Rules

- When a user says "only change X", change only X.
- When a user asks whether something exists in the prompt, answer first; then suggest the smallest addition.
- When variables fail to replace, inspect available variable names and adapt to the real template system.
- When the model overuses a category, rewrite the category logic as priority and exclusion rules.
- When recommendations are too similar, add a decision step: first assess the person's structure or traits, then choose options based on fit, contrast, and suitability.
- When a prompt is too long, remove decorative details, repeated identity rules, repeated premium wording, and duplicated visual style phrases before removing functional constraints.

## Output When Using This Skill

Return:

1. A short analysis of likely issues or optimization points.
2. The specific edits or design decisions made.
3. A complete final prompt in a fenced `text` block.

If editing a local prompt file, update the file and summarize only the meaningful changes.
