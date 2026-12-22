# Redocly OpenAPI: linter, editor, and live preview

**Write OpenAPI in VS Code the way you write code.**
Lint as you type, autocomplete keys and values, go to the definition of a `$ref`, find all references, and preview the API docs live.

[![Visual Studio Marketplace version](https://vsmarketplacebadges.dev/version/Redocly.openapi-vs-code.svg)](https://marketplace.visualstudio.com/items?itemName=Redocly.openapi-vs-code)
[![Open VSX version](https://img.shields.io/open-vsx/v/Redocly/openapi-vs-code)](https://open-vsx.org/extension/Redocly/openapi-vs-code)
[![Open VSX downloads](https://img.shields.io/open-vsx/dt/Redocly/openapi-vs-code)](https://open-vsx.org/extension/Redocly/openapi-vs-code)

![OpenAPI in VS Code: start from a template, lint as you type, browse the API Tree, autocomplete, go to definition, find all references, and preview the API docs](https://redocly.com/images/vscode/openapi-vscode-demo.gif)

The extension supports OpenAPI 3.2, 3.1, 3.0, Swagger 2.0, AsyncAPI, Arazzo, Overlay, OpenRPC, and GraphQL schemas.
It works with YAML and JSON, with one file or with many files.
It uses the lint engine of [Redocly CLI](https://github.com/Redocly/redocly-cli), so your editor and your CI/CD pipeline apply the same rules.

## Get started

1. Install **Redocly OpenAPI** from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Redocly.openapi-vs-code).
   For VSCodium, Cursor, and other editors that use Open VSX, install it from [Open VSX](https://open-vsx.org/extension/Redocly/openapi-vs-code).
1. Open an API description in YAML or JSON.
   To start a new one, create a YAML file, type `openapi`, and select a [template](#start-from-an-openapi-or-asyncapi-template).
1. To preview the API documentation, select the **Redocly preview** button in the upper-right corner of the editor.

The extension works without a configuration file and without a Redocly account.
To choose your own lint rules, [add a `redocly.yaml` file](#configuration).

## Features

- [Lint and validate OpenAPI as you type](#lint-and-validate-openapi-as-you-type)
- [OpenAPI autocomplete and IntelliSense](#openapi-autocomplete-and-intellisense)
- [Go to Definition and Peek Definition](#go-to-definition-and-peek-definition)
- [Find All References](#find-all-references)
- [API Tree outline](#api-tree-outline)
- [Hover documentation](#hover-documentation)
- [Live preview of API docs](#live-preview-of-api-docs)
- [Bundle and dereference](#bundle-and-dereference)
- [OpenAPI and AsyncAPI templates](#start-from-an-openapi-or-asyncapi-template)
- [API Scorecard](#api-scorecard)

### Lint and validate OpenAPI as you type

The OpenAPI linter checks your API description against the specification and your API style guide each time you edit it.
The editor underlines each problem, and the **Problems** panel lists all of them.
For a misspelled field, the message suggests the correct name.

![Screenshot of the OpenAPI linter in VS Code: it underlines a misspelled field and suggests the correct name](https://redocly.com/images/vscode/openapi-vscode-lint.png)

The linter finds these problems, for example:

- Unknown, misspelled, and missing fields
- Values of the wrong type
- `$ref` values that do not resolve
- Security schemes that are not defined
- Violations of your API style guide, such as an operation without a summary

Start with a built-in ruleset, choose from the [built-in rules](https://redocly.com/docs/cli/rules/built-in-rules), or write your own [configurable rules](https://redocly.com/docs/cli/rules/configurable-rules) and [plugins](https://redocly.com/docs/cli/custom-plugins).

To hide one problem and keep its rule, hover over the problem, select **Quick Fix**, and select **Add to ignore file: _rule_**.
The extension adds the problem to the [`.redocly.lint-ignore.yaml` file](https://redocly.com/docs/cli/commands/lint#generate-ignore-file), and Redocly CLI ignores it too.

### OpenAPI autocomplete and IntelliSense

As you type, the extension suggests what the specification allows at the cursor position:

- Keys of the current object
- Values from a fixed set, such as `type`, `in`, and `required`
- `$ref` values: the components of the expected type, and the paths to local files
- `example` and `default` values from the `enum` on the same level
- Rules, severities, and rulesets in the `redocly.yaml` file

![Screenshot of OpenAPI autocomplete in VS Code: it lists the keys that an operation can have](https://redocly.com/images/vscode/openapi-vscode-autocomplete.png)

### Go to Definition and Peek Definition

Navigate a multi-file OpenAPI description as you navigate source code.
Right-click a `$ref` value and select **Go to Definition**.
To see the target inline and stay in the current file, select **Peek** > **Peek Definition**.

Go to Definition works in YAML and JSON files, for a `$ref` to the same file, to another local file, or to a remote URL.
A remote file opens in a read-only tab.
The extension keeps a downloaded file for 5 minutes.
To download it again, run the **Redocly OpenAPI: Refresh remote references** command.

### Find All References

Before you change a schema, find each place that uses it.
Place the cursor on a component name or on a `$ref` value, then right-click and select **Find All References**.
The list includes the references from each API description that uses the file, and from the local files that the description references.

![Screenshot of Find All References in VS Code: it lists each $ref that points to an OpenAPI schema](https://redocly.com/images/vscode/openapi-vscode-find-references.png)

A file of shared components has results after the extension validates an API description that references it.
Open that API description, or add it to the `apis` section of your `redocly.yaml` file and reload the VS Code window.
The extension validates the APIs in this section when it starts.

### API Tree outline

The **API Tree** view in the Explorer is an outline of your API description.
Use it to move through a long file: select a path, an operation, or a schema, and the editor goes to it.

The outline follows your edits and lists the main parts of each format, such as paths, channels, workflows, and components.
The Explorer displays the view when the active file is an API description that states its version, such as `openapi: 3.1.0`.

### Hover documentation

Hover over a key in an API description or in the `redocly.yaml` file.
The hint displays the description of the key, its path in the file, and a link to its documentation.

In an API description, the hint also displays the [node type](https://redocly.com/learn/openapi/openapi-visual-reference/openapi-node-types) and the property.
For example, the hint for `operationId` displays the type `Operation` and the property `operationId`.
Your own [configurable rules](https://redocly.com/docs/cli/rules/configurable-rules) and [custom plugins](https://redocly.com/docs/cli/custom-plugins) use the same names, so you can write them without a search in the specification.
For an example of a rule, see [Configuration](#configuration).

### Live preview of API docs

Preview your API documentation next to the source.
The preview uses [Redoc CE](https://github.com/Redocly/redoc), updates as you type, and matches the light or dark mode of your VS Code theme.
It renders OpenAPI, Swagger 2.0, and AsyncAPI descriptions, and GraphQL schemas.

![Screenshot of the live preview of OpenAPI documentation in VS Code, next to the YAML source](https://redocly.com/images/vscode/openapi-vscode-redoc-preview.png)

To set the Redoc CE options, colors, fonts, and logos, see [Live preview](https://redocly.com/docs/vscode/live-preview).

### Bundle and dereference

To get a multi-file API description as one document, run the **Redocly OpenAPI: Bundle API description** command.
Select one of the formats: **YAML**, **JSON**, **YAML, dereferenced**, or **JSON, dereferenced**.
A dereferenced bundle has the content of the target in place of each `$ref`.
The bundle opens in a new unsaved tab, and it includes your unsaved changes and the `decorators` of your `redocly.yaml` file.

### Start from an OpenAPI or AsyncAPI template

In a new YAML file, type `openapi` or `asyncapi`, and select a template from the suggestions.
The templates are short API descriptions of a cafe for OpenAPI 3.2, 3.1, and 3.0, and for AsyncAPI 3.0.

To add a template to an empty JSON file or to a new file, run the **Redocly OpenAPI: Add template** command.

### API Scorecard

Check an API description against the quality levels that your organization sets in Redocly Platform.
The scorecard requires a Redocly project.
To set it up, see [API Scorecard](https://redocly.com/docs/platform/config/scorecard-classic).

To open the scorecard, run the **Redocly OpenAPI: Redocly scorecard** command.
To sign in or sign out, run the **Redocly OpenAPI: Redocly login** or **Redocly OpenAPI: Redocly logout** command.

## Configuration

Without a configuration file, the linter uses the [`recommended` ruleset](https://redocly.com/docs/cli/rules/recommended).
To set your own rules, create a `redocly.yaml` file in the root directory of your workspace, for example:

```yaml
apis:
  main:
    root: openapi/openapi.yaml
extends:
  - recommended
rules:
  operation-summary: error
  rule/operation-id-camel-case:
    subject:
      type: Operation
      property: operationId
    assertions:
      casing: camelCase
    message: operationId must be camelCase.
```

Under `apis`, list the root file of each API description.
The extension displays these names in the tabs of the preview.

Under `rules`, change the severity of a built-in rule, or add your own rule with a name that starts with `rule/`.
To find the `type` and `property` for your rule, [hover over a key](#hover-documentation) in your API description.

Save the `redocly.yaml` file to apply your changes.
For all options, see [Redocly configuration](https://redocly.com/docs/cli/configuration) and the guide to [API standards](https://redocly.com/docs/cli/api-standards).

### Settings

Change these settings in the VS Code **Settings** editor or in the `settings.json` file:

- `redoclyOpenAPI.configPath`: the path to the Redocly configuration file, relative to the workspace folder.
  Default: `redocly.yaml`
- `redoclyOpenAPI.features.scorecard`: turns the API Scorecard on or off.
  Default: `true`

### Multi-root workspaces

In a [multi-root workspace](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces), each folder can have its own `redocly.yaml` file.
The extension validates each file with the configuration of its folder, and the preview lists the APIs of every folder.
The Redocly login and the scorecard use the `redocly.yaml` file of the first folder that has one.

## Use the same rules in CI

Run the same lint rules in your pipeline with [Redocly CLI](https://redocly.com/docs/cli):

```sh
npx @redocly/cli@latest lint
```

The command lints each API in your `redocly.yaml` file and uses the same ignore file.

## Known limitations

- Autocomplete, the API Scorecard, and the Cursor context panel work in YAML files only.
- Arazzo, Overlay, and OpenRPC descriptions have no live preview.
- GraphQL schemas have linting and the live preview only.
- On [vscode.dev](https://vscode.dev) and [github.dev](https://github.dev), these features are not available: **Find All References**, the **API Tree** view, the API Scorecard, the Cursor context panel, custom plugins, the `htmlTemplate` option, and the commands to add a template, bundle, refresh remote references, sign in, and sign out.
- The read-only tab of a remote file has no linting, hover documentation, or navigation.
- **Find All References** does not search remote files, example values, or keys that the specification does not define.
- The special characters `/`, `$`, and `#` do not trigger VS Code suggestions, and VS Code does not suggest values inside a snippet.
- The Cursor context panel is deprecated.
  A future release replaces it with hover documentation.
  See [Type hints vs Cursor context](https://redocly.com/docs/vscode/type-hints-vs-cursor-context), and add feedback in the [tracking issue](https://github.com/Redocly/redocly-vs-code/issues/89).

## Troubleshooting

If the extension does not work as you expect, check these conditions:

- The extension is enabled in the current workspace.
- Your `redocly.yaml` file is not empty, and it is in the root directory of the workspace folder or at the path in the `redoclyOpenAPI.configPath` setting.
- Your file has the extension `.yaml`, `.yml`, `.json`, `.graphql`, or `.gql`.

If you do not see the preview button, make sure that the `workbench.editor.editorActionsLocation` setting is not `hidden`.

If VS Code displays `No definition found`, the target of the `$ref` does not exist, or the extension did not download the remote file.
Wait until validation finishes, and check the **Problems** panel.

To report a problem or suggest an idea, [open an issue](https://github.com/Redocly/redocly-vs-code/issues/new/choose).
Include the version of the extension, the version of VS Code, and a small API description that reproduces the problem.

## More resources

- [Extension documentation](https://redocly.com/docs/vscode)
- [Changelog](https://marketplace.visualstudio.com/items/Redocly.openapi-vs-code/changelog)
- [Guide to `$ref`](https://redocly.com/learn/openapi/ref-guide)

## License

Installation and usage of the extension are subject to the terms and conditions of the [Redocly Subscription agreement](https://redocly.com/subscription-agreement).
