---
name: user-docs-generator
description: |
  Use when user asks to create, generate, or write documentation, docs, or user guides.
  Also use when building docs sites, README files, or any instructional content that follows
  the OpenCode/Starlight documentation format.
---

# User Documentation Generator

This skill generates documentation in the OpenCode/Starlight documentation format.

## Documentation Structure

Follow this structure for OpenCode-style docs:

```
docs/
├── src/
│   ├── content/
│   │   └── docs/
│   │       ├── index.mdx          # Main landing page
│   │       ├── config/
│   │       │   └── index.mdx
│   │       ├── usage/
│   │       │   └── index.mdx
│   │       └── ...
│   └── config.mts                 # Starlight config
└── astro.config.mjs
```

## Required Frontmatter

Every MDX file needs:

```mdx
---
title: Page Title
description: Brief description for SEO and navigation
---

# Main Heading

Content...
```

## Documentation Patterns

### Code Blocks

**Terminal window** (preferred for CLI commands):
```mdx
Terminal window

\`\`\`
command to execute
\`\`\`
```

**Code with language**:
```mdx
\`\`\`typescript
const example = "code";
\`\`\`
```

### Callouts

Use these patterns for special content:

```mdx
:::tip
Helpful suggestion for users.
:::

:::note
Important information users should know.
:::

:::caution
Warning about potential issues.
:::

:::danger
Critical warning about dangerous actions.
:::
```

### Tabs

```mdx
- **Using npm**
  
  Terminal window
  
  \`\`\`
  npm install package
  \`\`\`

- **Using yarn**
  
  Terminal window
  
  \`\`\`
  yarn add package
  \`\`\`
```

### Sidebar Navigation

Define in `src/content/docs/` with folder structure. Create `_meta.json` files for custom ordering:

```json
{
  "index": "Intro",
  "getting-started": "Getting Started",
  "api-reference": "API Reference"
}
```

### Internal Links

```mdx
[Link text](/docs/folder/page/)
[Link with anchor](/docs/folder/page/#section)
```

### Images

```mdx
![Alt text](/docs/_images/screenshot.png)
```

## Page Sections

Organize pages with these conventions:

1. **H1** - Page title (only one per page)
2. **H2** - Major sections (##)
3. **H3** - Subsections (###)
4. **H4** - Detailed points (####)

Include "On this page" TOC by using ` On## this page` at the end of H2 sections.

## Config File

Create `astro.config.mjs` with Starlight:

```javascript
import { defineConfig } from 'astro/config';
import starlight from '@astrojs/starlight';

export default defineConfig({
  integrations: [
    starlight({
      title: 'Your Docs Title',
      social: {
        github: 'https://github.com/yourorg/yourproject',
      },
      sidebar: [
        {
          label: 'Getting Started',
          items: [
            { label: 'Introduction', link: '/guides/intro/' },
            { label: 'Installation', link: '/guides/install/' },
          ],
        },
      ],
      customCss: ['./src/styles/custom.css'],
    }),
  ],
});
```

## Quick Start

When user asks for docs, ask:

1. What is the project name?
2. What are the main sections/topics?
3. Do you have existing documentation to migrate?
4. What is the project URL for links?

Then create the directory structure and sample pages following the patterns above.
