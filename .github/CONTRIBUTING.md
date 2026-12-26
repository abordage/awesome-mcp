# Contributing Guidelines

Thank you for your interest in contributing to this awesome list.

## How to Contribute

**Important:** This README is automatically generated from `repositories.yaml`. Please **DO NOT** edit the README.md directly. Instead, make your changes to the `repositories.yaml` file.

### Adding Repositories

1. **Fork** this repository
2. **Edit** the `repositories.yaml` file
3. **Add** your repository to the appropriate category
4. **Submit** a pull request

## File Structure

All contributions should be made to the `repositories.yaml` file using the following structure:

### Basic Repository Entry

```yaml
categories:
  - name: Category Name
    repos:
      - url: https://github.com/owner/repository-name
```

### Repository with Description (Optional)

```yaml
categories:
  - name: Category Name
    repos:
      - url: https://github.com/owner/repository-name
        description: "Queries BigQuery and exposes tables to the model"
```

### Subcategories

```yaml
categories:
  - name: Main Category
    subcategories:
      - name: Subcategory Name
        repos:
          - url: https://github.com/owner/first-repository
          - url: https://github.com/owner/second-repository
          - url: https://github.com/owner/third-repository
```

## Complete Example

Here is a complete example showing different structures:

```yaml
categories:
  - name: MCP Servers
    subcategories:
      - name: Databases
        repos:
          - url: https://github.com/owner/database-server
            description: "Queries BigQuery and exposes tables to the model"
          - url: https://github.com/owner/sql-server
          - url: https://github.com/owner/cache-server
      - name: File Systems
        repos:
          - url: https://github.com/owner/filesystem-server
          - url: https://github.com/owner/s3-server
          - url: https://github.com/owner/ftp-server

  - name: MCP Clients
    repos:
      - url: https://github.com/owner/coding-client
        description: "Runs a coding agent in the terminal"
      - url: https://github.com/owner/desktop-client

  - name: Frameworks
    repos:
      - url: https://github.com/owner/python-sdk
      - url: https://github.com/owner/typescript-sdk
```

## Guidelines

### Repository Requirements

- **GitHub only**: Only GitHub repositories are accepted
- **Active projects**: The project should still be maintained
- **Quality**: High-quality, useful projects
- **Relevant**: Must fit the theme of the awesome list
- **Official home**: The GitHub repository is the project's official home
- **Connect**: The README shows how to connect the server, including a hosted or remote endpoint when that is how the project runs

### Quality Standards

- Repository should have a clear README
- Must have meaningful commit history
- Should provide value to the community

### Categories

- Use existing categories when possible
- Create new categories only when necessary
- Keep category names clear and descriptive
- Use subcategories for better organization when needed
- A category with subcategories does not also list repositories at its root
- Do not add a subcategory for fewer than three repositories

### Descriptions (Optional)

The README line is a short phrase, then the repository link and stars. Write the phrase so a reader knows what to open the project for.

**Do**

- One English phrase about what the project does
- Start with an action or the thing it acts on: `Queries BigQuery and exposes tables to the model`
- Sentence case; no period at the end
- Prefer the concrete object over a vague noun (`calendar events`, not `data`)

**Do not**

- Marketing or filler: `awesome`, `best`, `powerful`, `simple`, `easy`, `modern`, `the official`, `open-source`, `free`
- Wrappers: `A tool that…`, `This is…`, `Library for…`
- Repeat the repository name (`owner/repo` is already the link)
- URLs or Markdown links
- Trail the list topic when every neighbor shares it (in this list, skip a trailing `for MCP` unless that is what sets the project apart)

**Length**

Visible README line max is 95 characters. Phrase limit:

`90 − length(link text) − length(star count)`

Link text is `owner/repo`, or `name` when set. Star count uses a thousands separator (`1,000`). CI prints the limit for every changed description and comments on the PR when a changed phrase is too long.

**Examples**

```yaml
# Good
description: "Queries BigQuery and exposes tables to the model"
description: "Serves local files as tools the model can call"

# Weak — rewrite before opening a PR
description: "A powerful open-source tool for BigQuery over MCP."
description: "Official BigQuery MCP server"
description: "owner/database-server integration"
```

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

```
type: summary
```

The summary is an imperative phrase in lowercase, without a final period. One change per commit. Name a repository as `owner/repo`. If the summary does not say why, add a blank line and one sentence.

| Type | Use for |
| --- | --- |
| `feat` | Add a repository or a category |
| `fix` | Correct a description or YAML, or remove a dead or duplicate entry |
| `refactor` | Move or rename, without adding a project |
| `ci` | Change checks or workflows |

```
feat: add owner/repo to Category
fix: shorten owner/repo description to the line limit
refactor: move owner/repo to Category
```

When several repositories move, keep the summary short and list them in the body.

The daily README regeneration is committed as `chore: update README`.

## Publication

A merged entry stays in `repositories.yaml`. The daily README shows it on its category shelf when the repository meets the star threshold and the daily ranking still lists it.

A repository under the star threshold can appear in Rising when it was updated in the last two months.

A hidden entry stays in the catalog and returns to the README when the ranking lists it again.

## What Happens Next?

1. Your pull request will be reviewed
2. If approved, the changes will be merged
3. The README.md will be automatically regenerated
4. The entry is added to the catalog. The next daily README run shows it on the category shelf or in Rising when the publication rules are met.

---

**Note**: The README.md file is automatically generated. Any manual edits to README.md will be overwritten during the next update.

