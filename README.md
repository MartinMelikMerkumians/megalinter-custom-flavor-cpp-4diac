# MegaLinter Custom Flavor: 4diac-forte-flavor

This custom MegaLinter aims to have an optimized Docker image size.

It is built from official MegaLinter images, but is maintained on git@github.com:MartinMelikMerkumians/megalinter-custom-flavor-cpp-4diac by Martin Melik Merkumians

## Embedded linters

  - [ACTION_ACTIONLINT](https://megalinter.io/latest/descriptors/action_actionlint/)
  - [BASH_EXEC](https://megalinter.io/latest/descriptors/bash_exec/)
  - [BASH_SHELLCHECK](https://megalinter.io/latest/descriptors/bash_shellcheck/)
  - [BASH_SHFMT](https://megalinter.io/latest/descriptors/bash_shfmt/)
  - [COPYPASTE_JSCPD](https://megalinter.io/latest/descriptors/copypaste_jscpd/)
  - [CPP_CLANG_FORMAT](https://megalinter.io/latest/descriptors/cpp_clang_format/)
  - [CPP_CPPCHECK](https://megalinter.io/latest/descriptors/cpp_cppcheck/)
  - [CPP_CPPLINT](https://megalinter.io/latest/descriptors/cpp_cpplint/)
  - [C_CLANG_FORMAT](https://megalinter.io/latest/descriptors/c_clang_format/)
  - [C_CPPCHECK](https://megalinter.io/latest/descriptors/c_cppcheck/)
  - [C_CPPLINT](https://megalinter.io/latest/descriptors/c_cpplint/)
  - [DOCKERFILE_DOCKERFILELINT](https://megalinter.io/latest/descriptors/dockerfile_dockerfilelint/)
  - [DOCKERFILE_HADOLINT](https://megalinter.io/latest/descriptors/dockerfile_hadolint/)
  - [ENV_DOTENV_LINTER](https://megalinter.io/latest/descriptors/env_dotenv_linter/)
  - [GIT_GIT_DIFF](https://megalinter.io/latest/descriptors/git_git_diff/)
  - [JSON_JSONLINT](https://megalinter.io/latest/descriptors/json_jsonlint/)
  - [JSON_PRETTIER](https://megalinter.io/latest/descriptors/json_prettier/)
  - [JSON_V8R](https://megalinter.io/latest/descriptors/json_v8r/)
  - [MARKDOWN_MARKDOWNLINT](https://megalinter.io/latest/descriptors/markdown_markdownlint/)
  - [MARKDOWN_MARKDOWN_LINK_CHECK](https://megalinter.io/latest/descriptors/markdown_markdown_link_check/)
  - [MARKDOWN_MARKDOWN_TABLE_FORMATTER](https://megalinter.io/latest/descriptors/markdown_markdown_table_formatter/)
  - [REPOSITORY_CHECKOV](https://megalinter.io/latest/descriptors/repository_checkov/)
  - [REPOSITORY_DEVSKIM](https://megalinter.io/latest/descriptors/repository_devskim/)
  - [REPOSITORY_GITLEAKS](https://megalinter.io/latest/descriptors/repository_gitleaks/)
  - [REPOSITORY_GIT_DIFF](https://megalinter.io/latest/descriptors/repository_git_diff/)
  - [REPOSITORY_GRYPE](https://megalinter.io/latest/descriptors/repository_grype/)
  - [REPOSITORY_LS_LINT](https://megalinter.io/latest/descriptors/repository_ls_lint/)
  - [REPOSITORY_SECRETLINT](https://megalinter.io/latest/descriptors/repository_secretlint/)
  - [REPOSITORY_SYFT](https://megalinter.io/latest/descriptors/repository_syft/)
  - [REPOSITORY_TRIVY](https://megalinter.io/latest/descriptors/repository_trivy/)
  - [REPOSITORY_TRIVY_SBOM](https://megalinter.io/latest/descriptors/repository_trivy_sbom/)
  - [REPOSITORY_TRUFFLEHOG](https://megalinter.io/latest/descriptors/repository_trufflehog/)
  - [SPELL_CSPELL](https://megalinter.io/latest/descriptors/spell_cspell/)
  - [SPELL_LYCHEE](https://megalinter.io/latest/descriptors/spell_lychee/)
  - [SPELL_PROSELINT](https://megalinter.io/latest/descriptors/spell_proselint/)
  - [SPELL_VALE](https://megalinter.io/latest/descriptors/spell_vale/)
  - [YAML_PRETTIER](https://megalinter.io/latest/descriptors/yaml_prettier/)
  - [YAML_V8R](https://megalinter.io/latest/descriptors/yaml_v8r/)
  - [YAML_YAMLLINT](https://megalinter.io/latest/descriptors/yaml_yamllint/)

## How to use the custom flavor

Follow [MegaLinter installation guide](https://megalinter.io/latest/install-assisted/), and replace related elements in the workflow.

- GitHub Action: On MegaLinter step in .github/workflows/mega-linter.yml, define `uses: git@github.com:MartinMelikMerkumians/megalinter-custom-flavor-cpp-4diac@main`
- Docker image: Replace official MegaLinter image with `ghcr.io/git@github.com:MartinMelikMerkumians/megalinter-custom-flavor-cpp-4diac/megalinter-custom-flavor:latest`

## How the flavor is generated and updated

This custom flavor is automatically kept up to date with MegaLinter releases:

1. **Automatic version sync**: The `check-new-megalinter-version` workflow runs daily, checks for new MegaLinter releases, and automatically creates matching releases in this repository.

2. **Automated builds**: The version checker explicitly dispatches the `megalinter-custom-flavor-builder` workflow after creating a release, which:
   - Builds a Docker image with only the selected linters
   - Publishes to GitHub Container Registry (ghcr.io)
   - Optionally publishes to Docker Hub (if credentials are configured)

3. **Available image tags**:
   - Release tags (e.g., `v9.0.0`): Built from MegaLinter releases
   - `beta` tag: Built from non-main branch pushes for testing
   - `latest` tag: Points to the most recent release

## Configuration requirements

### Automatic version checking

The version checker uses the built-in repository `GITHUB_TOKEN` to create releases
and explicitly dispatch the builder workflow. Its workflow permissions are
`contents: write` and `actions: write`. No personal access token is required.
The builder has its own `packages: write` permission for GHCR publishing.

See the [Custom Flavors documentation](https://megalinter.io/beta/custom-flavors/) for detailed setup instructions.

### Optional: Docker Hub publishing

To publish to Docker Hub in addition to ghcr.io, configure:
- `DOCKERHUB_REPO` variable (e.g., your Docker Hub username)
- `DOCKERHUB_USERNAME` secret
- `DOCKERHUB_PASSWORD` secret

## How to generate the flavor manually

If you need to manually trigger a build:

1. **Create a GitHub release**: Creates a versioned build matching the tag name (e.g., `v9.0.0`)
2. **Push to any branch** (except main): Builds a `beta` tagged image for testing
3. **Manually run the workflow**: Go to Actions > Build & Push MegaLinter Custom Flavor > Run workflow

See [full Custom Flavors documentation](https://megalinter.io/beta/custom-flavors/).

## How to use the custom flavor

Follow [MegaLinter installation guide](https://megalinter.io/latest/install-assisted/), and replace related elements in the workflow.

- **GitHub Action**: On MegaLinter step in `.github/workflows/mega-linter.yml`, define `uses: git@github.com:MartinMelikMerkumians/megalinter-custom-flavor-cpp-4diac@main`
- **Docker image**: Replace official MegaLinter image with `ghcr.io/git@github.com:MartinMelikMerkumians/megalinter-custom-flavor-cpp-4diac/megalinter-custom-flavor:latest`

[![MegaLinter is graciously provided by OX Security](https://raw.githubusercontent.com/oxsecurity/megalinter/main/docs/assets/images/ox-banner.png)](https://www.ox.security/?ref=megalinter)
