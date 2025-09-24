## Branch guide

### Branch Naming Convention

Use the format:
```
<purpose>/<topic>
```

---

### Branch Types and Purposes

| Branch Type     | Purpose                                                                 |
|-----------------|-------------------------------------------------------------------------|
| `feature/`      | For developing new features                                             |
| `test/`         | For testing features, experiments, or QA tasks                         |
| `production/`   | For hotfixes or changes directly affecting the production environment  |
| `release/`      | For preparing and managing software releases                           |

---

### Examples

```
feature/dni-censorship
feature/dni-extraction
release/v1.2.0
production/security-patch
```

---

### Tips
- Use hyphens to separate words in branch names
- Keep branch names concise and descriptive
- Avoid using spaces or special characters


---

---

## Commits guide

### Format

```
<branch-name>: short description of the change
```

- **branch-name**: the full name of the branch you're working on, enclosed in `< >`
- **description**: a brief summary of what the commit does

---

### Examples

```
<feature/dni-censorship>: implement DNI censorship algorithm
<test/dni-censorship>: add unit tests for DNI censorship
<production/censorship>: apply homography fix
<release/v1.2.0>: prepare release notes and version bump
```

---

### Tips
- Keep descriptions short and meaningful
- Use imperative mood (e.g., "add", "fix", "update")
- Group related changes under the same branch
