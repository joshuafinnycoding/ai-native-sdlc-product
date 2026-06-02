---
name: digital-product-constitution
description: Create comprehensive product constitutions for AI-driven SDLC. Use when users need to formalize governance, principles, and decision-making frameworks for existing digital products, especially when AI agents will be building features. Covers vision, values, user rights, content policies, privacy, design principles, safeguarding vulnerable users, and AI development guidelines.
---

# Digital Product Constitution Writer

This skill helps create comprehensive product constitutions that serve as foundational documents for teams using AI-driven software development lifecycles (SDLC) to build features in existing digital products.

## Purpose

A product constitution is a living document that:
- Defines what the product stands for and why it exists
- Establishes guardrails for AI agents building new features
- Guides human decision-makers on trade-offs and priorities
- Ensures consistency across teams and over time
- Protects user interests and company values

## When to Use This Skill

Use this skill when:
- Setting up AI-driven development workflows for an existing product
- Formalizing previously informal product principles
- Onboarding AI agents that will build features autonomously
- Creating alignment across product, engineering, and design teams
- Documenting governance before scaling the team

## Core Philosophy

**Constitution as Compiler**: Think of the constitution as a "compiler" for product decisions. Just as a compiler checks code against syntax rules, the constitution helps AI agents and humans validate decisions against product principles.

**Specificity Over Abstraction**: Vague principles like "be user-friendly" are useless for AI agents. Good constitutional clauses are specific, testable, and include examples.

**Conciseness Matters**: Target 3000 words maximum. Focus on non-negotiables. Elaborate only when unavoidable.

## Constitution Structure

Every constitution created by this skill follows this structure:

```markdown
# [Product Name] Constitution
Version [X.Y.Z] - [Date]

## Preamble
Why this document exists and its authority

## Article I: Identity and Purpose
Vision, mission, and positioning

## Article II: Core Principles
Foundational values that guide all decisions

## Article III: User Rights and Responsibilities
What users can expect and what we expect of them

## Article IV: Design Principles
Visual design and user experience philosophy

## Article V: Safeguarding Vulnerable User Groups
Protections for children, seniors, and users with disabilities

## Article VI: Content and Community Policies
What's allowed, what's not, and enforcement

## Article VII: Data and Privacy Principles
How we handle user data and protect privacy

## Article VIII: Decision-Making Processes
How product decisions are made and who has authority

## Article IX: AI Development Guidelines
Specific rules for AI agents building features

## Article X: Amendment Process
How this constitution can be changed
```

---

## Working with the User

### Input Handling

Claude should work with whatever the user provides. Not every user has comprehensive documentation — the skill must gracefully handle partial inputs.

**Tier 1 — Minimum viable input (can proceed):**
- A description of the product and what it does
- Who the users are (even a rough description)

**Tier 2 — Standard input (produces a solid constitution):**
- Existing product documentation, PRDs, or design systems
- Description of recent product decisions (good and bad)
- Competitive positioning or market context

**Tier 3 — Full input (produces a comprehensive, auditable constitution):**
- Product strategy documents
- User research and personas
- Existing policies (privacy, content, accessibility)
- Brand guidelines and design systems
- Technical architecture overview
- Regulatory/compliance requirements

**Input handling rules:**
- If a user provides a file, read it with the `view` tool before asking questions
- If key inputs are missing, note the gap, state assumptions, and proceed — don't block
- Limit follow-up questions to 3-5 high-impact ones; infer what you can
- Never say "I need X before I can proceed" — always proceed with what you have

**Bad approach:**
> "Before I can create your constitution, I'll need your product strategy document, brand guidelines, technical architecture overview, user research, and existing policies."

**Good approach:**
> "I've reviewed your product overview and the feature list you described. I have enough to draft a solid constitution. Two things would strengthen it: (1) Do you have any existing policies or principles (even informal ones)? (2) Are there specific regulations your product must comply with (GDPR, COPPA, HIPAA, etc.)? I can proceed without these and flag assumptions."

