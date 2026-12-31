# DuPanel
<sub>Windows 1.26.1 · Android 2.26.1 · Linux 3.26.1 · macOS 4.26.1 · iOS 5.26.1</sub>

Dual-pane (orthodox) file manager for Windows, macOS, Linux, Android and iOS. Familiar function-key layout (F3–F8). One program, native on every system. Free, no ads; the app collects no data.

**Website: [dupanel.dev](https://dupanel.dev)** · [Русский ниже ↓](#русский)

## Download

By downloading DuPanel, you agree to the Terms of Use: https://dupanel.dev/terms

Versions: each system has its own version number. The leading digit is the system — Windows 1.xx, Android 2.xx, Linux 3.xx, macOS 4.xx, iOS 5.xx — and the digits after the dot are the release number, the same on all systems. The latest version of each system is in [Releases](https://github.com/U-Said/DuPanel-releases/releases).

| Platform | File |
|---|---|
| **Windows 10/11** (Intel/AMD), installer | [DuPanel-Setup.exe](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Setup.exe)<br><sub>Version 1.26.1</sub> |
| **Windows 10/11**, portable | [DuPanel-Windows.zip](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Windows.zip)<br><sub>Version 1.26.1</sub> |
| **Windows 11 on Arm** (Snapdragon PCs, such as Surface Pro and Surface Laptop with Snapdragon), installer | [DuPanel-Setup-arm64.exe](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Setup-arm64.exe)<br><sub>Version 1.26.1</sub> |
| **Windows 11 on Arm**, portable | [DuPanel-Windows-arm64.zip](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Windows-arm64.zip)<br><sub>Version 1.26.1</sub> |
| **macOS 13 or later** (Apple Silicon and Intel) | [DuPanel-macOS.zip](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-macOS.zip)<br><sub>Version 4.26.1</sub> |
| **Linux** (x64, desktops with GTK 3) | [DuPanel-Linux.tar.gz](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Linux.tar.gz)<br><sub>Version 3.26.1</sub> |
| **Android 8.0+** (arm64: almost every phone and tablet) | [DuPanel-arm64.apk](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-arm64.apk)<br><sub>Version 2.26.1</sub> |
| Android, universal (if the regular APK does not install: older and uncommon devices) | [DuPanel.apk](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel.apk)<br><sub>Version 2.26.1</sub> |
| **iPhone and iPad**, iOS 15 or later (installed with your own Apple ID, see below) | [DuPanel-iOS.ipa](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-iOS.ipa)<br><sub>Version 5.26.1</sub> |

The links always lead to the release marked Latest. What is new in each version is in its release notes.

### Other ways to install

- **Scoop** (Windows x64 and ARM64): `scoop bucket add u-said https://github.com/U-Said/scoop-bucket`, then `scoop install u-said/dupanel`.
- **Homebrew** (macOS 13 or later): `brew install --cask u-said/tap/dupanel`.
- **Snap** (Linux x64, beta channel): `sudo snap install dupanel --beta`.

These packages are updated separately, so the release number in them can differ from the release marked Latest.

## What it does

- **Two panels** with drive buttons, a path line with the drive's free space (tap it to type a path), columns (name, type, size, modified, created, attributes), natural sorting, a jump to a name by typing its initial letter, a name filter, folder history and fast scrolling.
- **Familiar function keys:** F3 view, F4 edit, F5 copy, F6 move, F7 new folder, F8 delete, Alt+F7 search, Ctrl+M multi-rename, Insert / Space / Shift+arrows / Num+ / Num− to select. Keyboard shortcuts can be reassigned. On a phone or tablet everything works by touch.
- **Safe file operations:** progress with cancel, a question on every name conflict (replace, replace older, skip, rename); a file is written under a temporary name and gets its real name only when complete; a moved file is deleted only after its copy is complete. The copy window can be sent to the background, and the next operations wait their turn.
- **Archives:** ZIP opens as a folder — copy in and out, pack, unpack, test. 7z and TAR (also with GZ, XZ, BZ2) open as folders too and can be changed: copy in, rename, delete, edit. RAR, ISO, CAB, WIM and other archives open as read-only folders through the built-in 7-Zip; ZIP, 7z, RAR, TAR and more can be unpacked. RAR is unpack-only.
- **Network:** FTP and FTPS, SFTP (password or key, host key check), SMB network folders. “Save position” also keeps a server folder (without the password), and it opens again at the next start; if Android unloads DuPanel in the background, the panel comes back on the same server. Server folders can be bookmarks. Passwords are never saved.
- **Viewer (F3, or “Open with” of your system):** text and code with highlighting in many encodings, hex, pictures (including HEIC, AVIF, JPEG XL and previews of camera RAW), audio and video in the built-in player, PDF, Markdown, CSV tables, Word, Excel, PowerPoint and OpenDocument documents, EPUB and FB2 books, fonts, archive contents. Documents, PDFs and archives with a password open after you enter it; the password is not saved.
- **Editing:** a built-in text editor (F4). Word, Excel and PowerPoint files (.docx, .xlsx, .pptx and their macro-enabled versions) are edited right in the viewer: text, cells and formulas, rows, columns and sheets. PDF: form fields, notes, pen, highlighting, a picture of your signature, rotating and deleting pages. Everything you did not edit is kept as it was.
- **Tools:** file search by name and content, multi-rename with preview (if one rename fails, all are rolled back), folder comparison and synchronization, file comparison, SHA-256 and MD5 checksums and checking against checksum lists, folder sizes, attributes, properties.
- **Bookmarks and favorites:** Bookmarks for folders on the device or on a server, your own folder buttons above the panels, favorite apps or programs on the toolbar in your order and in groups.
- **Your look:** light and dark theme, color presets, your own colors and font sizes, line or color-tile icons, the toolbar and the Vertical bar with your buttons and programs.
- **Android:** DuPanel is in “Open with” and “Share” of other apps (“Save to DuPanel”); Categories (photos, video, music, documents, APK, archives, downloads); the player in the notification and on the lock screen; copying goes on after you leave DuPanel, with the progress in a notification; a favorite app can open in a window over DuPanel or beside it, where the system supports it.
- **iPhone and iPad:** DuPanel works in its own folder, which you also see in the Files app; “Add from Files” and “Save to Files”; FTP, FTPS and SFTP. Not available on iOS: archives other than ZIP, SMB network folders, the trash.
- A built-in manual with search (Settings → Manual). English and Russian interface.

## Install and update

**Windows.** Installer: run `DuPanel-Setup.exe` (`DuPanel-Setup-arm64.exe` on Arm). It installs DuPanel for your user without administrator rights into `%LOCALAPPDATA%\Programs\DuPanel` with a Start menu shortcut; a new version installs over the old one, DuPanel updates itself, and it is removed in Settings → Apps (the settings file `DuPanel.json` in that folder stays). Portable version: unpack the zip into any folder (for example `C:\Programs\DuPanel`) and run `DuPanel.exe`. Settings live next to it in `DuPanel.json` (in `%APPDATA%\DuPanel` if the folder is read-only) — the program is portable. If Windows shows “Windows protected your PC”, click More info → Run anyway: the program is not code-signed. To update, replace the folder contents.

**macOS.** Unpack and move DuPanel to Applications. DuPanel is not notarized by Apple, so macOS blocks the first launch of each new version you download. Open DuPanel and close the warning; do not choose Move to Trash. Then, on macOS 15 and later, open System Settings → Privacy & Security, scroll down to the message about DuPanel, click Open Anyway and confirm with your password or Touch ID; on macOS 14 and earlier Control-click DuPanel in Applications → Open, then Open again. To update, quit DuPanel (⌘Q), replace the app and allow it the same way.

**Linux.** Unpack, run `./dupanel`; `./install.sh` adds it to the applications menu. To update, replace the folder contents with the new version. The player and the PDF libraries are inside the package; the trash and SMB network folders use the desktop's own tools (gio, gvfs). In the Snap version, connect an SMB folder in your file manager and open it in DuPanel with its drive button.

**Android.** Open the APK on the phone and allow installing from this source. If Google Play Protect warns about an unknown app, tap More details → Install anyway. DuPanel asks for access to all files — it needs it to manage files. A new version installs over the older one and keeps its settings.

**iPhone and iPad.** DuPanel is not in the App Store, and the IPA file is not signed by Apple. Install DuPanel-iOS.ipa from a computer with a sideloading tool such as AltStore or Sideloadly: it signs the app with your own Apple ID. On iOS 16 and later turn on Settings → Privacy & Security → Developer Mode; if iOS asks, trust your Apple ID in Settings → General → VPN & Device Management. With a free Apple ID the app runs for 7 days and then has to be renewed (AltStore can do it by itself). Your files are in the Files app → On My iPhone → DuPanel.

[Privacy policy](https://dupanel.dev/privacy) — DuPanel collects nothing; files go only to servers you connect to yourself.

## Open-source components

DuPanel's packages include open-source libraries under the LGPL (mpv, FFmpeg, 7-Zip and others). The releases carry their source code:

- Windows — `DuPanel-libmpv-windows-sources.tar`, `DuPanel-7zip-sources.tar`;
- Linux — `DuPanel-libmpv-linux-sources.tar`, `DuPanel-linux-system-libs-sources.tar`, `DuPanel-7zip-sources.tar`;
- macOS and iOS — `DuPanel-7zip-sources.tar` (it also describes the player library build for macOS and iOS);
- Android — `DuPanel-android-sources.tar`.

About → Open-source components lists every component with its license and links to the archives of that very version.

## Support the project

DuPanel is free. If it helps you, you can [support the author with a voluntary donation](https://app.lava.top/4179967925). If you like, mention DuPanel in your donation comment so the author knows which project you’re supporting.

Windows, Surface, Word, Excel and PowerPoint are trademarks of the Microsoft group of companies. Apple, macOS, iPhone, iPad and Touch ID are trademarks of Apple Inc., registered in the U.S. and other countries and regions; App Store is a service mark of Apple Inc. IOS is a trademark or registered trademark of Cisco in the U.S. and other countries and is used under license. Android and Google Play are trademarks of Google LLC. Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries. Snapdragon is a trademark of Qualcomm Incorporated. Arm is a registered trademark of Arm Limited (or its subsidiaries). Other names are trademarks of their respective owners. DuPanel is an independent product, not affiliated with, endorsed or sponsored by any of them.

---

## Русский

Двухпанельный (ортодоксальный) файловый менеджер для Windows, macOS, Linux, Android и iOS. Привычная раскладка функциональных клавиш (F3–F8). Одна программа, родная на каждой системе. Бесплатно, без рекламы; программа ничего не собирает.

**Сайт: [dupanel.dev](https://dupanel.dev)**

### Скачать

Скачивая DuPanel, вы принимаете Условия использования: https://dupanel.dev/terms

Версии: у каждой системы свой номер версии. Первая цифра — система: Windows 1.xx, Android 2.xx, Linux 3.xx, macOS 4.xx, iOS 5.xx, а цифры после точки — номер выпуска, общий для всех систем. Последняя версия каждой системы — в [Releases](https://github.com/U-Said/DuPanel-releases/releases).

| Система | Файл |
|---|---|
| **Windows 10/11** (Intel/AMD), установщик | [DuPanel-Setup.exe](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Setup.exe)<br><sub>Версия 1.26.1</sub> |
| **Windows 10/11**, переносная | [DuPanel-Windows.zip](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Windows.zip)<br><sub>Версия 1.26.1</sub> |
| **Windows 11 на Arm** (компьютеры со Snapdragon, например Surface Pro и Surface Laptop со Snapdragon), установщик | [DuPanel-Setup-arm64.exe](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Setup-arm64.exe)<br><sub>Версия 1.26.1</sub> |
| **Windows 11 на Arm**, переносная | [DuPanel-Windows-arm64.zip](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Windows-arm64.zip)<br><sub>Версия 1.26.1</sub> |
| **macOS 13 и новее** (Apple Silicon и Intel) | [DuPanel-macOS.zip](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-macOS.zip)<br><sub>Версия 4.26.1</sub> |
| **Linux** (x64, рабочий стол с GTK 3) | [DuPanel-Linux.tar.gz](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-Linux.tar.gz)<br><sub>Версия 3.26.1</sub> |
| **Android 8.0+** (arm64: почти все телефоны и планшеты) | [DuPanel-arm64.apk](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-arm64.apk)<br><sub>Версия 2.26.1</sub> |
| Android, универсальный (если обычный APK не ставится: старые и редкие устройства) | [DuPanel.apk](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel.apk)<br><sub>Версия 2.26.1</sub> |
| **iPhone и iPad**, iOS 15 и новее (ставится своим Apple ID, см. ниже) | [DuPanel-iOS.ipa](https://github.com/U-Said/DuPanel-releases/releases/latest/download/DuPanel-iOS.ipa)<br><sub>Версия 5.26.1</sub> |

Ссылки всегда ведут на выпуск с отметкой Latest. Что нового в каждой версии — в описании её выпуска.

#### Другие способы установки

- **Scoop** (Windows x64 и ARM64): `scoop bucket add u-said https://github.com/U-Said/scoop-bucket`, затем `scoop install u-said/dupanel`.
- **Homebrew** (macOS 13 и новее): `brew install --cask u-said/tap/dupanel`.
- **Snap** (Linux x64, канал beta): `sudo snap install dupanel --beta`.

Эти пакеты обновляются отдельно, поэтому номер выпуска в них может отличаться от выпуска с отметкой Latest.

### Что умеет

- **Две панели** с кнопками дисков, строкой пути со свободным местом диска (касание — ввод пути), колонками (имя, тип, размер, изменён, создан, атрибуты), естественной сортировкой, переходом к имени по первой букве, фильтром, историей папок и быстрой прокруткой.
- **Привычные функциональные клавиши:** F3 просмотр, F4 правка, F5 копировать, F6 переместить, F7 папка, F8 удалить, Alt+F7 поиск, Ctrl+M групповое переименование, Insert / Пробел / Shift+стрелки / Num+ / Num− для выделения. Сочетания клавиш можно переназначить. На телефоне и планшете всё делается касаниями.
- **Надёжные операции:** прогресс с отменой, вопрос при каждом совпадении имён (заменить, заменить более старые, пропустить, переименовать); файл пишется под временным именем и получает настоящее имя только целиком; перемещаемый файл удаляется только после полной копии. Окно копирования можно свернуть в фон, следующие операции ждут своей очереди.
- **Архивы:** ZIP открывается как папка — копировать внутрь и наружу, упаковать, распаковать, проверить. 7z и TAR (и в GZ, XZ, BZ2) тоже открываются как папки, и их можно менять: копировать внутрь, переименовывать, удалять, править. RAR, ISO, CAB, WIM и другие архивы открываются как папки только для чтения через встроенный 7-Zip; распаковываются ZIP, 7z, RAR, TAR и другие. RAR только распаковывается.
- **Сеть:** FTP и FTPS, SFTP (пароль или ключ, проверка ключа сервера), сетевые папки SMB. «Сохранить позицию» запоминает и папку на сервере (без пароля) — при следующем запуске она откроется снова; если Android выгрузил DuPanel в фоне, панель вернётся на тот же сервер. Папки на сервере можно добавить в закладки. Пароли не сохраняются.
- **Просмотр (F3 или «Открыть с помощью» системы):** текст и код с подсветкой во многих кодировках, hex, картинки (в том числе HEIC, AVIF, JPEG XL и превью снимков RAW), аудио и видео во встроенном плеере, PDF, Markdown, таблицы CSV, документы Word, Excel, PowerPoint и OpenDocument, книги EPUB и FB2, шрифты, содержимое архивов. Документы, PDF и архивы с паролем открываются после ввода пароля; пароль не сохраняется.
- **Правка:** встроенный редактор текста (F4). Файлы Word, Excel и PowerPoint (.docx, .xlsx, .pptx и их версии с макросами) правятся прямо в просмотрщике: текст, ячейки и формулы, строки, столбцы и листы. PDF: поля форм, заметки, перо, выделение маркером, рисунок подписи, поворот и удаление страниц. Всё, что вы не правили, остаётся как было.
- **Инструменты:** поиск по имени и содержимому, групповое переименование с предпросмотром (если одно переименование не удалось, откатываются все), сравнение и синхронизация папок, сравнение файлов, контрольные суммы SHA-256 и MD5 и проверка по спискам сумм, размеры папок, атрибуты, свойства.
- **Закладки и избранное:** «Закладки» на папки устройства и сервера, свои кнопки папок над панелями, избранные приложения или программы на панели инструментов в своём порядке и по группам.
- **Свой вид:** светлая и тёмная тема, готовые наборы цветов, свои цвета и размеры шрифтов, линейные значки или «Цветные плашки», панель инструментов и «Вертикальная панель» со своими кнопками и программами.
- **Android:** DuPanel есть в «Открыть с помощью» и «Поделиться» других приложений («Сохранить в DuPanel»); «Категории» (фото, видео, музыка, документы, APK, архивы, загрузки); плеер в уведомлении и на экране блокировки; копирование продолжается, когда вы уходите из DuPanel, ход работы — в уведомлении; избранное приложение может открываться в окне поверх DuPanel или рядом с ним, где система это умеет.
- **iPhone и iPad:** DuPanel работает в своей папке, которую видно и в приложении «Файлы»; «Добавить из «Файлов»» и «Сохранить в «Файлы»»; FTP, FTPS и SFTP. На iOS нет: архивов, кроме ZIP, сетевых папок SMB, корзины.
- Встроенная инструкция с поиском («Настройки» → «Инструкция»). Интерфейс на русском и английском.

### Установка и обновление

**Windows.** Установщик: запустите `DuPanel-Setup.exe` (на Arm — `DuPanel-Setup-arm64.exe`). Он ставит DuPanel для вашего пользователя без прав администратора в `%LOCALAPPDATA%\Programs\DuPanel` с ярлыком в «Пуске»; новая версия ставится поверх, DuPanel обновляется сам, удаляется в «Параметры → Приложения» (файл настроек `DuPanel.json` в этой папке остаётся). Переносная версия: распакуйте архив в любую папку (например, `C:\Programs\DuPanel`) и запустите `DuPanel.exe`. Настройки лежат рядом, в `DuPanel.json` (если папка только для чтения — в `%APPDATA%\DuPanel`), — программа портативная. Если Windows покажет «Windows защитила ваш компьютер», нажмите «Подробнее» → «Выполнить в любом случае»: у программы нет цифровой подписи. Для обновления замените содержимое папки.

**macOS.** Распакуйте и перенесите DuPanel в «Программы». DuPanel не нотаризован Apple, поэтому macOS блокирует первый запуск каждой новой скачанной версии. Откройте DuPanel и закройте предупреждение; не выбирайте «Переместить в Корзину». Затем в macOS 15 и новее откройте «Системные настройки» → «Конфиденциальность и безопасность», прокрутите до сообщения о DuPanel, нажмите «Всё равно открыть» и подтвердите паролем или Touch ID; в macOS 14 и раньше — щелчок с Control по DuPanel в «Программах» → «Открыть», затем ещё раз «Открыть». Для обновления завершите DuPanel (⌘Q), замените программу и разрешите её так же.

**Linux.** Распакуйте, запустите `./dupanel`; `./install.sh` добавит его в меню программ. Для обновления замените содержимое папки новой версией. Плеер и библиотеки для PDF уже внутри пакета; корзина и сетевые папки SMB используют средства рабочего стола (gio, gvfs). В версии Snap папку SMB сначала подключите в файловом менеджере системы, а в DuPanel откройте её кнопкой диска.

**Android.** Откройте APK на телефоне и разрешите установку из этого источника. Если Google Play Защита предупредит о неизвестном приложении, нажмите «Подробнее» → «Всё равно установить». DuPanel попросит доступ ко всем файлам — без него файловый менеджер не может работать. Новая версия ставится поверх прежней, настройки сохраняются.

**iPhone и iPad.** DuPanel нет в App Store, а файл IPA не подписан Apple. Установите DuPanel-iOS.ipa с компьютера программой для установки приложений, например AltStore или Sideloadly: она подписывает приложение вашим Apple ID. В iOS 16 и новее включите «Настройки» → «Конфиденциальность и безопасность» → «Режим разработчика»; если iOS попросит, доверьте своему Apple ID в «Настройки» → «Основные» → «VPN и управление устройством». С бесплатным Apple ID приложение работает 7 дней, затем его нужно продлить (AltStore умеет делать это сам). Ваши файлы — в приложении «Файлы» → «На iPhone» → DuPanel.

[Политика конфиденциальности](https://dupanel.dev/privacy#ru) — DuPanel ничего не собирает; файлы уходят только на серверы, к которым вы подключаетесь сами.

### Открытые компоненты

В пакетах DuPanel есть открытые библиотеки под LGPL (mpv, FFmpeg, 7-Zip и другие). Их исходный код приложен к выпускам:

- Windows — `DuPanel-libmpv-windows-sources.tar`, `DuPanel-7zip-sources.tar`;
- Linux — `DuPanel-libmpv-linux-sources.tar`, `DuPanel-linux-system-libs-sources.tar`, `DuPanel-7zip-sources.tar`;
- macOS и iOS — `DuPanel-7zip-sources.tar` (там же описана сборка библиотеки плеера для macOS и iOS);
- Android — `DuPanel-android-sources.tar`.

«О программе» → «Открытые компоненты» — список всех компонентов с лицензиями и ссылки на архивы именно этой версии.

### Поддержать проект

DuPanel бесплатен. Если он вам полезен, можно [поддержать автора добровольным донатом](https://app.lava.top/4179967925). Если хотите, укажите DuPanel в комментарии к донату, чтобы автор знал, какой проект вы поддерживаете.

Windows, Surface, Word, Excel и PowerPoint — товарные знаки группы компаний Microsoft. Apple, macOS, iPhone, iPad и Touch ID — товарные знаки Apple Inc., зарегистрированные в США и других странах и регионах; App Store — знак обслуживания Apple Inc. IOS — товарный знак или зарегистрированный товарный знак Cisco в США и других странах, используется по лицензии. Android и Google Play — товарные знаки Google LLC. Linux® — зарегистрированный товарный знак Линуса Торвальдса в США и других странах. Snapdragon — товарный знак Qualcomm Incorporated. Arm — зарегистрированный товарный знак Arm Limited (или её дочерних компаний). Другие названия — товарные знаки их владельцев. DuPanel — независимый продукт, не связанный с этими компаниями, не одобренный и не спонсируемый ими.

© 2026 U-Said
