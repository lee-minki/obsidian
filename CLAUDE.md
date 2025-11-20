# CLAUDE.md - AI Assistant Guide for Obsidian Vault

This document provides comprehensive guidance for AI assistants working with this Obsidian personal knowledge management vault.

## Repository Overview

**Type:** Obsidian Vault (Personal Knowledge Management System)
**Purpose:** Note-taking, knowledge organization, and information linking
**Technology:** Markdown files with Obsidian-specific extensions
**Version Control:** Git-based with branch naming convention `claude/claude-md-*`

## Codebase Structure

```
/home/user/obsidian/
├── .obsidian/                    # Obsidian configuration (DO NOT manually edit)
│   ├── app.json                  # Application settings
│   ├── appearance.json           # Theme and UI customization
│   ├── core-plugins.json         # Plugin enable/disable configuration
│   ├── graph.json                # Knowledge graph visualization settings
│   └── workspace.json            # Layout, panels, and UI state
├── .git/                         # Git version control
├── Welcome.md                    # Default entry note
└── [future notes].md             # User-created markdown notes
```

### Key Characteristics

- **Flat or Hierarchical:** Notes can be organized in folders or kept flat
- **Markdown-Native:** All content stored as `.md` files with standard markdown
- **Configuration-Driven:** `.obsidian/` directory controls all app behavior
- **Link-Based:** Notes interconnected via `[[wikilinks]]` and standard `[links](url)`
- **Portable:** Plain text files ensure future-proof, platform-independent knowledge storage

## Technology Stack

### Core Technologies
- **Obsidian v1.x:** Electron-based knowledge management application
- **Markdown:** CommonMark with Obsidian extensions
- **JSON:** Configuration format for `.obsidian/` files
- **Git:** Version control and synchronization

### Enabled Core Plugins

The following Obsidian core plugins are **enabled** (`.obsidian/core-plugins.json:L1-33`):

| Plugin | Purpose |
|--------|---------|
| `file-explorer` | Navigate files and folders in sidebar |
| `global-search` | Full-text search across all notes |
| `switcher` | Quick file switcher (Cmd/Ctrl+O) |
| `graph` | Visual knowledge graph of note connections |
| `backlink` | See which notes link to current note |
| `outgoing-link` | See links from current note to others |
| `canvas` | Visual boards for organizing notes and ideas |
| `tag-pane` | Browse and search by tags |
| `page-preview` | Hover preview of linked notes |
| `daily-notes` | Create daily note templates |
| `templates` | Insert pre-defined note templates |
| `note-composer` | Merge and split notes |
| `command-palette` | Quick command access (Cmd/Ctrl+P) |
| `editor-status` | Word count and cursor position |
| `bookmarks` | Star important notes/searches |
| `outline` | Table of contents for current note |
| `word-count` | Character and word statistics |
| `file-recovery` | Automatic backups and recovery |
| `sync` | Obsidian Sync support |
| `bases` | Database-like features for notes |

### Disabled Core Plugins

These plugins are **disabled** and should not be referenced:
- `slash-command`, `footnotes`, `properties`, `markdown-importer`, `zk-prefixer`, `random-note`, `slides`, `audio-recorder`, `workspaces`, `publish`, `webviewer`

## Development Workflows

### Creating and Editing Notes

**Creating New Notes:**
```bash
# Option 1: Create file directly
touch "Topic Name.md"

# Option 2: Use Write tool
# Write markdown content to /home/user/obsidian/Note Name.md
```

**Note Naming Conventions:**
- Use descriptive, human-readable names: `Project Planning.md`
- Spaces are allowed and encouraged
- Avoid special characters: `/ \ : * ? " < > |`
- Keep names concise but meaningful

**Editing Notes:**
- Use the `Edit` tool for precise changes
- Use the `Write` tool only for new notes or complete rewrites
- Always read the note first before editing

### Markdown Syntax

#### Standard Markdown
```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text**
*Italic text*
~~Strikethrough~~

- Unordered list
- Item 2

1. Ordered list
2. Item 2

[External link](https://example.com)

![Image](image.png)

`inline code`

​```python
code block
​```
```

#### Obsidian-Specific Syntax

**Wikilinks (Internal Linking):**
```markdown
[[Note Name]]                    # Link to another note
[[Note Name|Display Text]]       # Link with custom text
[[Note Name#Heading]]            # Link to specific heading
[[Note Name#^block-id]]          # Link to specific block
```

**Embedding:**
```markdown
![[Other Note]]                  # Embed entire note
![[Other Note#Heading]]          # Embed specific section
![[image.png]]                   # Embed image
```

**Tags:**
```markdown
#tag
#nested/tag/structure
#multi-word-tag
```

**Callouts:**
```markdown
> [!note]
> This is a note callout

> [!warning]
> This is a warning

> [!tip]
> This is a tip
```

