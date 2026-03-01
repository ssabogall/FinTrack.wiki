### 🐙 GitHub Workflow

To keep the repository clean, consistent, and collaborative, follow these rules for branches, commits, and pull requests.

---

#### Branch Naming Convention

Use the format:  
`feature/<description>`

- **Description:** Short, clear, and descriptive of the task.
- **Separators:** Use hyphens `-` between words.

**Examples:**

- `feature/show-transactions`
- `feature/login`

---

#### Branch Workflow

- **Main Branch (`main`):**

  - Production-ready code only.
  - Merges happen **after full testing and approval**.

- **Development Branch (`dev`):**

  - Integration branch.
  - Team members merge their personal feature branches here.
  - Used for testing and review before merging into `main`.

- **Feature Branches:**

  - Each developer works on a branch created from `dev`.
  - After completing a task, open a **Pull Request (PR)** into `dev`.
  - The team reviews, runs tests, and checks code quality.

- **Final Merge:**
  - Once all features are tested in `dev`, merge into `main`.

---

#### Commit Best Practices

- **Small, Atomic Commits:**

  - Each commit should address a single task or change.
  - Avoid unrelated changes in one commit.

- **Commit Message Structure:**  
  Use prefixes to indicate the type of change:

  **General Purpose Types:**

  - `feat:` new features or functionality additions
  - `fix:` bug fixes and error corrections
  - `update:` general updates, improvements, or modifications to existing code
  - `refactor:` code restructuring without adding features or fixing bugs
  - `docs:` documentation updates or additions
  - `style:` formatting, styling changes, or code cleanup (no logic changes)
  - `test:` adding, updating, or fixing tests
  - `chore:` maintenance tasks (dependencies, builds, configs, tooling)

**Message Format:**

```
<type> : <action>
```

**Examples:**

- `feat: add user authentication system`
- `fix: resolve cart total calculation issue`
- `update | improve validation rules across models`
- `refactor | simplify user service logic`

- **Use Imperative Mood:**
- Write commit messages as if giving a command.
- Example: `add user authentication` ✅, not `added user authentication` ❌.
