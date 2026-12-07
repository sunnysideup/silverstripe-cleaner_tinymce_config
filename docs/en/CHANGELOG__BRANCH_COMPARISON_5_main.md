# Breaking changes: 5 -> main

Compared: `5` (2bc55e9) -> `main` (54bc05a), generated 2026-12-07.

## Summary

The `main` branch only supports Silverstripe framework 6 and changes how the editor config is applied (new extension hook name, new TinyMCE config class, extra plugins loaded).

## Breaking changes

### PHP

- `Extensions\HtmlEditorAdminExtension::init()` was renamed to `onInit()`. Code calling `init()` on this extension directly, or subclasses overriding `init()`, will no longer work. Rename to `onInit()`.
- `Api\ApplyTinyMceConfigs::applyAll()` now registers two extra TinyMCE plugins (`strippastestyles`, `fullscreenrestoreheight`) that load JS from `client/js/` via `ModuleResourceLoader`. Pasted content now has inline styles/classes stripped, and editor height is restored after full screen. Behaviour of editors changes. The JS files must be present and exposed (run `vendor-expose`/`composer vendor-expose`). Note: the JS files are not in the changed file list, so they may be missing (unconfirmed).
- New extension `Extensions\FormSchemaControllerEditorConfig` is applied to `SilverStripe\Admin\FormSchemaController` (non-LeftAndMain controllers, e.g. elemental inline forms). Editor configs now also apply there.

### Configuration

- YAML extension target changed from `SilverStripe\Forms\HTMLEditor\TinyMCEConfig` to `SilverStripe\TinyMCE\TinyMCEConfig` (needs the framework 6 TinyMCE module). Custom config using the old class name will no longer match.
- `SilverStripe\TinyMCE\TinyMCEConfig.fixed_row_height` is now set to `30` (framework default 20), so editor areas are taller. Override in your own config if undesired.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 sites cannot install this branch.
- `extra.expose` now lists `client/js`; the module needs `silverstripe/vendor-plugin` to expose these resources.
