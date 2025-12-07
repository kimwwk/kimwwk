# GitHub Repository Management Conventions

## Description Guidelines

**Focus on WHY the repo exists:**
- Primary: Purpose/motivation for creating the repo
- Secondary: Tech stack (only if repo was for testing/learning that tech)
- Keep it concise (1-2 sentences)

**Examples:**
- Good: "Exploring AI-to-database direct interaction without service layers"
- Good: "Personal portfolio website showcasing projects"
- Avoid: Just listing technologies without context

## Topics Guidelines

**Priority order:**
1. **Status** (if applicable): `deprecated`, `archived`
   - For deprecated repos: `deprecated` MUST be the FIRST topic
2. **Purpose**: Special-meaning tags that describe why the repo exists
3. **Important tech**: Technologies that are significant to the repo's purpose
   - Use lowercase with hyphens: `ai-agent`, `full-stack`, `react`, `nodejs`
   - 3-8 tags maximum

### Special-Meaning Tags

**Purpose Tags:**
- `exploration` - Tech exploration projects (testing/learning specific technologies)
- `app-idea` - App concepts/ideas, not tech showcase but product ideas
- `template-project` - Reusable templates for future projects
- `product-launch` - Test-launched products or product experiments
- `personal-ai-ideas` - Personal AI assistant/automation exploration
- `agentic-system` - Multi-agent or autonomous agent systems
- `portfolio` - Portfolio websites
- `profile` - GitHub profile repositories

**Status Tags:**
- `deprecated` - Old projects no longer maintained (MUST be first topic)
- `archived` - Completed/discontinued projects

## Notes File Markers

- `?` = Need suggestions from Claude Code
- `?(text)` = User's idea, need confirmation
- `?((text))` = Claude Code asking for clarification
