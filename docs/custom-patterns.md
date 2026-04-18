# Custom Patterns

By default pinact targets GitHub Actions workflow files and parses
`uses: owner/repo@ref` lines. Starting with v3, you can teach pinact how to
parse additional YAML formats by declaring one or more **custom patterns** in
`.pinact.yaml`. Each pattern is a Go regular expression with named capture
groups that pinact uses to reconstruct and update the matched line.

## When to use custom patterns

- You have a YAML or configuration file that lists dependencies in a
  GitHub-like `owner/repo#ref` syntax but does not use the `uses:` keyword
  (for example [APM](https://github.com/microsoft/apm)'s `apm.yml`).
- You want pinact's SHA-pinning / tag-comment workflow applied to that file
  without forking the tool or writing a custom script.

Only files that resolve to `owner/repo` on github.com (or your configured
GHES instance) can be pinned.

## Configuration

```yaml
version: 3
files:
  - pattern: apm.yml

custom_patterns:
  - name: apm
    separator: "#"
    regex: >-
      ^(?P<prefix> *- +)(?P<quote>['"]?)(?P<name>[^@\s#'"]+)#(?P<version>[^ '"]+)['"]?
      (?:(?P<comment_sep> +# +)(?P<comment>v?\d+[^ ]*)(?P<suffix>.*))?
```

- `name` is shown in logs and is the key used by `ignore_actions[].name`
  entries when you want to skip a dependency.
- `separator` is the character between the dependency name and version on the
  matched line (`#` for the example above, `@` for GitHub Actions, which is
  the default).
- `regex` must contain the following named groups:
  - `prefix`  — leading characters up to the dependency name (for example
    `"    - "`).
  - `name`    — the dependency name; typically `owner/repo` or
    `owner/repo/path`.
  - `version` — the ref to pin (commit SHA, tag, or branch).
- Optional named groups:
  - `quote`       — surrounding quote character, when the line uses one.
  - `comment_sep` — separator before the trailing tag comment (`" # "`).
  - `comment`     — the trailing tag comment (for example `v1.0.0`).
  - `suffix`      — any text after the comment.

The default GitHub Actions pattern is always tried first. Custom patterns are
tried in the order they appear and the first match wins.

## Example: pinning apm.yml

With the configuration above, given an `apm.yml` that contains:

```yaml
dependencies:
  apm:
    - example-owner/example-repo/plugin#0123456789abcdef0123456789abcdef01234567 # v1.0.0
```

`pinact run --update` will resolve the latest tag and rewrite the line to the
corresponding full commit SHA while keeping the human-readable tag comment in
sync.
