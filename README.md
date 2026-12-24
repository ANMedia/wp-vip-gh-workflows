# WordPress VIP Github Action Workflows

Repository to store [reusable Github Action Workflow](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) configuration files for DMG WordPress VIP applications.

## Example Project File

Each WordPress VIP application should contain a workflow file within `/.github/workflows` that calls the necessary reusable workflows. Some projects may not call all workflows (e.g. PHPUnit)

If you are using the mirroring workflows you will need to replace DMG_REPO and VIP_REPO with the actual repo names.

```yaml
name: Build and Deploy

on:
    push:
        branches-ignore:
            - "**-built"
            - "**-built-**"
    workflow_dispatch:

permissions: write-all

jobs:

    mirror-source:
        name: Mirror source branch to wpcomvip
        if: github.repository == 'dmg-wp-sites/DMG_REPO'
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/mirror-source.yml@main
        with:
            mirror_repository: wpcomvip/VIP_REPO
        secrets:
            WPCOMVIP_MIRROR_TOKEN: ${{ secrets.WPCOMVIP_MIRROR_TOKEN }}

    do-lint:
        name: Lint PHP & JS
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/lint.yml@main
        secrets:
            COMPOSER_AUTH: ${{ secrets.COMPOSER_AUTH }}

    do-phpunit:
        name: Run PHPUnit
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/phpunit.yml@main
        secrets:
            COMPOSER_AUTH: ${{ secrets.COMPOSER_AUTH }}

    do-jest:
        name: Run Jest
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/jest.yml@main
        with:
            coverage: false

    do-built-deploy:
        name: Deploy to -built
        #needs: [do-lint]
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/deploy-built.yml@main
        secrets:
            COMPOSER_AUTH: ${{ secrets.COMPOSER_AUTH }}

    mirror-built:
        name: Mirror -built branch to wpcomvip
        if: >-
            needs.do-built-deploy.result == 'success' &&
            github.repository == 'dmg-wp-sites/DMG_REPO' &&
            (
                startsWith(github.ref_name, 'test') ||
                github.ref_name == 'develop' ||
                github.ref_name == 'preprod' ||
                github.ref_name == 'production'
            )
        needs: [ do-built-deploy ]
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/mirror-built.yml@main
        with:
            source_branch: ${{ github.ref_name }}
            mirror_repository: wpcomvip/VIP_REPO
        secrets:
            WPCOMVIP_MIRROR_TOKEN: ${{ secrets.WPCOMVIP_MIRROR_TOKEN }}

    do-release:
        name: Trigger Release Workflow
        needs: [ do-built-deploy ]
        if: ${{ github.ref_name == 'production' }}
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/release.yml@main
        with:
            commit_changelog: false

    do-new-relic:
        name: Run New Relic Workflow
        needs: [ do-built-deploy ]
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/new-relic.yml@main
        secrets:
            NEW_RELIC_API_KEY: ${{ secrets.NEW_RELIC_API_KEY }}
            NEW_RELIC_DEPLOYMENT_ENTITY_GUID: ${{ secrets.NEW_RELIC_DEPLOYMENT_ENTITY_GUID }}
            NEW_RELIC_TEST1_ENTITY_GUID: ${{ secrets.NEW_RELIC_TEST1_ENTITY_GUID }}
            NEW_RELIC_TEST2_ENTITY_GUID: ${{ secrets.NEW_RELIC_TEST2_ENTITY_GUID }}
            NEW_RELIC_TEST3_ENTITY_GUID: ${{ secrets.NEW_RELIC_TEST3_ENTITY_GUID }}
            NEW_RELIC_TEST4_ENTITY_GUID: ${{ secrets.NEW_RELIC_TEST4_ENTITY_GUID }}
            NEW_RELIC_TEST5_ENTITY_GUID: ${{ secrets.NEW_RELIC_TEST5_ENTITY_GUID }}
            NEW_RELIC_DEVELOP_ENTITY_GUID: ${{ secrets.NEW_RELIC_DEVELOP_ENTITY_GUID }}
            NEW_RELIC_PREPROD_ENTITY_GUID: ${{ secrets.NEW_RELIC_PREPROD_ENTITY_GUID }}

    do-reset:
        name: Trigger Reset Workflow
        needs: [ do-built-deploy ]
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/reset.yml@main

    mirror-reset:
        name: Mirror reset branches to wpcomvip
        if: ${{ !cancelled() && needs.do-reset.result == 'success' }}
        needs: [ do-reset, mirror-source ]
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/mirror-reset.yml@main
        with:
            mirror_repository: wpcomvip/${{ github.event.repository.name }}
        secrets:
            WPCOMVIP_MIRROR_TOKEN: ${{ secrets.WPCOMVIP_MIRROR_TOKEN }}
```

## Workflows

Summary descriptions of the resuable workflows.

### Deploy to Built

Build the application with Composer and NPM.
Push to the WordPress VIP deployment branch `-built` using the WP VIP-hosted script.

Only branches listed in the optional `allowed_branches` input (a JSON array string) are built. The default is:

```json
["production","preprod","develop","test1","test2","test3","test4","test5"]
```

