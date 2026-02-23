# Documentation Templates

## Full Page Template

```mdx
---
title: Page Title
description: A brief description that appears in search results and navigation.
---

# Page Title

Brief introductory paragraph explaining what this page covers.

{/* Content */}

---

## Prerequisites

List what users need before starting:

1. Requirement one
2. Requirement two

---

## Section One

Detailed content for section one.

### Subsection

More detailed content.

```mdx
// Code example
const example = "hello";
```

:::tip
Include helpful tips when relevant.
:::

---

## Section Two

More content...

### Another Subsection

{/* Additional subsections */}

---

## Next Steps

- [Link to related page](/docs/related/)
- [Another link](/docs/another/)
```

## Installation Page Template

```mdx
---
title: Install
description: How to install and set up the project.
---

# Install

Get started with {project-name} in your environment.

---

## Prerequisites

- Node.js 18+
- npm, yarn, or pnpm
- Optional: Docker

---

## Install

### Using npm

Terminal window

```
npm install package-name
```

### Using yarn

Terminal window

```
yarn add package-name
```

### Using pnpm

Terminal window

```
pnpm add package-name
```

---

## Verify Installation

Run the following command to verify:

```bash
command --version
```

:::note
Add note about expected output.
:::

---

## Next Steps

- [Configuration](/docs/config/)
- [Quick Start](/docs/quickstart/)
```

## API Reference Template

```mdx
---
title: API Reference
description: Complete API reference for {project-name}.
---

# API Reference

Comprehensive API documentation.

---

## Functions

### functionName

```typescript
functionName(param1: string, param2?: number): Promise<void>
```

**Parameters:**

- `param1` (string): Description of param1
- `param2` (number, optional): Description of param2

**Returns:** Promise that resolves when complete.

**Example:**

```typescript
await functionName('value');
```

---

## Classes

### ClassName

#### constructor

```typescript
new ClassName(options: ClassOptions)
```

**Options:**

- `option1` (string): Required option
- `option2` (boolean): Optional, defaults to false

#### method

```typescript
async method(): Promise<ReturnType>
```

Description of what this method does.

:::caution
Warning about edge cases.
:::
```

## Configuration Guide Template

```mdx
---
title: Configuration
description: Configure {project-name} for your needs.
---

# Configuration

Customize {project-name} behavior.

---

## Basic Configuration

Create a config file:

```json
{
  "option": "value",
  "anotherOption": true
}
```

---

## Options

### option

Type: `string`  
Default: `"default"`

Description of what this option does.

```js
const config = {
  option: "custom-value"
};
```

### anotherOption

Type: `boolean`  
Default: `false`

When enabled, this does something specific.

---

## Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `VAR_NAME` | string | Description |

:::tip
Use environment variables for sensitive data.
:::
```

## Troubleshooting Template

```mdx
---
title: Troubleshooting
description: Solutions to common problems.
---

# Troubleshooting

Solutions to common issues.

---

## Common Issues

### Issue: Error message

**Problem:** Users see this error.

**Solution:**

1. Step one to fix
2. Step two to fix

```bash
# Command to help diagnose
command --help
```

---

### Issue: Another problem

**Problem:** Description of problem.

**Solution:**

- Solution step
- Another step

:::note
If the issue persists, open an issue on GitHub.
:::
```
