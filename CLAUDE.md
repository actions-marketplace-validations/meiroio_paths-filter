# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a fork of [dorny/paths-filter](https://github.com/dorny/paths-filter) - a GitHub Action that filters changed files based on glob patterns. The key enhancement in this fork is support for **ignore patterns** using picomatch's ignore option.

## Common Commands

```bash
# Install dependencies (requires Node.js >= 20)
npm install

# Build TypeScript to lib/
npm run build

# Run tests
npm test

# Run a single test file
npx jest __tests__/filter.test.ts

# Run a specific test by name
npx jest -t "matches single inline rule"

# Format code
npm run format

# Lint code
npm run lint

# Full build pipeline (build, format, lint, pack, test)
npm run all

# Pack for distribution (creates dist/index.js using ncc)
npm run pack
```

## Architecture

### Core Files

- **src/main.ts** - Entry point. Handles GitHub Action inputs, detects changed files (via git or GitHub API), runs filter matching, and exports outputs
- **src/filter.ts** - Core `Filter` class that parses YAML filter configurations and matches files against patterns using picomatch
- **src/git.ts** - Git operations for detecting changed files (diff, merge-base, fetch handling)
- **src/file.ts** - File type definitions with `ChangeStatus` enum (added, modified, deleted, etc.)

### Filter Configuration Format

The YAML filter supports three formats:
1. Simple string patterns: `src: "src/**/*.js"`
2. Array of patterns: `src: ["src/**", "lib/**"]`
3. Object with `pattern` and `ignore` keys (this fork's enhancement):
   ```yaml
   src:
     pattern: "src/**"
     ignore: "src/**/*.test.ts"
   ```

### Change Status Filtering

Filters can match by change status using pipe-separated status names:
```yaml
add:
  - added: "**/*"
addOrModify:
  - added|modified: "**/*"
```

### Output

The action produces outputs per filter: `<filter_name>` (boolean), `<filter_name>_count`, and optionally `<filter_name>_files` (in csv, json, shell, or escape format).
