<!-- markdownlint-disable -->

# Hardening Report: remyxai--outrider/v1.9.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **remyxai--outrider/v1.9.3** was hardened automatically. 13 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps reference actions by mutable tag instead of a 40-char commit SHA: `uses: actions/setup-python@v7` (line 688) and `uses: actions/setup-node@v7` (line 724).

Locations:

- `action.yml:688`
- `action.yml:724`

### unsafe-shell (severity: high)

The 'Install the coding-agent CLI' step (backboard branch) pipes remote content straight into a shell: `curl -fsSL https://app.backboard.io/api/cli | sh`. Download the installer to a file first (and ideally check its hash), then run it as a separate command.

Locations:

- `action.yml:775`

### script-injection (severity: high)

Rule (a): 'Configure the model backend' step puts an expression directly in run: `run: python ${{ github.action_path }}/src/configure_backend.py` (it is also unquoted). Use "$GITHUB_ACTION_PATH" instead.

Locations:

- `action.yml:709`

### script-injection (severity: high)

Rule (a): 'Resolve the Node line from package.json' step puts an expression directly in run: `spec="$(python -c ... "${{ github.action_path }}/package.json")"`.

Locations:

- `action.yml:719`

### script-injection (severity: high)

Rule (a): 'Install the coding-agent CLI' step puts an expression directly in run: `PKG="${{ github.action_path }}/package.json"`.

Locations:

- `action.yml:739`

### script-injection (severity: high)

Rule (a): 'Install pytest + remyxai CLI + pyyaml' step puts an expression directly in run: `run: pip install -r "${{ github.action_path }}/requirements-action.txt"`.

Locations:

- `action.yml:804`

### script-injection (severity: high)

Rule (a): 'Install pypdf' step puts an expression directly in run: `run: pip install "$(grep -E '^pypdf' "${{ github.action_path }}/requirements-action-optional.txt")"`.

Locations:

- `action.yml:813`

### script-injection (severity: high)

Rule (a): 'Install gh-graph selection-pass tool on PATH' step puts an expression directly in run: `install -m 0755 "${{ github.action_path }}/src/gh_graph.py" /usr/local/bin/gh-graph`.

Locations:

- `action.yml:822`

### script-injection (severity: high)

Rule (a): 'Install cocoindex-code AST search' step puts expressions directly in run: `pipx install "$(grep -E '^cocoindex-code' "${{ github.action_path }}/requirements-action-optional.txt")"` and `SKILLS_HOME=$(python "${{ github.action_path }}/src/agent_tooling.py" --skills-home)`.

Locations:

- `action.yml:846`
- `action.yml:848`

### script-injection (severity: high)

Rule (a): 'Write ENVIRONMENTS.md' step puts an expression directly in run: `python "${{ github.action_path }}/src/agent_tooling.py" \`.

Locations:

- `action.yml:889`

### script-injection (severity: high)

Rule (a): 'Recommend + implement + open PR' step puts an expression directly in run: `python ${{ github.action_path }}/src/run.py` (also unquoted).

Locations:

- `action.yml:979`

### github-env-injection (severity: high)

'Resolve the Node line from package.json' step writes `spec` straight to $GITHUB_OUTPUT (`echo "spec=$spec" >> "$GITHUB_OUTPUT"`) with no `printf '%s' ... | tr -d '\n\r'` step first. `spec` is read from a file whose path comes from the `${{ github.action_path }}` expression, so a value containing a newline could add extra output entries.

Locations:

- `action.yml:720`

### github-env-injection (severity: high)

'Install the coding-agent CLI' step writes `dirname "$BB" >> "$GITHUB_PATH"` with no newline-stripping step first. `BB` comes from the inherited env var $RUNNER_TEMP (through BACKBOARD_INSTALL) or from `command -v backboard`, which depends on the inherited PATH. Neither is a literal set in this script. Run the value through `printf '%s' ... | tr -d '\n\r'` before writing it.

Locations:

- `action.yml:785`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, unsafe-shell, script-injection, github-env-injection

**Notes:**

I fixed all four findings in action.yml. I haven't run the action to test the changes.

- unpinned-uses: actions/setup-python and actions/setup-node now point at full commit SHAs (6d4fd22b… and 8fccf151…), found with lookup_action_sha. The # v7 tag is kept as a comment.
- unsafe-shell: the backboard installer is now saved to a mktemp file under $RUNNER_TEMP, run with `sh "$file"`, then deleted. There was no '--' or other argument to carry over. BACKBOARD_INSTALL is still exported before the installer runs. No hash check was added, because upstream publishes no checksum for it. I also reworded a comment that contained the text `| sh`.
- script-injection: every `${{ github.action_path }}` inside a run: block is now "$GITHUB_ACTION_PATH" in double quotes. That covers configure_backend.py, package.json in the node-line and CLI-install steps, both requirements installs, gh_graph, cocoindex/agent_tooling (twice), ENVIRONMENTS.md and run.py. The paths that were unquoted before are now quoted.
- github-env-injection: the node spec has its newlines stripped (`tr -d '\n\r'`) before it's written to GITHUB_OUTPUT. The backboard directory is stripped the same way before it's added to GITHUB_PATH.

