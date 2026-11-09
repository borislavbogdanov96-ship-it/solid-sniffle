# Find Skills

Discover and install skills from the open agent skills ecosystem.

Activate when the user asks how to do a task, is looking for a skill, or wants expanded capabilities in a domain.

## Workflow

1. **Identify the need.** Determine the domain (e.g. React, testing, deployment, design) and the specific task the user wants help with.

2. **Check the leaderboard first.** Review [skills.sh](https://skills.sh) for popular, widely installed options before searching.

3. **Search.** Run `npx skills find [query] [--owner <owner>]` with specific keywords. Try alternative terms if results are weak.

4. **Verify quality.** Favor skills with:
   - Over 1K installs
   - Trusted sources (vercel-labs, anthropics, microsoft, etc.)
   - Repositories with substantial GitHub stars
   
   Treat low-install or low-star skills with caution.

5. **Present options.** For each candidate, share:
   - Skill name
   - Purpose (one line)
   - Install count
   - Source (owner/repo)
   - Install command
   - skills.sh link

6. **Install on request.** Run:
   ```
   npx skills add <owner/repo@skill> -g -y
   ```
   `-g` installs globally, `-y` skips prompts.

## Other Commands

| Command | Description |
|---|---|
| `npx skills add <package>` | Install a skill |
| `npx skills find [query]` | Search for skills |
| `npx skills update` | Update all installed skills |
| `npx skills init <name>` | Create a new skill |

## Fallback

If no suitable skill is found, say so clearly and offer to help with the task directly.

---

*Source: [vercel-labs/skills](https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md)*