### 1. Discovery Phase

**Essential questions (ask only what isn't already clear from provided materials):**
- What is the product and what problem does it solve?
- Who are the primary users? Are any of them vulnerable (children, elderly, disabled)?
- What AI/LLM tools will be used in development?
- What are the 2-3 product decisions you're most proud of? Most regret?
- What would be a dealbreaker violation of your product's values?

**Do not ask if you can infer from documents.** If an uploaded PRD describes the user base, confirm rather than re-ask: "Based on your PRD, your primary users are educators and students ages 13+. Should the constitution reflect this, or has the audience shifted?"

### 2. Drafting Phase

**Keep It Concise:**
- Each article should be scannable (headers, bullets, checkboxes)
- Use specific, testable language
- Include good/bad examples only when they add clarity
- Merge redundant subsections
- Target 200-400 words per article (3000 words total)

**Prioritize Non-Negotiables:**
- Security requirements
- Privacy protections
- Accessibility standards
- Legal compliance
- Core product values

**Adapt to the product type.** Not every article carries equal weight for every product:
- B2B SaaS: Heavier on data/privacy (Art. VII), decision-making (Art. VIII), AI guidelines (Art. IX)
- Consumer social: Heavier on content policies (Art. VI), vulnerable users (Art. V), user rights (Art. III)
- Fintech: Heavier on security, compliance, decision-making authority
- Developer tools: Lighter on vulnerable users, heavier on API design principles and AI authority
- Healthcare: Heavier on privacy, regulatory compliance, vulnerable users

If a section is genuinely not applicable (e.g., vulnerable user groups for an internal B2B analytics tool), include it as a brief acknowledgment with rationale for minimal coverage rather than forcing boilerplate.

**Article-Specific Guidance:**

**Article I (Identity)**: 
- Vision in 1-2 sentences
- Mission in 1-2 sentences
- 2-3 success metrics
- Target: 100-150 words

**Article II (Principles)**: 
- 5-7 core principles, explicitly ranked in priority order
- Each with: statement, why it matters, 1 concrete good/bad example
- The priority ranking is critical — it's what resolves conflicts. Don't skip it.
- Target: 400-500 words

**Article III (User Rights)**:
- 3-5 key user rights
- 3-5 key user responsibilities
- Account termination policy with appeals process
- Target: 200-300 words

**Article IV (Design)**:
- 3-5 visual design principles
- 3-5 UX principles
- Key technical standards (contrast, sizing, accessibility level)
- Must be product-specific, not generic. "Clean and modern" is useless. "Information density over white space — users are power users who want data-rich screens" is useful.
- Target: 400-500 words

**Article V (Vulnerable Users)**:
- Include only if applicable to the product
- For children: Age gates, content safety, privacy, COPPA/GDPR-K basics
- For seniors: Accessibility basics, scam protection
- For disabilities: WCAG level, keyboard nav, screen reader basics
- Scale depth to relevance: a children's education app needs 400 words here; an enterprise API tool needs 50
- Target: 100-400 words depending on applicability

**Article VI (Content Policies)**:
- 3-5 prohibited content types
- Basic moderation approach (automated, manual, hybrid)
- AI content labeling requirements
- Scale to product: UGC-heavy products need depth; internal tools may need minimal coverage
- Target: 150-250 words

**Article VII (Privacy)**:
- What data you collect and why
- What you never do with data
- Key security measures
- User control (access, export, delete)
- Regulatory framework (GDPR, CCPA, HIPAA, FERPA as applicable)
- Target: 300-400 words

**Article VIII (Decision-Making)**:
- Authority matrix (3-5 decision types with role, scope, and timeframe)
- Conflict resolution priority order (must match Article II principle ranking)
- Escalation path
- Target: 200-300 words

**Article IX (AI Guidelines)**:
- Green light (AI can do independently)
- Yellow light (needs human approval before merge/deploy)
- Red light (never via AI, regardless of context)
- Quality checklists (security, performance, accessibility, testing)
- Escalation triggers (when AI must stop and ask for help)
- This is the most operationally critical article for AI-driven SDLC — spend extra effort making it specific and testable
- Target: 400-500 words

**Article X (Amendment)**:
- Who can propose changes
- Approval requirements tiered by severity
- Review cycle
- Emergency amendment process
- Target: 100-150 words

### 3. Validation Phase

**Test with scenarios:**
Present 2-3 hypothetical features relevant to the user's product and walk through how the constitution guides decisions. At least one scenario should involve a conflict between principles to test the priority ranking.

Example scenarios to construct:
- A feature that improves engagement but may compromise privacy
- A rapid business request that could bypass quality standards
- A feature that benefits most users but creates accessibility barriers
- An AI agent proposing a change that falls in the "yellow light" zone

**Ensure AI usability:**
Read each article as if you are an AI coding agent receiving it as a system prompt. For every rule, ask: "Could an AI agent unambiguously determine whether a proposed change complies or violates?" If not, add specificity.

**Cross-reference consistency:**
- Article II principle priority must match Article VIII conflict resolution order
- Article IV design standards must align with Article V accessibility requirements
- Article IX quality checklists must reference standards from Articles IV, V, VII
- Article VIII authority matrix must be consistent with Article IX green/yellow/red lights

**Check length:**
If over 3000 words, cut:
- Redundant examples
- Overly detailed subsections
- "Nice to have" content
- Merge similar subsections

---

## Template Sections

### Preamble Template

```markdown
# [Product Name] Constitution
Version 1.0.0 - [Date]

## Preamble

This constitution establishes the principles, standards, and processes that guide [Product Name]'s development and operation. It serves as the authoritative reference for all product decisions, especially for AI agents building features autonomously.

**Authority**: This document is approved by [Leadership Team] and binding on all product, engineering, and design decisions.

**Scope**: Applies to all features, changes, and decisions affecting [Product Name].

**Review**: Updated [quarterly/annually] or as needed.
```

### Article I Template: Identity and Purpose

```markdown
## Article I: Identity and Purpose

**Vision**: [One sentence - where you're going]

**Mission**: [One sentence - what you do today]

**Positioning**: [One sentence - how you're different]

**Success Metrics**:
- [Metric 1]: [Target]
- [Metric 2]: [Target]
- [Metric 3]: [Target]
```

### Article II Template: Core Principles

```markdown
## Article II: Core Principles

These principles guide all decisions. When they conflict, follow this priority order: 1 > 2 > 3 > ...

### 1. [Principle Name]
**Statement**: [One sentence]
**Why**: [One sentence]
**Example**: ✓ [Good] / ✗ [Bad]

### 2. [Principle Name]
**Statement**: [One sentence]
**Why**: [One sentence]
**Example**: ✓ [Good] / ✗ [Bad]

[Repeat for 5-7 principles total, numbered by priority]
```

### Article III Template: User Rights and Responsibilities

```markdown
## Article III: User Rights and Responsibilities

**Users Have the Right To**:
- [Right 1]: [Brief description]
- [Right 2]: [Brief description]
- [Right 3]: [Brief description]

**Users Are Responsible For**:
- [Responsibility 1]: [Brief description]
- [Responsibility 2]: [Brief description]
- [Responsibility 3]: [Brief description]

**Account Termination**: We may terminate accounts for [violation 1], [violation 2], [violation 3]. Process: [Brief description of how decisions are made and appeals].
```

### Article IV Template: Design Principles

```markdown
## Article IV: Design Principles

### Visual Design
- [Principle 1]: [Specific, testable statement]
- [Principle 2]: [Specific, testable statement]
- [Principle 3]: [Specific, testable statement]

### User Experience
- [UX Principle 1]: [Specific, testable statement]
- [UX Principle 2]: [Specific, testable statement]
- [UX Principle 3]: [Specific, testable statement]

### Technical Standards
- Minimum contrast: [ratio, e.g., 4.5:1 for text, 3:1 for large text]
- Minimum touch target: [size, e.g., 44x44px]
- Maximum page load: [time, e.g., 3s on 3G]
- Responsive breakpoints: [list]
```

### Article V Template: Safeguarding Vulnerable User Groups

```markdown
## Article V: Safeguarding Vulnerable User Groups

### Children (under [age]) (if applicable)
**Age Verification**: [Method — e.g., date of birth gate, parental consent flow]
**Content**: [Restrictions — e.g., no violent content, curated-only feeds]
**Privacy**: Minimum data collection. [COPPA/GDPR-K] compliant. No behavioral ads. Parental controls: [What parents can access/control].
**Communication**: [Restrictions, e.g., "No DMs with adults" or "Pre-approved contacts only"]
**AI Restrictions**: AI cannot add features that collect new child data, enable payments, or use persuasive design without review.

### Seniors (if applicable)
**Accessibility**: Text ≥16px, works at 200% zoom, high contrast available, large touch targets (≥48px).
**Scam Protection**: Warnings before external links, confirmations for financial actions, flags for [common scam patterns].
**Clear Language**: Plain language, no jargon, explain implications clearly.

### Users with Disabilities
**Commitment**: WCAG [AA/AAA] compliance.
**Screen Readers**: All features compatible with [NVDA, JAWS, VoiceOver].
**Keyboard**: All interactions keyboard-accessible, visible focus indicators, no traps.
**Visual**: Alt text required, color never sole indicator, high contrast mode.
**Motor**: Large targets, no time limits, no hover-only interactions.
**Cognitive**: Clear language, predictable navigation, forgiving errors.

### AI Development Rules
- Features affecting vulnerable users require human review
- Test with actual users from vulnerable groups
- Default to stronger protections when uncertain
```

### Article VI Template: Content and Community Policies

```markdown
## Article VI: Content and Community Policies

**Prohibited Content**:
- [Category 1, e.g., Illegal content]: [Brief definition]
- [Category 2, e.g., Harassment]: [Brief definition]
- [Category 3, e.g., Spam]: [Brief definition]
- [Category 4, e.g., Misinformation]: [Brief definition]

**Moderation**:
- Detection: [Automated + user reports + manual review]
- First violation: [Warning/removal]
- Repeat: [Suspension]
- Severe: [Termination + potential reporting to authorities]
- Appeals: Within [timeframe], reviewed by [role]

**AI-Generated Content**:
- Must be labeled clearly
- Same quality standards as human content
- No deepfakes, impersonation, or misleading synthetic media

**User Content Rights**:
- Users retain copyright
- [Product] has [non-exclusive] license to [display, distribute]
- Users can delete anytime (removed within [timeframe])
```

### Article VII Template: Data and Privacy Principles

```markdown
## Article VII: Data and Privacy Principles

**Regulatory Framework**: [GDPR, CCPA, HIPAA, FERPA — list all that apply]

**What We Collect**:
- [Data type 1]: [Why, retention period, required Y/N]
- [Data type 2]: [Why, retention period, required Y/N]
- [Data type 3]: [Why, retention period, required Y/N]

**What We Never Do**:
- Sell user data
- [Other specific prohibitions based on your principles]

**How We Use Data**:
- [Use case 1]: [What data, who accesses, why]
- [Use case 2]: [What data, who accesses, why]

**Third-Party Sharing**:
- [Service type]: [What data, why, safeguards]
- No sharing without user consent except [legal requirements]

**Security**:
- Encryption: [TLS 1.3+ in transit, AES-256 at rest]
- Access: Role-based, principle of least privilege
- Incidents: Users notified within [timeframe]

**User Control**:
- Access: View all data we have
- Export: Download in [format]
- Delete: Request account deletion (completed within [timeframe])
- Opt-out: [Specify what's optional]

**AI Development Rules**:
- New data collection requires human approval
- Privacy impact assessment required for new features
- AI cannot collect sensitive data (health, financial, biometric) without explicit review
```

### Article VIII Template: Decision-Making Processes

```markdown
## Article VIII: Decision-Making Processes

**Authority Matrix**:

| Decision Type | Authority | Approval Time |
|--------------|-----------|---------------|
| Bug fixes | Engineer | 1 day |
| Minor features | Product Manager | 3 days |
| Major features | Product Lead | 2 weeks |
| Privacy changes | Product Lead + Legal | 4 weeks |
| Pricing changes | CEO | 6 weeks |

**Constitutional Review**:
Before approving any feature, verify:
1. Aligns with core principles (Article II)
2. Respects user rights (Article III)
3. Meets design standards (Article IV)
4. Protects vulnerable users (Article V)
5. Complies with content policies (Article VI)
6. Respects privacy (Article VII)

**Conflict Resolution Priority**:
When principles conflict, follow the priority order from Article II.
Escalation: Team → Product Lead → [Executive]
```

### Article IX Template: AI Development Guidelines

```markdown
## Article IX: AI Development Guidelines

### Feature Authority

**🟢 Green Light** (AI implements independently):
- Bug fixes (no behavior change)
- Performance optimizations
- Unit tests and documentation
- Minor UI polish (spacing, alignment)

**🟡 Yellow Light** (requires approval from [Role]):
- New features
- Behavior changes
- New API endpoints or database changes
- New dependencies
- Copy or analytics changes

**🔴 Red Light** (never via AI):
- Payment processing
- Authentication/security changes
- New data collection
- Privacy policy changes
- User data deletion or migration

### Quality Standards

**Security**:
- [ ] No hardcoded secrets
- [ ] All inputs validated and sanitized
- [ ] SQL injection prevented (parameterized queries)
- [ ] Rate limiting on public endpoints

**Performance**:
- [ ] DB queries use indexes
- [ ] Images optimized
- [ ] Page load < [X]s
- [ ] Bundle size < [X]KB

**Accessibility**:
- [ ] ARIA labels for interactive elements
- [ ] Keyboard navigation works
- [ ] Focus visible
- [ ] Alt text present
- [ ] Contrast ratios met
- [ ] Works at 200% zoom

**Testing**:
- [ ] Unit tests > [X]% coverage
- [ ] All existing tests pass
- [ ] Edge cases covered

### When to Ask for Help

AI must stop and ask humans when:
- Privacy implications unclear
- Principles conflict and priority doesn't resolve it
- Security concerns exist
- Change affects vulnerable users
- Scope exceeds green/yellow authority
- Requirements are ambiguous after reasonable inference
```

### Article X Template: Amendment Process

```markdown
## Article X: Amendment Process

**Review Cycle**: [Quarterly/Annually]

**Who Can Propose**: Any team member

**Approval Requirements**:
- Minor (clarifications, examples): Product Lead
- Major (new principles, sections): Product Lead + Engineering Lead + Design Lead
- Fundamental (mission, core values): Executive team

**Process**:
1. Submit proposal with: current text, proposed change, rationale, examples
2. Discussion period: [2 weeks minor, 4 weeks major]
3. Approval per requirements above
4. Team notification within 24 hours
5. Update training materials and AI agent prompts

**Emergency**: Product Lead or CEO can make immediate amendments for legal, security, or ethical crises. Retroactive review within 7 days.

**Versioning**: Semantic versioning (MAJOR.MINOR.PATCH). All versions archived.
```

---

## Handling Conflicts and Edge Cases

**When user input contradicts itself:**
1. Flag the conflict with both versions quoted
2. Explain the implications for the constitution
3. Ask which takes precedence (or propose a resolution)
4. Document the resolution in the Preamble or relevant Article

**When the user is vague:**
1. Make a reasonable assumption based on product type and industry norms
2. Mark it: *"Assumption: [X]. Revisit if [Y]."*
3. Proceed — don't block

**When articles conflict with each other during drafting:**
1. Article II's priority ranking is the tiebreaker
2. If the conflict reveals the priority ranking is wrong, surface this to the user
3. Resolve before finalizing — internal inconsistency is the #1 failure mode

**When the user pushes back on an article:**
- Respect their judgment — they know their product
- Offer the trade-off clearly: "Removing this means AI agents won't have guidance on X. Are you comfortable with that?"
- Don't insist on boilerplate they've consciously rejected

---

## Integration with Product Spec Writing

If the user also has the `product-spec-writing` skill, the constitution feeds directly into PRD creation:
- Article II principles → PRD constitutional alignment checks
- Article V vulnerable users → PRD safeguarding requirements
- Article VIII authority matrix → PRD stakeholder sign-off
- Article IX AI guidelines → PRD acceptance criteria for AI-built features

When writing a constitution, consider that it will be used as a reference document for future PRDs. Every clause should be written so a spec writer can directly translate it into testable acceptance criteria.

---

## Best Practices

### DO:
- Keep total document to 3000 words maximum
- Use specific, testable language ("response time < 200ms" not "fast")
- Include examples only when they clarify
- Make it scannable (headers, bullets, checkboxes)
- Focus on non-negotiables
- Test with real scenarios including principle conflicts
- Adapt article depth to product type
- Ensure cross-article consistency

### DON'T:
- Use corporate buzzwords without definition
- Include redundant examples
- Over-elaborate obvious points
- Create lengthy subsections when a bullet works
- Copy from other companies without customization
- Exceed 3000 words
- Force-fit articles that don't apply
- Leave the principle priority ranking vague or absent

---

## Output Format

1. Draft in `/home/claude/` — iterate there
2. Save final version as `[product-name]-constitution.md` in `/mnt/user-data/outputs/`
3. Use `present_files` tool to share with the user
4. Provide a brief summary (3-5 sentences) covering: key decisions made, assumptions flagged, and any items needing user validation
5. Do NOT recite the entire constitution back — the user can read it

**File formatting:**
- Version number and date in header
- Clear hierarchy (H1 for title, H2 for articles, H3 for sections)
- Checkboxes (✓/✗) for examples
- Bold for emphasis on key terms
- Tables for authority matrices
- Target: 3000 words ±200 words

---

## Final Validation Checklist

Before delivery, verify every item:

### Structure
- [ ] All 10 articles present (or explicitly scoped out with rationale)
- [ ] Version number and date included
- [ ] Markdown renders properly

### Specificity
- [ ] Each principle has clear statement and concrete example
- [ ] Design principles are product-specific (not generic platitudes)
- [ ] AI guidelines are testable — an agent can unambiguously evaluate compliance
- [ ] Quantified standards where possible (px, ms, %, ratios)

### Consistency
- [ ] Article II priority ranking matches Article VIII conflict resolution
- [ ] Article IV design standards align with Article V accessibility requirements
- [ ] Article IX quality checklists reference standards from other articles
- [ ] Authority levels consistent between Articles VIII and IX
- [ ] Terminology is consistent throughout

### Completeness
- [ ] Tested against 2-3 hypothetical feature scenarios
- [ ] At least one scenario involves a principle conflict
- [ ] Total word count ≤ 3200 words
- [ ] All assumptions clearly marked
- [ ] No placeholders like [TBD] remain (replace with explicit assumptions)

### AI Readability
- [ ] An AI coding agent could parse this as a system prompt and act on it
- [ ] Rules are binary or have clear thresholds — no subjective judgment required
- [ ] Escalation triggers are unambiguous