# Changelog

Each version is the release of the same number on GitHub. Versions before
0.5.1 were published as commits on `main` only, with no tag or release.

## 0.5.4

- Windows: the exe the plugin builds on first use is named by the plugin
  version (`skinflint-0.5.4.exe`) instead of 12 hex digits of its source's
  hash, which the Claude plugin directory may read as a credential. An updated
  plugin still never runs an older exe. Behavior is unchanged.

## 0.5.3

- Windows: every environment variable is read by its literal name. One
  setting was read through a name built at run time, which the Claude plugin
  directory reports as reading a credential. Behavior is unchanged.

## 0.5.2

- SPEC.md: `SKINFLINT_TOOLS` now points to section 4.1 for the default tool
  list, not 5.1 (issue #1).
- A new test holds that an MCP tool result made of one long line, such as a
  page fetched as JSON, gets a spill file when it is cut (issue #1, fixed by
  0.5.1).

## 0.5.1

- A line over 4096 bytes that is cut now keeps the full text: the first cut
  saves the original output to a spill file and its marker says where.
  Before, a cut long line lost its middle with no copy, whenever nothing else
  in the same output was cut. Output that looks like it holds a credential is
  still never saved, and `SKINFLINT_SPILL=0` still saves nothing.
- One output is saved at most once, so output that is also cut by lines keeps
  one spill file and one note.
- README: the diagram drops two settings GitHub ignores; American spelling in
  the README, the spec and the audit skill.

## 0.5.0

- The rules go in once per session, reworded, and the stats give dollars.

## 0.4.4

- README diagram sets the edge curve on the edges themselves.

## 0.4.3

- README diagram names its center node again and asks for curved edges.

## 0.4.2

- Hook timing tables re-measured on 2026-10-05.

## 0.4.1

- README and the stats estimate rebuilt on the 2026-10-05 benchmark of 0.4.0.

## 0.4.0

- Session start adds one line instead of the full ruleset; the per-prompt
  reminder carries the rules.

## 0.2.0

- First public version: shorter answers, leaner code and trimmed tool output
  for Claude Code.
