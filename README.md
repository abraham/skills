# skills

Personal agent skills for setting up and maintaining my projects.

| Skill                                                        | What it does                                                                                                                                                                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [project-conventions](skills/project-conventions/SKILL.md)   | Audits a repo against all of the rules below and applies the others in order                                                                                                                                  |
| [node-version](skills/node-version/SKILL.md)                 | One `engines.node` for every `package.json` in the repo (newest LTS, Firebase Functions' newest supported if the repo has Functions, or every supported LTS for libraries), workflows use `node-version-file` |
| [flutter-version](skills/flutter-version/SKILL.md)           | `environment.flutter` in `pubspec.yaml`, workflows use `flutter-actions/setup-flutter` with its `version-file` action                                                                                         |
| [node-test](skills/node-test/SKILL.md)                       | Small Node libraries test with `node --test` and `node:assert` instead of Jest or Vitest                                                                                                                      |
| [async-ui-state](skills/async-ui-state/SKILL.md)             | Async UI uses typed RemoteData states for initial, pending, success, and failure                                                                                                                              |
| [firebase-emulator](skills/firebase-emulator/SKILL.md)       | Local Firebase development and tests use a `demo-` project ID with the Emulator Suite                                                                                                                         |
| [firebase-deploy](skills/firebase-deploy/SKILL.md)           | Firebase deploys through `abraham/firebase-wif`                                                                                                                                                               |
| [npm-publish](skills/npm-publish/SKILL.md)                   | npm packages publish from a tag with trusted publishing (OIDC), no `NPM_TOKEN`                                                                                                                                |
| [pub-publish](skills/pub-publish/SKILL.md)                   | Dart packages publish to pub.dev from a tag with automated publishing (OIDC), no stored credentials                                                                                                           |
| [environment-url](skills/environment-url/SKILL.md)           | Jobs with `environment` set `url` to the deployed app                                                                                                                                                         |
| [deploy-concurrency](skills/deploy-concurrency/SKILL.md)     | Deploy jobs share a `concurrency` group per target so only one runs at a time                                                                                                                                 |
| [playwright](skills/playwright/SKILL.md)                     | Playwright jobs use the matching image or `playwright install --with-deps`; browser caches are keyed on the job's OS (`/etc/os-release`, so job containers count), arch, and Playwright version               |
| [workflow-permissions](skills/workflow-permissions/SKILL.md) | Every workflow declares least-privilege `permissions`                                                                                                                                                         |
| [ci-gate](skills/ci-gate/SKILL.md)                           | CI with several jobs has one `<file>-required` job (`ci-required`) that needs every blocking job (not `govulncheck`), the only check the ruleset requires                                                     |
| [actions-lock](skills/actions-lock/SKILL.md)                 | `gh-actions-lock` lockfile, verified in the `lint` job                                                                                                                                                        |
| [prettier](skills/prettier/SKILL.md)                         | Prettier config, scripts, and `format:check` in the `lint` job                                                                                                                                                |
| [start-script](skills/start-script/SKILL.md)                 | `npm start` starts the dev server                                                                                                                                                                             |

## Install

```sh
gh skill install abraham/skills
```

Or copy a folder from `skills/` into `~/.agents/skills/` (personal) or `.agents/skills/` (one repo).
