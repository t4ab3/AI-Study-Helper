# AI Helper

**Русский** · [English](#english)

Помощник для учёбы и разговоров на базе DeepSeek. Работает через ваш обычный аккаунт на chat.deepseek.com: без API-ключей и без платных токенов. Речь в текст переводит Whisper прямо на вашем компьютере, звук никуда не уходит.

**Windows и Mac.** Здесь две папки, `Windows` и `macOS`. Программа в них одна и та же, разные только установщики. Скачайте папку для своей системы.

## Что умеет

**Тесты.** Расширение для Chrome само проходит тест на странице. Оно читает вопрос и варианты, спрашивает DeepSeek, отмечает ответ и переходит дальше. Понимает одиночный и множественный выбор, «верно/неверно» и ввод текста. Финальную кнопку «Завершить тест» без вашего подтверждения не нажимает. Если DeepSeek не ответил, ждёт, а не выбирает наугад.

**Конспекты лекций.** Записывает звук лекции из вкладки или со всего компьютера и сразу переводит речь в текст. Когда лекция закончится, DeepSeek делает из текста конспект, и он сохраняется в Word.

**Живой суфлёр (AI Helper Live).** Отдельная программа для созвонов, интервью и выступлений. Слушает собеседника через звук компьютера, а вас через микрофон. После каждой фразы собеседника показывает готовую реплику в 2–3 предложения, которую можно сразу сказать.
- «Подробнее» разворачивает ответ: кнопкой или клавишами Ctrl+Alt+D (на Mac ⌃⌥D) из любой программы.
- Ваши собственные фразы суфлёр учитывает как контекст и не противоречит им.
- Окно полупрозрачное, всегда поверх других и скрыто от демонстрации экрана.
- Тему разговора можно вписать в настройках, например «физика» или «веб-технологии».
- Языки: украинский, русский, английский. Разговоры сохраняются в папку `Диалоги`.

## Что понадобится

- Windows 10 / 11 или macOS 11+ (Mac на Apple Silicon или Intel).
- Google Chrome и аккаунт DeepSeek (бесплатный).
- До 3 ГБ на диске: библиотеки и модель распознавания речи.
- Для суфлёра — наушники, иначе микрофон услышит собеседника.

Python и Node.js ставить заранее не нужно: установщик скачает их сам.

## Установка на Windows

1. Скачайте папку `Windows` и дважды щёлкните `install.bat`. Он сам скачает недостающее, соберёт расширение, поставит библиотеки и создаст ярлыки на рабочем столе. Права администратора не нужны.
2. Откроется `chrome://extensions`. Включите «Режим разработчика», нажмите «Загрузить распакованное» и выберите папку `extension\dist`. Путь уже скопирован, вставьте его через Ctrl+V.
3. Запустите ярлык **AI Helper (bridge)** и один раз войдите в DeepSeek. Если при регистрации мешает проверка, нажмите «Открыть для входа или регистрации».

## Установка на Mac

1. Скачайте папку `macOS`. Откройте «Терминал», напечатайте `bash ` (с пробелом), перетащите в окно файл `install.command` и нажмите Enter. Установщик сделает всё сам и положит на рабочий стол **AI Helper (bridge)** и **AI Helper Live**. Пароль Mac не нужен.
2. Откроется `chrome://extensions`. Включите «Режим разработчика» и нажмите «Загрузить распакованное». В окне выбора папки нажмите **Cmd+Shift+G**, вставьте путь (Cmd+V, он уже скопирован) и нажмите Enter.
3. Запустите **AI Helper (bridge)** и один раз войдите в DeepSeek.
4. Только для суфлёра: поставьте бесплатный **BlackHole 2ch** (установщик предложит сам) и в «Настройке Audio-MIDI» создайте устройство с несколькими выходами из наушников и BlackHole. macOS не даёт программам слушать звук компьютера напрямую, поэтому суфлёр слышит собеседника через BlackHole.

## Как запускать

| Что | Windows | Mac |
|---|---|---|
| Bridge (нужен для всего) | ярлык **AI Helper (bridge)** | ярлык **AI Helper (bridge)** |
| Тесты и конспекты | значок AI Helper в Chrome | значок AI Helper в Chrome |
| Живой суфлёр | `live-assistant\AI Helper Live.exe` | `live-assistant/AI Helper Live.app` |

Ярлык **AI Helper Live** установщик уже положил на рабочий стол. Сам файл лежит в папке программы, в `live-assistant`.
- Его можно скопировать или перенести куда угодно: на рабочий стол, в панель задач, в Dock. Программу он найдёт сам, потому что установщик и суфлёр запоминают её папку.
- Bridge для суфлёра отдельно запускать не нужно: если он выключен, суфлёр включит его сам и сразу откроет DeepSeek.
- Если программа ещё не установлена, файл попросит сначала запустить установщик.

Сначала установите программу, потом переносите файл. Саму папку программы после установки лучше не двигать. Если переместили, запустите установщик ещё раз.

**Первый запуск.** Windows может показать синее окно «Система Windows защитила ваш компьютер»: так бывает с любой программой без цифровой подписи. Нажмите «Подробнее» → «Выполнить в любом случае». Исходник `.exe` открыт, он лежит в `live-assistant\launcher`. Mac при первом запуске суфлёра спросит доступ к микрофону, нажмите «Разрешить».

## Инструкция

В каждой папке есть `docs/Инструкция AI Helper.docx`. Это пошаговая инструкция для обычного пользователя, от установки до работы. В ней описаны все режимы и настройки, а в конце таблица «что делать, если не работает». Про Mac там отдельный раздел 8. Технические подробности — в `README.md` внутри папки.

---

<a id="english"></a>

# AI Helper (English)

A study and conversation helper built on DeepSeek. It works through your regular account on chat.deepseek.com: no API keys, no paid tokens. Speech is turned into text by Whisper on your own computer, so audio never leaves it.

**Windows and Mac.** There are two folders here, `Windows` and `macOS`. The program is the same in both; only the installers differ. Download the folder for your system.

## Features

**Tests.** The Chrome extension works through a test on the page by itself. It reads the question and options, asks DeepSeek, marks the answer and moves on. It handles single and multiple choice, true/false and text input. It never presses the final "Finish test" button without your confirmation. If DeepSeek doesn't answer, it waits instead of guessing.

**Lecture notes.** Records lecture audio from a tab or the whole computer and transcribes it as it goes. When the lecture ends, DeepSeek turns the transcript into notes, saved as a Word file.

**Live assistant (AI Helper Live).** A separate app for calls, interviews and talks. It listens to the other person through your computer's audio and to you through the microphone. After each phrase from the other person it shows a ready reply of 2–3 sentences you can say right away.
- "More" expands the reply: the button, or Ctrl+Alt+D (⌃⌥D on Mac) from any app.
- Your own phrases are taken as context, and the hints never contradict them.
- The window is translucent, always on top and hidden from screen sharing.
- You can type the topic of the conversation in the settings, for example "physics" or "web technologies".
- Languages: Ukrainian, Russian, English. Conversations are saved to the `Диалоги` folder.

## Requirements

- Windows 10 / 11 or macOS 11+ (Apple Silicon or Intel Mac).
- Google Chrome and a DeepSeek account (free).
- Up to 3 GB of disk space for the libraries and the speech recognition model.
- Headphones for the live assistant, otherwise the microphone hears the other person.

You don't need to install Python or Node.js beforehand: the installer downloads them.

## Install on Windows

1. Download the `Windows` folder and double-click `install.bat`. It downloads what's missing, builds the extension, installs the libraries and creates desktop shortcuts. No admin rights needed.
2. `chrome://extensions` opens. Turn on "Developer mode", click "Load unpacked" and choose `extension\dist`. The path is already copied, so paste it with Ctrl+V.
3. Start **AI Helper (bridge)** and sign in to DeepSeek once. If a check blocks sign-up, use the "Open for sign-in or sign-up" button.

## Install on Mac

1. Download the `macOS` folder. Open Terminal, type `bash ` (with a space), drag `install.command` into the window and press Enter. The installer does the rest and puts **AI Helper (bridge)** and **AI Helper Live** on your desktop. No Mac password needed.
2. `chrome://extensions` opens. Turn on "Developer mode" and click "Load unpacked". In the folder picker press **Cmd+Shift+G**, paste the path (Cmd+V, it's already copied) and press Enter.
3. Start **AI Helper (bridge)** and sign in to DeepSeek once.
4. Live assistant only: install the free **BlackHole 2ch** (the installer offers it) and, in Audio MIDI Setup, create a Multi-Output Device with your headphones and BlackHole. macOS doesn't let apps listen to system audio directly, so the assistant hears the other person through BlackHole.

## Starting it

| What | Windows | Mac |
|---|---|---|
| Bridge (needed for everything) | **AI Helper (bridge)** shortcut | **AI Helper (bridge)** shortcut |
| Tests and lecture notes | AI Helper icon in Chrome | AI Helper icon in Chrome |
| Live assistant | `live-assistant\AI Helper Live.exe` | `live-assistant/AI Helper Live.app` |

The installer has already put an **AI Helper Live** shortcut on your desktop. The file itself is in the program's `live-assistant` folder.
- You can copy or move it anywhere: the desktop, the taskbar, the Dock. It finds the program by itself, because the installer and the assistant remember its folder.
- You don't need to start the bridge for the assistant: if it's off, the assistant starts it and opens DeepSeek right away.
- If the program isn't installed yet, the launcher asks you to run the installer first.

Install first, then move the launcher. Better not to move the program folder after installing. If you do, run the installer again.

**First launch.** Windows may show a blue "Windows protected your PC" window, as it does for any unsigned program. Click "More info" → "Run anyway". The `.exe` source is open, in `live-assistant\launcher`. On Mac, the assistant asks for microphone access the first time; click "Allow".

## Guide

Each folder has `docs/Инструкция AI Helper.docx`, a step-by-step guide for non-technical users, from installation to everyday use. It covers all modes and settings and ends with a troubleshooting table. Section 8 is about Mac. The guide is in Russian. Technical details are in `README.md` inside each folder.
