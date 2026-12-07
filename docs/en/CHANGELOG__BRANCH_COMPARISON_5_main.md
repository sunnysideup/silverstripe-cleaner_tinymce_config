# Breaking changes: 5 -> main

Compared: `5` (2bc55e9) -> `main` (7498319), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 only and targets the TinyMCE module's `SilverStripe\TinyMCE\TinyMCEConfig`. Sites on Silverstripe 4 or 5 cannot use it.

## Breaking changes

### PHP

- `Sunnysideup\CleanerTinyMCEConfig\Extensions\HtmlEditorAdminExtension::init()` was renamed to `onInit()`. Code that calls `init()` on this extension directly will break. Fix: call `onInit()`, or let the `LeftAndMain` extension hook run it.
- `ApplyTinyMceConfigs::applyAll()` now also enables two additional TinyMCE plugins, `strippastestyles` and `fullscreenrestoreheight`. Their JS files are loaded from `client/js/` through `ModuleResourceLoader`. This changes editor behaviour: pasted content has its inline styles and classes stripped, and the editor height is restored after full-screen. The files are not listed in the changed-files list, so confirm that `client/js/strip-paste-styles.js` and `client/js/fullscreen-restore-height.js` exist on `main` and are exposed (unconfirmed).
- The extension now applies the editor configs on every `FormSchemaController` that is not a `LeftAndMain`, through the new `FormSchemaControllerEditorConfig` extension. For example, inline Elemental block forms are now affected. Fix: check those editors, or remove the extension from `FormSchemaController` in your own YAML.

### Configuration

- `_config/config.yml`: the extension is now registered on `SilverStripe\TinyMCE\TinyMCEConfig`. It was registered on `SilverStripe\Forms\HTMLEditor\TinyMCEConfig`. This follows the framework change, but the `SilverStripe\Forms\HTMLEditor\TinyMCEConfig` config no longer applies. Fix: move any project config that targets the old class name.
- New default `fixed_row_height: 30` on `SilverStripe\TinyMCE\TinyMCEConfig`. This changes the default editable-area height from the framework's 20px per row. Fix: override it in your own YAML if you want the old height.
- A new extension, `FormSchemaControllerEditorConfig`, is registered on `SilverStripe\Admin\FormSchemaController`.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.0`. Fix: upgrade the site to Silverstripe 6 first, or stay on branch `5`.
- `extra.expose` now lists `client/js`. Run `composer vendor-expose` (or an install/update) so the JS assets are published.