**Footnotes:**
```markdown
This is a sentence[^1].

[^1]: This is the footnote.
```

### Organizing Knowledge

**Recommended Patterns:**

1. **Topic-Based Folders:**
   ```
   Projects/
   References/
   Daily Notes/
   Templates/
   ```

2. **MOC (Map of Content) Notes:**
   - Create index notes that link to related content
   - Example: `Programming MOC.md` links to all programming notes

3. **Zettelkasten Principles:**
   - Atomic notes (one idea per note)
   - Liberal linking between related concepts
   - Use tags sparingly, favor links

4. **PARA Method:**
   ```
   Projects/    # Active work
   Areas/       # Ongoing responsibilities
   Resources/   # Reference material
   Archives/    # Inactive items
   ```

### Working with Links and Backlinks

**Creating Effective Links:**
- Link concepts, not just references
- Use descriptive link text: `[[Git Workflow|workflow]]`
- Create bidirectional links when relationships are mutual
- Use the graph view to visualize connections

**Backlinks Panel:**
- Shows all notes that link to the current note
- Reveals unexpected connections
- Helps build knowledge clusters

### Daily Notes Workflow

```markdown
# 2025-11-20

## Today's Focus
- Task 1
- Task 2

## Notes
[[Meeting with Team]]
- Key decision: ...

## Ideas
#idea Need to explore [[Topic X]]

## References
- [[Project Alpha]]
```

### Templates

Create templates in a `Templates/` folder:

```markdown
---
created: {{date}}
tags:
---

# {{title}}

## Overview

## Details

## References
```

## Git Workflow

### Branch Strategy

**Development Branch:**
```
claude/claude-md-mi7gz0acjxflcu35-01FuetimS2QwxRK7YAThC4Md
```

**Important Rules:**
1. **Always develop on the designated `claude/` branch**
2. **Never push to main/master without explicit permission**
3. **Branch names must start with `claude/` and end with session ID**
4. **Use descriptive commit messages that explain content changes**

### Committing Changes

**When to Commit:**
- After adding/modifying significant notes
- After reorganizing vault structure
- After completing a logical unit of work
- When requested by the user

**Commit Message Format:**
```bash
git commit -m "$(cat <<'EOF'
Add notes on [topic]

- Created [Note 1] covering X
- Updated [Note 2] with additional Y
- Organized notes into [folder structure]
EOF
)"
```

**What NOT to Commit:**
- `.obsidian/workspace.json` (contains UI state, frequently changes)
- `.obsidian/cache` (if present)
- Personal workspace settings (optional, discuss with user)

**What TO Commit:**
- All `.md` note files
- `.obsidian/core-plugins.json` (plugin configuration)
- `.obsidian/app.json` (app settings)
- `.obsidian/appearance.json` (theme settings)
- `.obsidian/graph.json` (graph settings)
- Custom CSS snippets (`.obsidian/snippets/`)
- Community plugin settings (`.obsidian/plugins/`)

### Git Operations

**Push Changes:**
```bash
git push -u origin claude/claude-md-mi7gz0acjxflcu35-01FuetimS2QwxRK7YAThC4Md
```

**Pull Changes:**
```bash
git pull origin claude/claude-md-mi7gz0acjxflcu35-01FuetimS2QwxRK7YAThC4Md
```

**Check Status:**
```bash
git status
git log --oneline -5
```

## Key Conventions for AI Assistants

### DO ✅

1. **Read Before Writing:**
   - Always read existing notes before editing
   - Understand the vault structure before creating new notes

2. **Use Proper Markdown:**
   - Follow Obsidian markdown syntax
   - Use wikilinks `[[note]]` for internal references
   - Use standard links `[text](url)` for external URLs

3. **Maintain Structure:**
   - Respect existing folder organization
   - Create folders when organizing related notes
   - Use consistent naming conventions

4. **Create Meaningful Links:**
   - Link related concepts liberally
   - Use descriptive link text
   - Build knowledge graphs through connections

5. **Preserve Metadata:**
   - Keep YAML frontmatter intact
   - Maintain existing tags
   - Preserve date stamps and authors

6. **Version Control Best Practices:**
   - Commit logically related changes together
   - Write clear, descriptive commit messages
   - Check git status before committing
   - Push changes when requested

7. **Respect Plugin Configuration:**
   - Don't manually edit `.obsidian/*.json` files unless specifically requested
   - Understand which plugins are enabled before suggesting features
   - Reference plugin-specific syntax only if plugin is enabled

### DON'T ❌

1. **Never Manually Edit Configuration:**
   - Don't modify `.obsidian/workspace.json` (UI state)
   - Don't edit `.obsidian/core-plugins.json` without explicit request
   - Configuration changes should be done through Obsidian UI

2. **Avoid Breaking Links:**
   - Don't rename files without updating references
   - Don't move notes without checking backlinks
   - Don't delete notes that are linked from others

