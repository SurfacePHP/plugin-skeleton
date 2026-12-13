# SurfacePHP plugin skeleton

Run from the SDK checkout with Python 3.9+, Composer 2 and PHP 8.4+.

```sh
python3 tools/plugin-skeleton/plugin.py new example-widget --feature editor
python3 tools/plugin-skeleton/plugin.py new example-device --android
python3 tools/plugin-skeleton/plugin.py adopt plugins/*
python3 tools/plugin-skeleton/plugin.py check plugins/*
python3 tools/plugin-skeleton/plugin.py sync plugins/* --sdk '^1.0'
```

`new` refuses existing directories. Use `--directory` to change the parent.
For an NSH feature, adapt the example component to the actual NSH export
or replace it with typed `Nsh::call()` methods. For Android, replace the
working ping operation with your bridge implementation. Dependencies and
permissions belong in Composer metadata. Test the resulting package in
an app before committing its repository and adding it as a submodule.

`adopt` previews migration of existing packages. Add `--write` to fill
missing or wildcard PHP/SDK requirements and append missing ignore rules.
It checks all input packages before writing. Existing bounded constraints,
platform metadata, scripts, documentation and implementations are preserved.

`check` validates the shared package contract, Composer metadata, native
entry filenames and PHP syntax. It does not run platform integration tests.
`sync` previews SDK constraints. Add `--write` to update only that requirement
via Composer, without installing dependencies, running scripts or replacing
source files. Review changes and update lock files in consuming apps separately.
