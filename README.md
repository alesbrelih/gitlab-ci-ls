# GitLab CI Language Server (gitlab-ci-ls)

<p align="center" width="100%">
    <img src="./docs/images/gitlab-ci-ls.png">
</p>

## Disclaimer

This is an independent project and not an official GitLab product.
It is intended to be used alongside `yaml-language-server` (yamlls), providing specialized support for GitLab CI files without replacing yamlls.

## Features

- **Go To Definition**: Navigate to definitions of `jobs`, `includes`, `variables`,
  `needs`, `extends`, `components`, `stages` and `variables`.
- **Find References**: Find all usages of `jobs`, `extends` and `stages`.
- **Autocompletion**: Suggestions for `extends`, `stages`, `needs`, `variables`, `included projects files` and `components`.
- **Hover Information**: View documentation for job with merged definitions.
- **Diagnostics**: Identifies issues with `extends` references, `stage` definitions, `job needs` usage and `components`.
- **ShellCheck**: Lints `script`, `before_script` and `after_script` with [ShellCheck](https://www.shellcheck.net) when it is installed.
- **Rename**: Supports job renaming.

It also supports jump to included files. In case it is a remote file it tries to downloading using
current workspace git setup and caches it locally.

### CI/CD components

[CI/CD components](https://docs.gitlab.com/ee/ci/components/) are supported from both sides.

When **including** a component (`include: - component: ...`):

- Autocompletion of `inputs` keys, `options` values and `true`/`false` for `boolean` inputs.
- Hover over the component shows an overview of all inputs (type, default, description). Hovering
  an input shows its details.
- Go to definition jumps to the component template, or to the input definition when an input is
  hovered.
- Diagnostics for unknown inputs, missing required inputs, values not matching `type`, `options`
  or `regex`, and components that couldn't be resolved.

When **writing** a component (or any file with a `spec:inputs` header):

- Autocompletion inside `$[[ ... ]]` for `inputs.*`, `component.*` and functions such as
  `expand_vars`, `truncate` and `posix_escape`.
- Hover and go to definition for `$[[ inputs.x ]]`.
- Diagnostics for inputs not declared in `spec:inputs`, `component.*` values not declared in
  `spec:component`, and unknown interpolation functions.

Components are resolved like this:

- `$CI_SERVER_FQDN` resolves from the environment, the `variables` option or the workspace git
  remote. Other variables in the component reference are expanded using the `variables` option.
- Components referenced through `$CI_PROJECT_PATH` (e.g.
  `$CI_SERVER_FQDN/$CI_PROJECT_PATH/my-component@$CI_COMMIT_SHA`) are read from the `templates/`
  directory of the current workspace.
- Other components are cloned into the cache. Versions can be a tag or branch, a commit SHA, or a
  partial version (`1`, `1.2`, `~latest`) resolved to the highest matching semantic version tag.
  A resolved version is cached under the requested name, so delete
  `<cache>/components/<project>/<version>` to pick up newer releases.

See [`examples/components`](examples/components) for a component project to try this out.

## Showcase

Note that this video doesn't include all functionalities.

[Watch the video](https://vimeo.com/966578794)

## Configuration

Initialization options:

- **cache**: location for cached remote files
- **log_path**: location for LS log
- **variables**: map of CI variable names to values, used to expand `$VAR`/`${VAR}` occurrences in `include:` `project:`, `ref:` and `component:` values. Variables not present in the map fall back to the process environment; unknown variables are left untouched. This is needed when includes are parameterized through instance- or group-level CI variables that only exist on the GitLab server. For example, every project on drupal.org's GitLab uses:

  ```yaml
  include:
    - project: $_GITLAB_TEMPLATES_REPO
      ref: $_GITLAB_TEMPLATES_REF
      file: "/includes/include.drupalci.main.yml"
  ```

  which resolves with:

  ```json
  {
    "variables": {
      "_GITLAB_TEMPLATES_REPO": "project/gitlab_templates",
      "_GITLAB_TEMPLATES_REF": "default-ref"
    }
  }
  ```

- **options**:
  - **dependencies_autocomplete_stage_filtering**: Items in dependencies options has to be from previous or current stage. This opption enables dependencies autocomplete result filtering by job stages. It is currently set as opt-in because it takes a longer time (cca 800ms on test repo - medium size) when stages aren't defined in root job because language server needs to first build whole job definition (merging extends) before it can check if job is a valid one. Defaults to `false`
  - **shellcheck**: Runs [ShellCheck](https://www.shellcheck.net) on `script`, `before_script` and `after_script` and reports its findings as diagnostics. `before_script` and `script` of a job are checked as one script, `after_script` on its own. `!reference` tags and aliases are skipped. If the binary can't be started the check is turned off.
    - **enabled**: Defaults to `true`
    - **path**: Path to the ShellCheck binary. Defaults to `shellcheck`
    - **shell**: Shell dialect passed as `--shell`. Defaults to `bash`
    - **severity**: Minimum severity passed as `--severity` (`error`, `warning`, `info`, `style`). Defaults to `style`
    - **exclude**: List of codes to ignore, for example `["SC2086"]`. Defaults to `[]`

    Only the opened file is checked, so variables set in an inherited (`extends`) or global `before_script` are unknown to ShellCheck. Add `SC2154` to `exclude` if that is noisy.

    ```json
    {
      "options": {
        "shellcheck": {
          "shell": "sh",
          "exclude": ["SC2086"]
        }
      }
    }
    ```

## Project-level Configuration (`.gitlab-ci-ls.yml`)

For projects that do not have a standard `.gitlab-ci.yml` file at their root (e.g., GitLab CI template projects that define reusable components without a pipeline of their own), you can specify the root CI files using a `.gitlab-ci-ls.yml` file in your project's root directory. This allows the language server to correctly identify and process your GitLab CI configurations.

The `.gitlab-ci-ls.yml` file should contain a `root_files` key, which is a list of paths to your main GitLab CI files. These paths can be:

- **Individual files**: Direct paths to `.gitlab-ci.yml` or `.gitlab-ci.yaml` files.
  Example: `["path/to/my-pipeline.gitlab-ci.yml"]`
- **Directories**: The language server will recursively search for `.gitlab-ci.yml` or `.gitlab-ci.yaml` files within the specified directories.
  Example: `["pipelines/"]`
- **Glob patterns**: Patterns that match multiple GitLab CI files.
  Example: `["templates/**/*.gitlab-ci.yml"]`

You can combine these types in a single list to cover all your root CI files.

**Example `.gitlab-ci-ls.yml`:**

```yaml
root_files:
  - pipeline1/.gitlab-ci.yml
  - pipeline2/.gitlab-ci.yml
  - shared-templates/**/*.gitlab-ci.yml
  - ci-configs/
```

## Installation

**Hint:** On Linux you have to install the package `libssl-dev` and `pkg-config` (On Debian based distributions)
respectively `openssl-devel` and `pkgconf` (On RedHat based distributions) when you use Cargo or Mason installation.

1. **GitHub Releases**: Download from the [GitHub releases page](https://github.com/alesbrelih/gitlab-ci-ls/releases).
2. **Homebrew (macOS/Linux)**: `brew install alesbrelih/gitlab-ci-ls/gitlab-ci-ls` **Hint:** Since Homebrew version 6 you have to trust 3rd party taps.
3. **Cargo (Rust Package Manager)**: `cargo install gitlab-ci-ls` **Hint:** You may have to add `$HOME/.cargo/bin` to your `$PATH` env var.
4. **Mason (neovim)**: [Github](https://github.com/williamboman/mason.nvim)
5. **Zed integration**: [Zed extension](https://zed.dev/extensions?query=gitlab-ci-ls) **Hint:** You still have to install a binary.

## Build from source

```sh
cargo build --release
```

Executable can then be found at _target/release/gitlab-ci-ls_

## Integration with Neovim

Easiest way to use this using neovim is to install it using [mason](https://github.com/williamboman/mason.nvim) with combination of [mason-lspconfig](https://github.com/williamboman/mason-lspconfig.nvim).

**Important**: To use it now you will have to set correct file type. Before it was attached on
`yaml` file types, but I have decided that it brings too much confusion.

Example how to add it:

```lua
vim.filetype.add({
  pattern = {
    ['%.gitlab%-ci%.ya?ml'] = 'yaml.gitlab',
  },
})
```

## Integration with VSCode

Extension can be found [here](https://marketplace.visualstudio.com/items?itemName=alesbrelih.gitlab-ci-ls).

This extension supports configuration which needs to be set up because _gitlab-ci-ls_
itself isn't installed along with the extension but it needs to be downloaded from
releases, brew or built from source.

![vscode settings](./docs/images/vscode-settings.jpg)

## Emacs lsp-mode configuration

To use `gitlab-ci-ls` with Emacs `lsp-mode`, reference the below sample
configuration.

```emacs-lisp
(add-to-list 'lsp-language-id-configuration '("\\.gitlab-ci\\.yml$" . "gitlabci"))
(add-to-list 'lsp-language-id-configuration '("/ci-templates/.*\\.yml$" . "gitlabci"))

(lsp-register-custom-settings
  '(("gitlabci.cache" "/path/where/remote/folders/will/be/cached")
    ("gitlabci.log_path" "/tmp/gitlab-ci-ls.log")))

(lsp-register-client
  (make-lsp-client :new-connection (lsp-stdio-connection '("gitlab-ci-ls"))
                  :activation-fn (lsp-activate-on "gitlabci")
                  :server-id 'gitlabci
                  :priority 10
                  :initialization-options (lambda () (gethash "gitlabci" (lsp-configuration-section "gitlabci")))))
```

## TODO

- [ ] Smarter way to initialize, it should support root_dir equal to nil and once file is opened it should receive/calculate new root.
- [x] Fix VSCode completion. It seems it also needs a range to correctly update text.
- [x] Rename to gitlab-ci-ls.
- [x] References for stages
- [ ] Variables can be set in matrixes as well, this is relevant for go to definition on variable.
- [x] Support !reference
- [x] Handle default keyword
- [x] Handle components
- [x] Push diagnostics, instead of pull based
