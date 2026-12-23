# xpane-releases

xPane desktop releases and in-app update manifest (binaries only).

## Установка на macOS

1. Скачай `xPane_<версия>_aarch64.dmg` (Mac на Apple Silicon) со страницы [последнего релиза](https://github.com/thothlab/xpane-releases/releases/latest), открой его и перетащи xPane в «Программы».
2. После установки, до первого запуска, выполни в Терминале:

   ```bash
   xattr -dr com.apple.quarantine /Applications/xPane.app
   ```

   Сборка подписана ad-hoc, без нотаризации Apple, и без этой команды macOS не даёт её открыть: пишет, что xPane повреждено или что не удалось проверить разработчика. Команда снимает пометку карантина, которую браузер ставит на скачанный файл. Повторять её нужно после каждой установки из dmg; обновление из самого приложения её не требует.

## Installing on macOS

1. Download `xPane_<version>_aarch64.dmg` (Apple Silicon Macs) from the [latest release](https://github.com/thothlab/xpane-releases/releases/latest), open it and drag xPane to Applications.
2. After installing, before the first launch, run in Terminal:

   ```bash
   xattr -dr com.apple.quarantine /Applications/xPane.app
   ```

   The build is ad-hoc signed and not notarized by Apple, so without this command macOS refuses to open it, saying that xPane is damaged or that the developer cannot be verified. The command removes the quarantine flag the browser puts on downloaded files. Run it again after every install from the dmg; updates from inside the app do not need it.