To build an extra branch temporarily (for example `redesign`), pass the full list including the defaults you still need:

```yaml
    do-built-deploy:
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/deploy-built.yml@<commit sha> # <release>
        with:
            allowed_branches: '["production","preprod","develop","test1","test2","test3","test4","test5","redesign"]'
        secrets:
            COMPOSER_AUTH: ${{ secrets.COMPOSER_AUTH }}
```

Do not add extra branches to the Reset workflow; it hard-resets the branches it knows about to `production`.

Composer dependencies are installed with `--no-dev`, so anything needed at runtime must be in `require`, not `require-dev`.

After the NPM build, we remove `node_modules` to save runner disk space, because the VIP deploy script copies the whole workspace. We only do this when `.deployignore` (or `.gitignore` if there is no `.deployignore`) excludes `node_modules`. To keep `node_modules` regardless, set `remove_node_modules: false`.

### Mirror Source

Push the current source branch to a WordPress VIP mirror repository.
Requires a `mirror_repository` input in `owner/repository` format and a `WPCOMVIP_MIRROR_TOKEN` secret with write access to the mirror.
Supports force-pushed source branches using `--force-with-lease`, except for `develop`, `preprod` and `production`.

### Mirror Built

Push an existing `<source_branch>-built` branch to a WordPress VIP mirror repository after deployment.
Requires `source_branch` and `mirror_repository` inputs and a `WPCOMVIP_MIRROR_TOKEN` secret with write access to the mirror.
Both mirror workflows only run for repositories owned by `ANMedia` or `dmg-wp-sites`.

### Workflow Security

Checks a repository's CI supply chain. It fails if any `uses:` is not pinned to a 40-character commit SHA (or an `@sha256` digest for `docker://`), if any container/service `image:` lacks an `@sha256` digest, or if `actionlint` reports findings. `zizmor` is report-only unless `zizmor-blocking: true` is set.

It scans the calling repository's `.github/` directory, so each repository calls it with its own triggers:

```yaml
name: Workflow security

on:
  pull_request:
    paths:
      - ".github/**"

permissions:
  contents: read

jobs:
  guard:
    uses: ANMedia/wp-vip-gh-workflows/.github/workflows/workflow-security.yml@<commit sha> # <release>
    # with:
    #   zizmor-blocking: true
```

### Lint

Run the PHP and JS linters. Requires commands like:

`composer run lint:php`
`composer run phpstan`
`npm run lint:js`

@TODO normalize on a runner or use language-specific runners?

### PHPUnit

Execute PHPUnit tests via `composer run phpunit`

The WordPress core and test library downloaded by `install-wp-tests.sh` (`/tmp/wordpress` and `/tmp/wordpress-tests-lib`) are cached. The cache key combines the latest WordPress release with a hash of `composer.json` and `tests/phpunit/install-wp-tests.sh`, so a new WordPress release, or a change to the pinned version, downloads a fresh copy.

Set the optional `upload_coverage_artifact` input to `true` to also write a Clover report to `tests/phpunit/clover.xml` and upload it, together with the HTML report in `tests/phpunit/coverage`, as an artifact. The artifact name is available as the `coverage_artifact_name` workflow output. This appends `-- --coverage-clover tests/phpunit/clover.xml` to `composer run phpunit`, so the `phpunit` Composer script must end with the PHPUnit command and write its HTML report to `tests/phpunit/coverage`.

```yaml
    do-phpunit:
        uses: ANMedia/wp-vip-gh-workflows/.github/workflows/phpunit.yml@<commit sha> # <release>
        with:
            upload_coverage_artifact: true
        secrets:
            COMPOSER_AUTH: ${{ secrets.COMPOSER_AUTH }}
```

### Jest

Execute JavaScript unit tests after installing npm dependencies.

Required scripts:

`npm run test:unit`
`npm run test:unit:coverage`

Supports an optional `coverage` workflow input. When `false`, the workflow runs `npm run test:unit`. When `true`, it runs `npm run test:unit:coverage`.

### Release

- Create a git tag for the current sha.
- Promote this tag to a Release.
- Build a changelog based Pull Requests and commits between the current and last tag.
- Use this changelog for the git tag, Release, wiki if available, and CHANGELOG.md file in the repository root.

### New Relic

- Sets a deployment marker in New Relic for the given branch.
- Markers are required for the `production` branch. The `NEW_RELIC_API_KEY` and `NEW_RELIC_DEPLOYMENT_ENTITY_GUID` secrets must be set in the repository for this branch.
- Markers are also supported for the `test$N` and `develop` and `preprod` branches, but you need to set the corresponding New Relic entity GUIDs as secrets in the repository. If you don't, the deployment marker step will be skipped for those branches.

### Reset

If a `test$N` or `develop` branch, reset to the HEAD of the `production` branch
If a production release, reset all `test$N` and `develop` branches to `production` HEAD.

### Mirror Reset

After a reset, call [mirror-reset.yml](.github/workflows/mirror-reset.yml) to mirror reset branches to wpcomvip. Set `mirror_repository` and provide `WPCOMVIP_MIRROR_TOKEN` with write access to the mirror, as shown above.
