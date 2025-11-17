# CLAUDE.md - AI Assistant Guide for Mistral Platform Docs

This document provides comprehensive guidance for AI assistants (like Claude) working on the Mistral AI platform documentation repository. It explains the codebase structure, development workflows, conventions, and best practices.

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflow](#development-workflow)
5. [File Conventions](#file-conventions)
6. [Content Guidelines](#content-guidelines)
7. [Common Tasks](#common-tasks)
8. [Testing & Quality](#testing--quality)
9. [Deployment Process](#deployment-process)
10. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Purpose

This is the **public documentation repository** for Mistral AI's platform, APIs, and Large Language Models. It serves developers, data scientists, and organizations using Mistral AI's services.

### Key Information

- **Production URL**: https://docs.mistral.ai
- **Repository**: mistralai/platform-docs-public
- **Framework**: Docusaurus 3.5.2
- **License**: See LICENSE file
- **Current Version**: Tracked in `version.txt`

### Repository Type

This is a **documentation-only** repository. It does not contain application code, APIs, or model implementations. All code examples are for demonstration purposes only.

---

## Codebase Structure

### Directory Layout

```
platform-docs-public/
├── .github/
│   └── workflows/
│       └── build_publish.yaml          # CI/CD for version releases
├── blog/                               # Blog posts (currently minimal)
├── docs/                               # Main documentation content
│   ├── getting-started/                # Onboarding documentation
│   │   ├── quickstart.mdx
│   │   ├── models/                     # Model documentation
│   │   └── stories_sections/           # User stories
│   ├── capabilities/                   # Feature documentation
│   │   ├── code-generation.mdx
│   │   ├── structured-output/
│   │   ├── embeddings/
│   │   ├── finetuning/
│   │   └── OCR/
│   ├── agents/                         # Agent development
│   │   ├── function_calling.md
│   │   ├── agents.md
│   │   ├── mcp.md
│   │   └── connectors/
│   ├── deployment/                     # Deployment guides
│   │   ├── laplateforme/               # Mistral's platform
│   │   ├── cloud/                      # Cloud providers
│   │   └── self-deployment/            # Self-hosting
│   └── guides/                         # Advanced guides
│       ├── basic-RAG.md
│       ├── tokenization.mdx
│       ├── evaluation.md
│       └── contribute/
├── src/
│   ├── components/                     # React components
│   │   └── HomepageFeatures/
│   ├── css/
│   │   └── custom.css                  # Custom styling
│   └── pages/                          # Custom pages
├── static/
│   └── img/                            # Images and assets
├── babel.config.js                     # Babel configuration
├── docusaurus.config.js                # Main site configuration
├── sidebars.js                         # Sidebar navigation
├── openapi.yaml                        # API specification
├── package.json                        # Dependencies
├── pnpm-lock.yaml                      # Lock file
├── tsconfig.json                       # TypeScript config
└── version.txt                         # Current version
```

### Documentation Organization

The documentation follows a **hierarchical structure** with five main sections:

1. **Getting Started**: First-time user onboarding
2. **Capabilities**: Feature-specific documentation
3. **Agents**: Agent development and tools
4. **Deployment**: Platform and self-hosting guides
5. **Guides**: Advanced topics and best practices

---

## Technology Stack

### Core Dependencies

| Technology | Version | Purpose |
|------------|---------|---------|
| **Docusaurus** | 3.5.2 | Static site generator |
| **React** | 18.3.1 | UI components |
| **TypeScript** | 5.5.4 | Type safety |
| **pnpm** | 9.8.0 | Package manager |
| **Node.js** | >=18.0 | Runtime |

### Key Plugins

- **Redocusaurus** (2.1.1): Renders OpenAPI specification at `/api/`
- **docusaurus-lunr-search** (3.4.0): Local search functionality
- **@easyops-cn/docusaurus-search-local** (0.44.5): Alternative search
- **prism-react-renderer** (2.3.1): Syntax highlighting

### File Formats

- **MDX** (`.mdx`): Markdown with React component support
- **Markdown** (`.md`): Standard markdown files
- **TypeScript** (`.tsx`, `.ts`): Component and configuration files
- **YAML** (`.yaml`): OpenAPI specification
- **CSS** (`.css`): Styling

---

## Development Workflow

### Initial Setup

```bash
# 1. Clone repository
git clone https://github.com/mistralai/platform-docs-public.git
cd platform-docs-public

# 2. Install dependencies
pnpm install

# 3. Start development server
pnpm start
```

The dev server runs at `http://0.0.0.0:3030` by default.

### Available Commands

```bash
# Development
pnpm start              # Start dev server (localhost:3030)
pnpm build              # Build for production
pnpm serve              # Serve production build locally

# Maintenance
pnpm clear              # Clear cache
pnpm typecheck          # Run TypeScript checks

# Docusaurus-specific
pnpm docusaurus         # Direct Docusaurus CLI access
pnpm swizzle            # Customize theme components
```

### Git Workflow

1. **Create feature branch** from main
2. **Make changes** to documentation
3. **Test locally** with `pnpm start`
4. **Build** with `pnpm build` to ensure no errors
5. **Commit** with descriptive messages
6. **Push** and create Pull Request
7. **PR Review** by maintainers
8. **Merge** to main

### Version Release Process

Versions are managed through **git tags**:

1. Tag commit with `v*.*.*` format (e.g., `v0.0.152`)
2. Push tag triggers `.github/workflows/build_publish.yaml`
3. Workflow updates `version.txt` and creates PR
4. PR merged automatically deploys to production

---

## File Conventions

### Documentation Files

#### Frontmatter (Required)

Every documentation file should have YAML frontmatter:

```mdx
---
id: unique-identifier
title: Display Title
sidebar_position: 1.2
---
```

**Fields:**
- `id`: Unique identifier (lowercase, hyphens)
- `title`: Display title (readable format)
- `sidebar_position`: Numerical ordering (e.g., 1.2, 2.1)

#### Category Configuration

Each directory should have `_category_.json`:

```json
{
  "label": "Display Name",
  "position": 2,
  "collapsible": true,
  "collapsed": false
}
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| **Documentation files** | lowercase-with-hyphens.mdx | `code-generation.mdx` |
| **Directory names** | lowercase-with-hyphens | `getting-started/` |
| **React components** | PascalCase.tsx | `HomepageFeatures.tsx` |
| **CSS modules** | kebab-case.module.css | `index.module.css` |
| **Images** | lowercase-hyphens.ext | `mistral-logo.svg` |

### File Organization

- **Section files**: Should be in `_sections` subdirectory if included in parent
- **Private files**: Prefix with underscore `_filename.md` if not shown in sidebar
- **Assets**: Store in `/static/img/` with descriptive names

---

## Content Guidelines

### Writing Style

1. **Clear and Concise**: Use simple language, avoid jargon
2. **Action-Oriented**: Start with verbs (e.g., "Create", "Deploy", "Configure")
3. **User-Focused**: Write from the user's perspective
4. **Consistent Terminology**: Use the same terms throughout
5. **Inclusive**: Use gender-neutral language

### Code Examples

#### Multi-Language Tabs

Always provide examples in **Python**, **TypeScript**, and **cURL**:

```mdx
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs groupId="code">
  <TabItem value="python" label="python" default>
```python
# Python example
```
  </TabItem>

  <TabItem value="typescript" label="typescript">
```typescript
// TypeScript example
```
  </TabItem>

  <TabItem value="curl" label="curl">
```bash
# cURL example
```
  </TabItem>
</Tabs>
```

#### Code Block Requirements

- Use **syntax highlighting** with proper language tags
- Include **complete, runnable examples** when possible
- Add **comments** to explain complex code
- Use **environment variables** for API keys (never hardcode)
- Test examples to ensure they work

### Links

#### Internal Links

```mdx
[Link text](/path/to/page)           # Absolute path from docs root
[Link text](./relative-page)         # Relative to current file
[Link text](../parent/sibling)       # Relative with parent navigation
```

#### External Links

- Use full HTTPS URLs
- **Must** start with `https://` or `http://` (not relative)
- Consider using reference-style links for maintainability:

```mdx
[platform_url]: https://console.mistral.ai/

Visit [La Plateforme][platform_url].
```

### Special Components

#### Admonitions

```mdx
:::note
Standard note
:::

:::tip
Helpful tip
:::

:::important
Important information
:::

:::warning
Warning message
:::

:::danger
Critical warning
:::
```

#### Images

```mdx
![Alt text](/img/image-name.svg)
```

Images should:
- Be in SVG format when possible (scalable)
- Have descriptive alt text
- Be stored in `/static/img/`

---

## Common Tasks

### Adding a New Documentation Page

1. **Create file** in appropriate directory:
   ```bash
   touch docs/guides/my-new-guide.mdx
   ```

2. **Add frontmatter**:
   ```mdx
   ---
   id: my-new-guide
   title: My New Guide
   sidebar_position: 5
   ---
   ```

3. **Write content** following guidelines

4. **Update sidebar** (if not using autogenerated):
   - Edit `sidebars.js` if manual sidebar
   - Or rely on `{type: 'autogenerated', dirName: 'guides'}`

5. **Test locally**:
   ```bash
   pnpm start
   ```

### Updating API Documentation

The API docs are generated from `openapi.yaml`:

1. **Edit openapi.yaml** with changes
2. **Validate** the OpenAPI spec:
   ```bash
   # Use online validator or tool
   # https://editor.swagger.io/
   ```
3. **Test** by viewing `/api/` route locally
4. **Commit** the updated spec

### Adding Images

1. **Save image** to `/static/img/`
   ```bash
   cp my-image.svg static/img/my-image.svg
   ```

2. **Reference** in documentation:
   ```mdx
   ![Description](/img/my-image.svg)
   ```

3. **Verify** image displays correctly locally

### Modifying Navigation

Navigation is defined in `sidebars.js`:

```javascript
const sidebars = {
  mainDocSidebar: [
    {
      type: 'html',
      value: 'Section Label',
      className: 'menu-label'
    },
    {type: 'autogenerated', dirName: 'section-name'},
  ],
};
```

**Options:**
- `autogenerated`: Automatically creates sidebar from directory
- `doc`: Links to single document
- `category`: Creates expandable category
- `html`: Custom HTML (for labels)

### Creating Custom Components

1. **Create component** in `src/components/`:
   ```typescript
   // src/components/MyComponent/index.tsx
   import React from 'react';

   export default function MyComponent() {
     return <div>My Component</div>;
   }
   ```

2. **Import in MDX**:
   ```mdx
   import MyComponent from '@site/src/components/MyComponent';

   <MyComponent />
   ```

### Updating Styles

Global styles are in `src/css/custom.css`:

```css
:root {
  --ifm-color-primary: #ff7000;  /* Mistral orange */
  --ifm-font-family-base: system-ui;
}
```

Component-specific styles use CSS modules:
```css
/* styles.module.css */
.myClass {
  color: red;
}
```

---

## Testing & Quality

### Pre-Commit Checklist

Before committing changes:

- [ ] Run `pnpm start` - verify changes locally
- [ ] Run `pnpm build` - ensure build succeeds
- [ ] Run `pnpm typecheck` - no TypeScript errors
- [ ] Check all links work (internal and external)
- [ ] Verify code examples are correct and tested
- [ ] Check spelling and grammar
- [ ] Ensure images load correctly
- [ ] Test responsive layout (mobile, tablet, desktop)
- [ ] Verify dark mode appearance

### Build Validation

The build process is **strict** and will fail on:

- Broken internal links (`onBrokenLinks: "throw"`)
- Invalid frontmatter
- Missing imported components
- TypeScript errors
- Invalid MDX syntax

### Link Checking

Currently **manual**. Check links by:

1. Building the site: `pnpm build`
2. Serving locally: `pnpm serve`
3. Manually testing links
4. Consider using link checker tools

**Recommendation**: Add automated link checking to CI.

### Testing Code Examples

Code examples should be:

1. **Syntactically correct**
2. **Executable** (when possible)
3. **Using current API versions**
4. **Following best practices**

Test Python examples:
```bash
python3 example.py
```

Test TypeScript examples:
```bash
npx tsx example.ts
```

---

## Deployment Process

### Automated Deployment

Deployment is **fully automated** via GitHub Actions.

**Trigger**: Push a tag matching `v*.*.*`

```bash
git tag v0.0.153
git push origin v0.0.153
```

**Workflow** (`.github/workflows/build_publish.yaml`):

1. **Checkout** repository
2. **Sync** with public repository
3. **Create branch** `doc/v0.0.153`
4. **Update** `version.txt`
5. **Apply changes** (excluding `.github`)
6. **Push** to public repo
7. **Create PR** automatically
8. **Merge** triggers production deployment

### Manual Deployment Considerations

If manual deployment is needed:

```bash
# Build for production
pnpm build

# Output is in build/ directory
# Deploy to hosting provider of choice
```

The `build/` directory contains static HTML, CSS, and JS.

### Environment Variables

None required for build. API examples use:

- `MISTRAL_API_KEY` - User-provided (not in repo)

### Configuration

Main configuration in `docusaurus.config.js`:

```javascript
module.exports = {
  title: "Mistral AI Large Language Models",
  url: "https://docs.mistral.ai",
  baseUrl: "/",
  organizationName: "mistralai",
  projectName: "platform-docs",
  // ... more config
};
```

**Important settings:**
- `url`: Production URL
- `baseUrl`: Path prefix (use `/` for root)
- `onBrokenLinks`: Set to `"throw"` (strict checking)
- `trailingSlash`: Set to `true`

---

## Troubleshooting

### Common Issues

#### 1. Build Fails with "Cannot find module"

**Cause**: Missing dependencies

**Solution**:
```bash
rm -rf node_modules pnpm-lock.yaml
pnpm install
```

#### 2. "Broken links detected"

**Cause**: Invalid internal links

**Solution**:
- Check link paths (must start with `/` for absolute)
- Verify target file exists
- Check file `id` matches link

#### 3. Component Import Errors

**Cause**: Incorrect import path

**Solution**:
Use `@site` alias:
```javascript
import Component from '@site/src/components/Component';
```

#### 4. MDX Syntax Errors

**Cause**: Invalid MDX (mixing markdown and JSX)

**Solution**:
- Close all JSX tags properly
- Use `{/* comments */}` in JSX context
- Use blank lines around JSX blocks

#### 5. Search Not Working

**Cause**: Search index not built or multiple search plugins

**Solution**:
```bash
pnpm clear
pnpm build
```

Consider removing duplicate search plugin from config.

#### 6. Styles Not Applying

**Cause**: CSS module not imported or specificity issues

**Solution**:
- Import CSS module: `import styles from './styles.module.css'`
- Use className: `className={styles.myClass}`
- Check browser DevTools for specificity conflicts

#### 7. Dark Mode Issues

**Cause**: Colors not defined for both themes

**Solution**:
Define both light and dark variables in `custom.css`:
```css
:root {
  --ifm-color-primary: #ff7000;
}

[data-theme='dark'] {
  --ifm-color-primary: #ff8533;
}
```

### Getting Help

1. **Docusaurus Docs**: https://docusaurus.io/docs
2. **Docusaurus Discord**: https://discord.gg/docusaurus
3. **Mistral Discord**: https://discord.gg/mistralai
4. **GitHub Issues**: https://github.com/mistralai/platform-docs-public/issues

---

## Best Practices for AI Assistants

### When Adding Content

1. **Match existing style**: Read similar documents first
2. **Use templates**: Copy structure from existing pages
3. **Maintain consistency**: Follow naming conventions exactly
4. **Test thoroughly**: Build and view locally before committing
5. **Preserve quality**: Don't introduce typos or broken links

### When Refactoring

1. **Understand impact**: Documentation links may be public bookmarks
2. **Use redirects**: Create redirects for moved/renamed pages
3. **Update internal links**: Search for references before renaming
4. **Check sidebar**: Update `sidebars.js` if needed
5. **Communicate changes**: Document what changed and why

### When Fixing Issues

1. **Identify root cause**: Don't just fix symptoms
2. **Check related pages**: Issue may exist elsewhere
3. **Verify fix works**: Test the specific scenario
4. **Document the fix**: Add comments if non-obvious
5. **Consider prevention**: Could this be caught automatically?

### Code Review Mindset

When reviewing or modifying documentation:

- **Accuracy**: Is the information correct?
- **Completeness**: Are examples complete and runnable?
- **Clarity**: Will users understand this?
- **Consistency**: Does it match existing documentation?
- **Accessibility**: Can all users access this content?
- **SEO**: Are titles and headings descriptive?

### Special Considerations

1. **API Keys**: Never hardcode, always use environment variables
2. **External URLs**: Always use HTTPS
3. **Version Numbers**: Keep examples version-agnostic when possible
4. **Deprecations**: Mark clearly and provide migration guides
5. **Breaking Changes**: Document prominently with migration path

---

## Quick Reference

### File Locations

| Need | Location |
|------|----------|
| Documentation content | `/docs/**/*.mdx` |
| Site configuration | `/docusaurus.config.js` |
| Sidebar config | `/sidebars.js` |
| Custom CSS | `/src/css/custom.css` |
| React components | `/src/components/` |
| Images/assets | `/static/img/` |
| API spec | `/openapi.yaml` |
| CI/CD workflow | `/.github/workflows/` |

### Useful Commands

```bash
# Development
pnpm install           # Install dependencies
pnpm start            # Start dev server
pnpm build            # Production build
pnpm serve            # Serve production build

# Debugging
pnpm clear            # Clear cache
pnpm typecheck        # Check TypeScript
node --version        # Check Node version
pnpm --version        # Check pnpm version

# Git
git status            # Check changes
git log --oneline -5  # Recent commits
git tag               # List tags
```

### Important URLs

- **Production**: https://docs.mistral.ai
- **Platform**: https://console.mistral.ai
- **Chat**: https://chat.mistral.ai
- **API**: https://api.mistral.ai
- **GitHub**: https://github.com/mistralai
- **Discord**: https://discord.gg/mistralai

---

## Contributing Guidelines

### For AI Assistants

When making changes as an AI assistant:

1. **Understand context**: Read related documentation first
2. **Ask clarifying questions**: If user request is ambiguous
3. **Explain changes**: Describe what you're changing and why
4. **Test before committing**: Always verify changes work
5. **Follow conventions**: Match existing patterns exactly
6. **Document decisions**: Explain non-obvious choices
7. **Be conservative**: Prefer small, focused changes
8. **Seek approval**: Ask before major refactoring

### Pull Request Guidelines

Good PR descriptions include:

- **What changed**: Summary of modifications
- **Why**: Reason for the change
- **How to test**: Steps to verify the change
- **Screenshots**: For visual changes
- **Related issues**: Link to GitHub issues

### Commit Message Format

```
<type>: <short summary>

<optional longer description>

<optional footer>
```

**Types**: `docs`, `fix`, `feat`, `refactor`, `style`, `test`, `chore`

**Examples**:
```
docs: add Python code example to RAG guide

fix: correct broken link in deployment docs

feat: add new section on fine-tuning classifiers
```

---

## Appendix

### Docusaurus Conventions

- Routes match file paths (e.g., `/docs/guides/rag.md` → `/guides/rag`)
- Index files become directory routes (e.g., `/docs/guides/index.md` → `/guides/`)
- Frontmatter `id` can override URL slug
- `sidebar_position` controls ordering (can be decimal: 1.5)

### MDX Features

MDX allows React components in Markdown:

```mdx
import Component from './Component';

# Heading

<Component prop="value" />

Regular markdown **works too**.
```

### React Component Imports

Always import from `@site/`:

```javascript
import MyComponent from '@site/src/components/MyComponent';
import myImage from '@site/static/img/my-image.png';
```

### Search Functionality

The site uses Lunr for client-side search:

- Indexes during build time
- Searches titles, headings, and content
- No server required
- Works offline

### Prism Language Support

Additional languages configured in `docusaurus.config.js`:

```javascript
prism: {
  additionalLanguages: ['bash', 'diff', 'json'],
}
```

Add more as needed for code examples.

---

## Conclusion

This CLAUDE.md file serves as a comprehensive guide for AI assistants working on the Mistral AI platform documentation. It covers structure, conventions, workflows, and best practices to ensure consistent, high-quality documentation.

For questions or updates to this guide, please open an issue or PR in the repository.

**Last Updated**: 2025-11-17
**Version**: 1.0.0
