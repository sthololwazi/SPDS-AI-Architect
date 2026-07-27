
---
name: skill-capture
description: >-
  Scan your project and Claude directories to find, catalog, and export a JSON list of all available skills. Use this whenever the user asks what skills they have, wants to list, catalog, capture, export, or review their installed skills, or needs a complete inventory of skill names and descriptions. If the user seems unsure of what skills exist or wants an overview of their toolset, trigger this skill proactively.
---

## Steps

1. **Search for SKILL.md files**:
   - Walk the workspace directory recursively for `**/SKILL.md` files.
   - Also check standard locations: `.claude/skills/`, `~/.claude/skills/`.
2. **Parse metadata**: For each SKILL.md found, extract the YAML frontmatter (`name` and `description`).
3. **Compile JSON**: Build the following structure:
   ```json
   {
     "scanned_at": "<timestamp>",
     "workspace": "<workspace root>",
     "total_skills": <number>,
     "skills": [
       {
         "name": "...",
         "description": "...",
         "path": "<relative path to skill folder>"
       }
     ]
   }
   ```
4. **Save output**: Write the JSON to `available-skills.json` in the workspace root.
5. **Present to user**: Tell the user how many skills were found and what the file path is.
