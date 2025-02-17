Commit messages should be short and descriptive.
Add any extra context in description if necessary.

`<type>(optional scope): description`

* Good: `"fix(scope): message string"`
* Good: `"refactor(frontend): changed javascript files to typescript"`
* Good: `"docs(core): updated documentation for all agents"`

---

* Bad: `"FIX(scope): MESSAGEstring"`
* Bad: `"Breaking change! Might fail..."`
* Bad: `"Quick fix"`
* Bad: `feat: changed a lot of things`

---

### Rules
- Message should always start in lowercase. Names can be uppercase.
- Scope is the part or module of the codebase the change affects. (scope) is optional and comes directly after <type>. 
- Use "!" right after <type> to specify if this commit contains a breaking change in the API.
  - Example: "feat!(TTS): changed API from REST to GraphQL"
  - The breaking changes should be added in the description.
  - Always include ! if there are breaking changes, even if you've fixed them on this commit, as other modules may have new features that haven't merged yet.
- All messages start with some type. A message can begin with one of these types:
  - build
  - chore
  - ci
  - docs
  - feat
  - fix
  - perf
  - refactor
  - revert
  - style
  - test

For further reading see [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)