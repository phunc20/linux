

```bash
~/.../understand/yfinance/async ❯❯❯ ls /usr/share/opencc/*.json
/usr/share/opencc/hk2s.json  /usr/share/opencc/s2tw.json   /usr/share/opencc/t2tw.json
/usr/share/opencc/hk2t.json  /usr/share/opencc/s2twp.json  /usr/share/opencc/tw2s.json
/usr/share/opencc/jp2t.json  /usr/share/opencc/t2hk.json   /usr/share/opencc/tw2sp.json
/usr/share/opencc/s2hk.json  /usr/share/opencc/t2jp.json   /usr/share/opencc/tw2t.json
/usr/share/opencc/s2t.json   /usr/share/opencc/t2s.json
~/.../understand/yfinance/async ❯❯❯ bat /usr/share/opencc/s2tw.json
~/.../understand/yfinance/async ❯❯❯ gsettings get org.freedesktop.ibus.engine.libpinyin opencc-config
No such schema “org.freedesktop.ibus.engine.libpinyin”
~/.../understand/yfinance/async ❯❯❯ gsettings get
Usage:
  gsettings [--schemadir SCHEMADIR] get SCHEMA[:PATH] KEY

Get the value of KEY

Arguments:
  SCHEMADIR A directory to search for additional schemas
  SCHEMA    The name of the schema
  PATH      The path, for relocatable schemas
  KEY       The key within the schema


~/.../understand/yfinance/async ❯❯❯ gsettings --help
Unknown command --help

Usage:
  gsettings --version
  gsettings [--schemadir SCHEMADIR] COMMAND [ARGS…]

Commands:
  help                      Show this information
  list-schemas              List installed schemas
  list-relocatable-schemas  List relocatable schemas
  list-keys                 List keys in a schema
  list-children             List children of a schema
  list-recursively          List keys and values, recursively
  range                     Queries the range of a key
  describe                  Queries the description of a key
  get                       Get the value of a key
  set                       Set the value of a key
  reset                     Reset the value of a key
  reset-recursively         Reset all values in a given schema
  writable                  Check if a key is writable
  monitor                   Watch for changes

Use “gsettings help COMMAND” to get detailed help.


~/.../understand/yfinance/async ❯❯❯ gsettings --list-schemas
Unknown command --list-schemas

Usage:
  gsettings --version
  gsettings [--schemadir SCHEMADIR] COMMAND [ARGS…]

Commands:
  help                      Show this information
  list-schemas              List installed schemas
  list-relocatable-schemas  List relocatable schemas
  list-keys                 List keys in a schema
  list-children             List children of a schema
  list-recursively          List keys and values, recursively
  range                     Queries the range of a key
  describe                  Queries the description of a key
  get                       Get the value of a key
  set                       Set the value of a key
  reset                     Reset the value of a key
  reset-recursively         Reset all values in a given schema
  writable                  Check if a key is writable
  monitor                   Watch for changes

Use “gsettings help COMMAND” to get detailed help.


~/.../understand/yfinance/async ❯❯❯ gsettings list-schemas
com.github.libpinyin.ibus-libpinyin.libbopomofo
com.github.libpinyin.ibus-libpinyin.libpinyin
org.freedesktop.ColorHelper
org.freedesktop.ibus
org.freedesktop.ibus.general
org.freedesktop.ibus.general.hotkey
org.freedesktop.ibus.panel
org.freedesktop.ibus.panel.emoji
org.freedesktop.pulseaudio.module-groups
org.gnome.Eolie
org.gnome.Evince
org.gnome.Evince.Default
org.gnome.GWeather4
org.gnome.desktop.a11y
org.gnome.desktop.a11y.applications
org.gnome.desktop.a11y.interface
org.gnome.desktop.a11y.keyboard
org.gnome.desktop.a11y.magnifier
org.gnome.desktop.a11y.mouse
org.gnome.desktop.app-folders
org.gnome.desktop.background
org.gnome.desktop.break-reminders
org.gnome.desktop.break-reminders.eyesight
org.gnome.desktop.break-reminders.movement
org.gnome.desktop.calendar
org.gnome.desktop.datetime
org.gnome.desktop.default-applications
org.gnome.desktop.default-applications.office
org.gnome.desktop.default-applications.office.calendar
org.gnome.desktop.default-applications.office.tasks
org.gnome.desktop.default-applications.terminal
org.gnome.desktop.input-sources
org.gnome.desktop.interface
org.gnome.desktop.lockdown
org.gnome.desktop.media-handling
org.gnome.desktop.notifications
org.gnome.desktop.peripherals
org.gnome.desktop.peripherals.keyboard
org.gnome.desktop.peripherals.mouse
org.gnome.desktop.peripherals.pointingstick
org.gnome.desktop.peripherals.touchpad
org.gnome.desktop.peripherals.trackball
org.gnome.desktop.privacy
org.gnome.desktop.screen-time-limits
org.gnome.desktop.screensaver
org.gnome.desktop.search-providers
org.gnome.desktop.session
org.gnome.desktop.sound
org.gnome.desktop.thumbnail-cache
org.gnome.desktop.thumbnailers
org.gnome.desktop.wm.keybindings
org.gnome.desktop.wm.preferences
org.gnome.settings-daemon.global-shortcuts
org.gnome.settings-daemon.peripherals
org.gnome.settings-daemon.peripherals.smartcard
org.gnome.settings-daemon.peripherals.touchscreen
org.gnome.settings-daemon.plugins
org.gnome.settings-daemon.plugins.color
org.gnome.settings-daemon.plugins.housekeeping
org.gnome.settings-daemon.plugins.media-keys
org.gnome.settings-daemon.plugins.power
org.gnome.settings-daemon.plugins.wwan
org.gnome.settings-daemon.plugins.xsettings
org.gnome.system.locale
org.gnome.system.location
org.gnome.system.proxy
org.gnome.system.proxy.ftp
org.gnome.system.proxy.http
org.gnome.system.proxy.https
org.gnome.system.proxy.socks
org.gtk.Settings.ColorChooser
org.gtk.Settings.Debug
org.gtk.Settings.EmojiChooser
org.gtk.Settings.FileChooser
org.gtk.gtk4.Inspector.Recorder
org.gtk.gtk4.Settings.ColorChooser
org.gtk.gtk4.Settings.Debug
org.gtk.gtk4.Settings.EmojiChooser
org.gtk.gtk4.Settings.FileChooser
~/.../understand/yfinance/async ❯❯❯ gsettings list-schemas | grep pinyin
com.github.libpinyin.ibus-libpinyin.libbopomofo
com.github.libpinyin.ibus-libpinyin.libpinyin
~/.../understand/yfinance/async ❯❯❯ gsettings get com.github.libpinyin.ibus-libpinyin.libpinyin opencc-config
's2tw.json'
~/.../understand/yfinance/async ❯❯❯ gsettings set com.github.libpinyin.ibus-libpinyin.libpinyin opencc-config 's2t.json'
~/.../understand/yfinance/async ❯❯❯ vim
~/.../understand/yfinance/async ❯❯❯ gsettings get com.github.libpinyin.ibus-libpinyin.libpinyin opencc-config
's2t.json'
~/.../understand/yfinance/async ❯❯❯ gsettings set com.github.libpinyin.ibus-libpinyin.libpinyin opencc-config 's2twp.json'
~/.../understand/yfinance/async ❯❯❯ echo
```
