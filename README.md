# jcl-settings

One source of truth for device settings, with transactions and connectors.

Describe your settings once (key, label, group, type, range, presets, flags, how a change takes effect) in a table over your own config struct. Every connector goes through transactions (values from numbers or from text, as forms send them) that validate, merge only what changed, persist, apply and notify listeners. Included connectors: RPC (`config.get`, `config.set`, paged `settings.schema` so hosts can build forms) over jcl-devrpc, and OSC over UDP (only settings flagged safe for unauthenticated LAN access). jcl-esp-ui builds on-device menus from the same table, and [jcl-settings-web](https://github.com/jeremy-lx-design/jcl-settings-web) a browser settings page.

Part of the jcl libraries (category: Device management). Used by [ble-tracking](https://github.com/jeremy-lx-design/ble-tracking).

## API

- `jcl_settings.h`
- `jcl_settings_osc.h`

## Dependencies

- [jcl-json](https://github.com/jeremy-lx-design/jcl-json), [jcl-devrpc](https://github.com/jeremy-lx-design/jcl-devrpc), [jcl-esp-base](https://github.com/jeremy-lx-design/jcl-esp-base)
- ESP-IDF lwip

jcl libraries don't include their dependencies as submodules: the project
using them adds every jcl library it needs, once, side by side.

## Use

```
git submodule add https://github.com/jeremy-lx-design/jcl-settings libs/jcl-settings
```

ESP-IDF: add the folder to `EXTRA_COMPONENT_DIRS` in your project's CMakeLists.txt and
`REQUIRES jcl-settings` in your component.

Build-time sizes (`JCL_SETTINGS_MAX`, `JCL_SETTINGS_STORE_MAX`, `JCL_SETTINGS_OSC_STACK`) have defaults in the headers. To change them, put
a `jcl_config.h` on your include path; every jcl header reads it first. ESP-IDF:
`idf_build_set_property(INCLUDE_DIRECTORIES <dir> APPEND)` before `project()`.

## License

MIT, see LICENSE.
