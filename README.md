# AI Helper

AI Helper — расширение для Chrome и программа для компьютера, которые работают через ваш собственный аккаунт DeepSeek на сайте chat.deepseek.com. Без API-ключей и платных токенов. Речь в текст переводит Whisper прямо на вашем компьютере, звук никуда не отправляется.

**Теперь работает и на Windows, и на Mac.** В репозитории две папки: `Windows` и `macOS`. Программа в них одна и та же, отличаются только установщики.

## Что умеет

**Тесты.** Расширение само проходит тест на странице: читает вопрос и варианты, спрашивает DeepSeek, выбирает ответ и переходит к следующему вопросу. Работает с одиночным и множественным выбором, «верно/неверно» и вводом текста. Окончательную кнопку «Завершить тест» без вашего подтверждения не нажимает. Если DeepSeek не ответил, программа ждёт, а не выбирает наугад.

**Конспекты лекций.** Записывает звук лекции из вкладки или со всего компьютера и прямо во время записи переводит речь в текст. Потом DeepSeek делает из текста конспект, и он сохраняется в Word.

**Живой суфлёр (AI Helper Live).** Отдельная программа для созвонов, интервью и выступлений. Она слушает собеседника через звук компьютера и вас через микрофон, а после каждой фразы собеседника показывает готовую реплику в 2–3 предложения. Кнопка «Подробнее» разворачивает ответ. С клавиатуры это Ctrl+Alt+D на Windows и ⌃⌥D на Mac.
- Окно полупрозрачное, всегда поверх других и скрыто от демонстрации экрана.
- При запуске суфлёр сам поднимает bridge и сразу открывает DeepSeek.
- В настройках можно вписать тему разговора, например «физика» или «веб-технологии».
- Языки: украинский, русский, английский.

## Быстрый старт: Windows

1. Скачайте папку `Windows` и дважды щёлкните `install.bat`. Он сам скачает Python и Node.js, если их нет, соберёт расширение, поставит библиотеки и создаст ярлыки на рабочем столе. Права администратора не нужны.
2. В открывшемся `chrome://extensions` включите «Режим разработчика», нажмите «Загрузить распакованное» и выберите папку `extension\dist`. Путь уже скопирован: вставьте его через Ctrl+V.
3. Запустите ярлык **AI Helper (bridge)** и один раз войдите в DeepSeek. Если при регистрации мешает проверка, нажмите «Открыть для входа или регистрации».
4. Для тестов и конспектов нажмите на иконку расширения. Для разговоров запустите **AI Helper Live**.

## Быстрый старт: Mac

Подходит Mac на Apple Silicon (M1 и новее) или Intel с macOS 11 и новее.

1. Скачайте папку `macOS`. Откройте «Терминал», напечатайте `bash ` (с пробелом), перетащите в окно файл `install.command` и нажмите Enter. Установщик сам скачает Python и Node.js, соберёт расширение, поставит библиотеки и положит на рабочий стол **AI Helper (bridge)** и **AI Helper Live**. Пароль Mac не нужен.
2. В открывшемся `chrome://extensions` включите «Режим разработчика» и нажмите «Загрузить распакованное». В окне выбора папки нажмите **Cmd+Shift+G**, вставьте путь (Cmd+V, он уже скопирован) и нажмите Enter.
3. Запустите **AI Helper (bridge)** и один раз войдите в DeepSeek.
4. **Только для суфлёра:** поставьте бесплатный BlackHole 2ch (установщик предложит это сам) и в «Настройке Audio-MIDI» создайте устройство с несколькими выходами из наушников и BlackHole. Через него суфлёр слышит собеседника, потому что macOS не даёт программам слушать звук компьютера напрямую. При первом запуске разрешите AI Helper Live доступ к микрофону.

## Подробная инструкция

В каждой папке есть `docs/Инструкция AI Helper.docx`: полная пошаговая инструкция для обычного пользователя, от установки до работы. В ней описан каждый режим и все настройки, а в конце таблица «что делать, если не работает». Для Mac там отдельный раздел 8: установка, настройка звука для суфлёра и чем Mac отличается от Windows.

# AI Helper

AI Helper is a Chrome extension and a desktop app that work through your own DeepSeek account on chat.deepseek.com. No API keys or paid tokens. Speech is turned into text by Whisper on your own computer, so audio never leaves it.

**Now it works on both Windows and Mac.** The repository has two folders, `Windows` and `macOS`. The program inside is the same; only the installers differ.

## Features

**Tests.** The extension works through a test on the page by itself: it reads the question and options, asks DeepSeek, picks the answer and moves to the next question. It handles single and multiple choice, true/false and text input. It never presses the final "Finish test" button without your confirmation. If DeepSeek doesn't answer, it waits instead of guessing.

**Lecture notes.** Records lecture audio from a tab or the whole computer and transcribes it live. DeepSeek then turns the transcript into notes, saved as a Word file.

**Live assistant (AI Helper Live).** A separate app for calls, interviews and talks. It listens to the other person through your computer's audio and to you through the microphone. After each phrase from the other person it shows a ready reply of 2–3 sentences. The "More" button expands it; the shortcut is Ctrl+Alt+D on Windows and ⌃⌥D on Mac.
- The window is translucent, always on top and hidden from screen sharing.
- On launch it starts the bridge by itself and opens DeepSeek right away.
- You can type the topic of the conversation in the settings, for example "physics" or "web technologies".
- Languages: Ukrainian, Russian, English.

## Quick start: Windows

1. Download the `Windows` folder and double-click `install.bat`. It downloads Python and Node.js if they're missing, builds the extension, installs the libraries and creates desktop shortcuts. No admin rights needed.
2. In the `chrome://extensions` page it opens, turn on "Developer mode", click "Load unpacked" and choose `extension\dist`. The path is already copied, so just paste it with Ctrl+V.
3. Start **AI Helper (bridge)** and sign in to DeepSeek once. If a check blocks sign-up, use the "Open for sign-in or sign-up" button.
4. For tests and lecture notes, click the extension icon. For conversations, start **AI Helper Live**.

## Quick start: Mac

Works on Apple Silicon (M1 and later) or Intel Macs with macOS 11 or later.

1. Download the `macOS` folder. Open Terminal, type `bash ` (with a space), drag `install.command` into the window and press Enter. The installer downloads Python and Node.js, builds the extension, installs the libraries and puts **AI Helper (bridge)** and **AI Helper Live** on your desktop. No Mac password needed.
2. In the `chrome://extensions` page it opens, turn on "Developer mode" and click "Load unpacked". In the folder picker press **Cmd+Shift+G**, paste the path (Cmd+V, it's already copied) and press Enter.
3. Start **AI Helper (bridge)** and sign in to DeepSeek once.
4. **Live assistant only:** install the free BlackHole 2ch (the installer offers it) and, in Audio MIDI Setup, create a Multi-Output Device with your headphones and BlackHole. That is how the assistant hears the other person, because macOS doesn't let apps listen to system audio directly. On first launch, allow AI Helper Live to use the microphone.


-------------------------------------------------------------------------------------------------------------------


## Full guide

Each folder has `docs/Инструкция AI Helper.docx`, a complete step-by-step guide for non-technical users, from installation to everyday use. It covers every mode and setting and ends with a troubleshooting table. Section 8 is about Mac: installation, the audio setup for the live assistant and how Mac differs from Windows. The guide is in Russian.
