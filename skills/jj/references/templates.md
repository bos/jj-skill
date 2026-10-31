# jj templating language

`jj` supports a typed functional templating language via `-T/--template`.

If you can't find what you need below, run `jj help -k templates` for the authoritative list of
keywords, methods, and helper functions.

## Concepts to remember

- Zero-argument methods on the command's context become keywords. In `jj log` / `jj show`,
  `commit_id` is shorthand for `self.commit_id()`. Other commands use different context types;
  check `jj help COMMAND` before reusing a template.
- Collections expose iterator helpers such as `.map(|item| ...)` and `.join(" ")`—handy for
  bookmarks, parents, and files.
- High-leverage helpers include `separate(" ", ...)` for optional components and
  `label("role", ...)` for color control.

## Quick patterns

- One line with ids and summary:
  `jj log -T 'commit_id.short() ++ " " ++ change_id.short() ++ " " ++ description.first_line()'`
- Include bookmarks:
  `jj log -T 'commit_id.short() ++ " " ++ self.bookmarks().map(|b| b.name()).join(" ") ++`
  `" " ++ description.first_line()'`
- Use helper methods via method syntax and parentheses. `jj status` does not accept `-T`;
  use `jj log -r @` to format working-copy metadata.

## Revset queries

Use `revset()` to obtain a list of commits inside a template, or `self.contained_in()` to test
whether the current commit belongs to a revset:

```bash
jj log -r @ --no-graph -T 'revset("trunk()..@").len() ++ "\n"'
jj log -T 'change_id.short() ++ if(self.contained_in("trunk()..@"), " (on stack)")'
```

Both accept strings built from template values, such as
`revset("children(" ++ self.commit_id() ++ ")")`. Use full commit IDs when constructing these
queries. Dynamic queries run per call; constant queries are evaluated during template parsing.

## Command-specific contexts

`jj evolog` uses an evolution entry, and `jj file annotate` uses an annotation line. Both expose
the associated commit through `commit`; bare log keywords such as `commit_id` are unavailable.

```bash
jj evolog -r @- --no-graph \
  -T 'commit.commit_id().short() ++ " " ++ commit.description().first_line() ++ "\n"'
jj file annotate -T 'commit.change_id().short() ++ " " ++ content' path/to/file
```

`jj op log` uses an operation directly: use `id` and `description`, not an invented `op` receiver.
`jj workspace list` uses a workspace reference: `name`, `target`, and optional `root`, not `path`.
Identify the current workspace with `current_workspace`; checking
`target.current_working_copy()` can match multiple workspaces pointing to the same commit.

```bash
jj op log --no-graph -T 'id.short() ++ " " ++ description ++ "\n"'
jj workspace list -T 'name ++ if(current_workspace, " (current)") ++ "\n"'
```

## Tips

- Parenthesize helper calls inside string concatenations:
  `self.bookmarks().map(|b| b.name()).join(" ")`.
- Explore built-in template aliases via `jj config list --include-defaults template-aliases`
  if you need inspiration, but avoid editing configs during a session.

## Common idioms

- Use `++` to concatenate values directly; the template language does not
  understand `{...}` or `{{...}}`. Example:
  `jj log --no-graph -n 5 -T 'change_id.short() ++ " " ++ commit_id.short() ++ " " ++`
  `description.first_line()'`.
- Zero-argument methods become keywords, so you can drop the parentheses:
  `commit_id.short()` / `change_id.short()` instead of `commit_id().short()`.
- Methods that live on the commit need an explicit receiver. To show bookmarks:
  `self.bookmarks().map(|b| b.name()).join(" ")`. To flag conflicts inline:
  `if(self.conflict(), " (conflict)", "")`.

## Examples

- Compact graph with first line:
  `jj log -T 'format_short_commit_header(self)'`
