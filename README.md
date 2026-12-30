# Breeze NG for Flatpak

`org.kde.KStyle.BreezeNG` brings [Breeze NG](https://github.com/Morzilla/breeze-ng) to Flatpak applications built
on the KDE runtime (`org.kde.Platform`), the way the Kvantum, Darkly and Klassy extensions do. It holds:

| What | Where in the sandbox | Found by |
|---|---|---|
| the widget style (`breezeng6.so`) | `/usr/share/runtime/lib/plugins/BreezeNG/styles` | the runtime itself: `styles/` is merged into its plugin path |
| Aurora's Qt Quick Controls style (`org.kde.breezeng`) | `/usr/share/runtime/lib/plugins/BreezeNG/lib/breeze-ng-qml` | `QML_IMPORT_PATH` (see below) |
| Aurora for Kirigami (`org.kde.desktop.so`, `org.kde.breezeng.so`) | `/usr/share/runtime/lib/plugins/BreezeNG/lib/breeze-ng-kirigami` | `QT_PLUGIN_PATH` (see below) |

Window decorations are drawn by KWin outside the sandbox: they are not part of the extension.

## Runtime version

The extension's branch must match the runtime of the applications: `6.10` on this branch (`6.11` on `main`). For an application on another
runtime (`flatpak info <app-id>` shows it), change `branch` and `runtime-version` in the manifest and build again.

## Build and install

```sh
flatpak-builder --user --install --install-deps-from=flathub --force-clean build org.kde.KStyle.BreezeNG.json
```

The manifest builds a fixed commit of Breeze NG (`commit` in both modules); move it forward to follow the `ng` branch.

## Make the applications use it

Only the widget style is picked up by itself (with `widgetStyle=BreezeNG` in `kdeglobals`). Aurora for Qt Quick and
Kirigami applications, and the settings of Breeze NG, need overrides. For every application:

```sh
flatpak override --user --filesystem=xdg-config/breezengrc:ro --filesystem=xdg-config/kwinrc:ro --filesystem=xdg-config/kdeglobals:ro
flatpak override --user \
    --env=QML_IMPORT_PATH=/usr/share/runtime/lib/plugins/BreezeNG/lib/breeze-ng-qml \
    --env=QT_PLUGIN_PATH=/usr/share/runtime/lib/plugins/BreezeNG/lib/breeze-ng-kirigami:/app/lib/plugins:/usr/share/runtime/lib/plugins
```

Add an application ID at the end of each command to do it for one application only.

### Why Kirigami applications fail without it

With Aurora as the look, Breeze NG's session script sets `QT_QUICK_CONTROLS_STYLE=org.kde.breezeng`, and Flatpak
passes it into the sandbox. Without this extension and the overrides above, Kirigami applications stop at start with
`module "org.kde.breezeng" is not installed`. If you do not want the extension, drop the variable instead:

```sh
flatpak override --user --unset-env=QT_QUICK_CONTROLS_STYLE
```
