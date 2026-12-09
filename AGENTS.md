# Hello World Kodi add-on

## Purpose and layout

This is a minimal tutorial add-on that opens an OK dialog in Kodi. Keep it easy
for someone writing their first add-on to understand.

- Add-on ID: `script.hello.world`; display name: `Hello World`.
- `addon.py`: script entry point. Reads the add-on name using `xbmcaddon.Addon()`
  and opens `xbmcgui.Dialog().ok(addonname, line1)`.
- `addon.xml`: identity, version, dependencies, script registration, and metadata.
- `icon.png`, `fanart.jpg`, and `resources/screenshot-01.jpg` through
  `screenshot-03.jpg`: artwork referenced by the manifest.
- `readme.txt`: user introduction and installation instructions.
- `changelog.txt`: release history.
- `LICENSE.txt`: GNU GPL v2 license.

## Compatibility and changes

The manifest requires `xbmc.python` version `3.0.0` for Kodi 19 and later.
Do not revert it to the old Python 2 dependency (`2.14.0`). The add-on was
successfully tested in Kodi 21.3 on Windows on 9 December 2026.

Kodi provides `xbmcaddon` and `xbmcgui`; normal Python does not include them.
Running `python addon.py` outside Kodi will fail unless those modules are mocked.
There is no build step, third-party Python dependency, or committed test suite.

Keep changes focused. Preserve the add-on ID and manifest entry point unless
explicitly asked to change them. Keep artwork paths valid. For release changes,
update the manifest version and changelog together. Do not add dependencies or
frameworks for this simple example without a concrete need.

## Checks outside Kodi

Run the following from the project root with Python 3. On Windows, use `py -3`
instead of `python` if necessary. These checks do not create bytecode files.

```sh
python -B -c "import ast,pathlib; ast.parse(pathlib.Path('addon.py').read_text()); print('Python syntax OK')"
python -B -c "import pathlib,xml.etree.ElementTree as E; r=E.parse('addon.xml').getroot(); e=next(x for x in r.findall('extension') if x.get('point')=='xbmc.python.script'); assert pathlib.Path(e.get('library')).is_file(); a=next(x for x in r.findall('extension') if x.get('point')=='xbmc.addon.metadata').find('assets'); assert all(pathlib.Path(x.text).is_file() for x in a); print('Manifest, entry point and artwork OK')"
```

For a behavior check outside Kodi, execute `addon.py` with `runpy.run_path()`
after injecting mocked `xbmcaddon` and `xbmcgui` modules into `sys.modules`.
Have `Addon().getAddonInfo('name')` return `Hello World`, then assert that
`Dialog().ok()` is called exactly once with the title `Hello World` and message:

```text
Hello World! We can write anything we want here Using Python
```

Mocks verify the script's calls; they do not verify Kodi integration or rendering.
If the intended dialog text changes, update the expected message accordingly.

## Test inside Kodi

1. Copy the runtime files and artwork into Kodi's add-ons directory under a
   folder named `script.hello.world`. On a standard Windows installation this is
   `%APPDATA%\Kodi\addons\script.hello.world`. Inspect any existing copy before
   replacing it. Edits in this workspace do not automatically update that copy.
2. Start or restart Kodi so it discovers the add-on. Open **Add-ons > My add-ons
   > Program add-ons > Hello World** and enable it if disabled.
3. Choose **Run**. Verify the title is `Hello World` and the message matches the
   text above, with no script error notification.
4. Click **OK**. Verify the dialog closes and Kodi returns to the add-on list.
5. Check the current Kodi log for errors or Python tracebacks related to this
   execution. On a standard Windows installation it is `%APPDATA%\Kodi\kodi.log`.
   Distinguish unrelated Kodi messages from failures in this add-on.

For ZIP installation, package the runtime files beneath a top-level
`script.hello.world/` folder with `addon.xml` directly inside it. Exclude agent
instructions, caches, and test output. Use **Install from zip file** in Kodi;
if Kodi requires a security setting change, let the user handle that step.

Report which checks actually ran, the Kodi version for an integration test,
and any limits. Do not describe a mocked run as a successful test inside Kodi.