3. **Don't Assume Plugin Features:**
   - Don't use syntax for disabled plugins
   - Don't reference features not available in core plugins
   - Check enabled plugins list before suggesting workflows

4. **Never Commit Without Context:**
   - Don't commit workspace state unnecessarily
   - Don't commit cache files
   - Don't commit without clear commit message

5. **Avoid Over-Structuring:**
   - Don't create excessive folder hierarchies upfront
   - Don't force rigid organization
   - Let structure emerge organically from content

6. **Don't Create Orphan Notes:**
   - Every note should connect to at least one other note
   - New notes should integrate into existing knowledge graph
   - Use MOC notes to organize clusters

## Common Tasks

### Task: Create a New Note

```bash
# 1. Decide on note name and location
# 2. Create note with proper frontmatter
# 3. Add content with relevant links
# 4. Link from related existing notes
```

Example:
```markdown
---
created: 2025-11-20
tags: #topic #reference
---

# Note Title

## Overview
Brief description of the topic.

## Details
Main content with [[Related Note]] references.

## See Also
- [[Another Related Note]]
- [[MOC - Main Topic]]
```

### Task: Reorganize Vault Structure

```bash
# 1. Analyze current structure
# 2. Propose new organization to user
# 3. Create folder structure
# 4. Move notes (ensure no broken links)
# 5. Update MOC notes
# 6. Commit changes
```

### Task: Create a Map of Content (MOC)

```markdown
# MOC - [Topic Name]

A central hub for organizing notes about [topic].

## Core Concepts
- [[Concept 1]]
- [[Concept 2]]
- [[Concept 3]]

## Related Areas
- [[Related MOC 1]]
- [[Related MOC 2]]

## Resources
- [[Reference 1]]
- [[Guide 1]]

## Projects
- [[Project using this topic]]
```

### Task: Search for Information

```bash
# Use Grep tool to search note content:
# - pattern: search term
# - glob: "*.md" (markdown files only)
# - output_mode: "content" (to see context)
```

### Task: Analyze Knowledge Graph

```bash
# 1. Search for highly linked notes (hubs)
# 2. Identify orphan notes (no links)
# 3. Find related topics for linking
# 4. Suggest connections
```

## Workspace Configuration

The current workspace (`.obsidian/workspace.json:L1-192`) is configured with:

**Layout:**
- **Left Panel (300px):** File explorer, Search, Bookmarks
- **Center Panel:** Markdown editor + Graph view (split vertical)
- **Right Panel (collapsed):** Backlinks, Outgoing links, Tags, Outline

**Active Note:** `Welcome.md`

**Ribbon Icons:**
- Quick switcher
- Graph view
- Canvas
- Daily notes
- Templates
- Command palette
- Bases

## Troubleshooting

### Broken Links
```bash
# Search for broken link pattern
grep -r "\[\[.*\]\]" . --include="*.md"
# Manually verify each link target exists
```

### Orphan Notes
```bash
# Find notes without any wikilinks
grep -L "\[\[" *.md
```

### Large Vault Performance
- Consider archiving old notes
- Split large notes into smaller atomic notes
- Disable unused plugins
- Avoid very large daily notes

## Best Practices for AI Assistants

1. **Understand User Intent:**
   - Clarify organization preferences
   - Ask about naming conventions
   - Confirm before major restructuring

2. **Maintain Knowledge Graph:**
   - Every new note should integrate with existing content
   - Create bidirectional links when appropriate
   - Use tags sparingly, favor explicit links

3. **Incremental Organization:**
   - Don't over-organize empty vault
   - Let structure emerge from content
   - Suggest organization when patterns appear

4. **Content Quality:**
   - Write clear, concise notes
   - Use proper markdown formatting
   - Include context and connections

5. **Version Control Hygiene:**
   - Commit related changes together
   - Write meaningful commit messages
   - Check status before and after commits
   - Push to correct branch

6. **Communication:**
   - Explain structural changes
   - Provide rationale for organization
   - Suggest workflows based on enabled plugins
   - Reference specific file locations with line numbers

## Resources

- **Obsidian Help:** https://help.obsidian.md/
- **Obsidian Forum:** https://forum.obsidian.md/
- **Markdown Guide:** https://www.markdownguide.org/
- **Git Basics:** https://git-scm.com/book/en/v2

## Current State

- **Total Notes:** 1 (`Welcome.md`)
- **Folder Structure:** Flat (root level only)
- **Recent Activity:** Initial setup with default configuration
- **Branch:** `claude/claude-md-mi7gz0acjxflcu35-01FuetimS2QwxRK7YAThC4Md`
- **Last Commit:** `6bafc8d` - "First commit: Initial setup"

---

**Last Updated:** 2025-11-20
**Vault Status:** Initialized and ready for content creation
