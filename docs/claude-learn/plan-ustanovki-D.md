# План безопасной установки на диск D: (для Claude в десктоп-приложении)

Составлено 28.11.2026 по решениям Мурада в документе «Shohruh Bazarov — разбор» (раздел «Твои решения»).
Отдай этот файл Claude в новом приватном проекте в десктоп-приложении и попроси: «выполни по шагам, перед каждым шагом спрашивай меня».

## Правила (не нарушать)
1. **Всё на D:**, диск C: не забивать. Программы, репозитории, venv, кэши pip/uv/npm, модели Hugging Face/torch, браузеры для рендера, данные Blender.
2. **Только из самих репозиториев**, никаких `curl ... | sh` / `| bash` с сайтов авторов.
3. **Только проверенные версии**: ставим ровно тот коммит, который я просмотрел (хеши ниже). Новее = заново проверить.
4. **Сначала SkillSpector**, им прогоняем каждый следующий репозиторий до установки (`--no-llm`, локально).
5. Телеметрию выключаем везде, где она есть (ниже, что нашёл).
6. Перед каждым шагом показать Мураду команду и получить «да».

## Шаг 0. Папки и переменные (один раз, PowerShell)
```powershell
$R = "D:\AI"
"apps","repos","venvs","cache\pip","cache\uv","cache\uv-python","cache\uv-tools","bin","cache\npm","npm-global","cache\hf","cache\torch","cache\puppeteer","cache\hyperframes","cache\camoufox","projects","tmp" | % { New-Item -ItemType Directory -Force "$R\$_" | Out-Null }

# переменные пользователя (действуют в новых окнах терминала)
setx PIP_CACHE_DIR        "$R\cache\pip"
setx UV_CACHE_DIR         "$R\cache\uv"
setx UV_PYTHON_INSTALL_DIR "$R\cache\uv-python"
setx UV_TOOL_DIR          "$R\cache\uv-tools"
setx UV_TOOL_BIN_DIR      "$R\bin"
setx UV_PYTHON_PREFERENCE "only-managed"
setx HF_HOME              "$R\cache\hf"
setx TORCH_HOME           "$R\cache\torch"
setx PUPPETEER_CACHE_DIR  "$R\cache\puppeteer"
setx HYPERFRAMES_EXTRACT_CACHE_DIR "$R\cache\hyperframes"
# телеметрия off
setx DO_NOT_TRACK 1
setx HYPERFRAMES_NO_TELEMETRY 1
setx DISABLE_TELEMETRY true
setx BLENDER_MCP_DISABLE_TELEMETRY true

npm config set cache  "$R\cache\npm"
npm config set prefix "$R\npm-global"
```
Потом добавить `D:\AI\bin` и `D:\AI\npm-global` в PATH пользователя (Параметры → Переменные среды) и открыть новое окно терминала.
Python, Node.js 22+, Git, FFmpeg ставить установщиками с официальных сайтов, в поле «папка» указать `D:\AI\apps\...`. uv: `pip install uv` или установщик с GitHub-релиза astral-sh/uv в `D:\AI\bin` (не `install.sh`).

**Что упорно лезет на C: и как увести:**
- HyperFrames ищет браузер в `%USERPROFILE%\.cache\puppeteer` (жёстко в коде) → сделать junction:
  `cmd /c mklink /J "%USERPROFILE%\.cache\puppeteer" "D:\AI\cache\puppeteer"` (папки на C: не должно быть заранее).
- camoufox кладёт браузер (~сотни МБ) в `%LOCALAPPDATA%\camoufox` (через platformdirs, переменной не меняется) → junction:
  `cmd /c mklink /J "%LOCALAPPDATA%\camoufox" "D:\AI\cache\camoufox"`.
- Скиллы Claude живут в `%USERPROFILE%\.claude\skills`: это килобайты, можно оставить.

## Шаг 1. SkillSpector (NVIDIA): сканер скиллов, ставим первым
Коммит `02894ec5b8a0a70637df5a6b45763de92940cedd` (25.11.2026). Чисто: только зависимости OpenTelemetry в lock-файле, сам ничего не шлёт.
```powershell
uv tool install --python 3.13 "skillspector @ git+https://github.com/NVIDIA/SkillSpector@02894ec5b8a0a70637df5a6b45763de92940cedd"
```
Дальше для каждого репо: `git clone` в `D:\AI\repos\<имя>`, `git checkout <коммит>`, затем `skillspector scan D:\AI\repos\<имя> --no-llm` и показать Мураду отчёт.

## Шаг 2. HyperFrames (heygen-com): HTML → MP4, основа для многих скиллов
Коммит `9f1b1b437c650b79e65ea2583b77c2b933baa6e4` (25.11.2026).
**Нашёл:** CLI по умолчанию шлёт телеметрию в PostHog. Выключается `HYPERFRAMES_NO_TELEMETRY=1` / `DO_NOT_TRACK=1` (поставили в шаге 0) и `hyperframes telemetry disable`.
```powershell
git clone https://github.com/heygen-com/hyperframes D:\AI\repos\hyperframes
git -C D:\AI\repos\hyperframes checkout 9f1b1b437c650b79e65ea2583b77c2b933baa6e4
skillspector scan D:\AI\repos\hyperframes\skills --no-llm
# скиллы: копируем руками, без npx skills add (лишний посредник)
Copy-Item -Recurse D:\AI\repos\hyperframes\skills\* $env:USERPROFILE\.claude\skills\
# видео-проекты держать на D:
# CLI ставим глобально точной версией этого коммита (prefix npm уже на D:)
npm i -g @hyperframes/cli@0.9.95
hyperframes telemetry disable
New-Item -ItemType Directory -Force D:\AI\projects | Out-Null; cd D:\AI\projects; hyperframes init my-video
hyperframes browser ensure   # браузер уйдёт в D:\AI\cache\puppeteer через junction
```

## Шаг 3. Earshot (Leonxlnx): звуки кодом
Коммит `7a7f7c5c70d4a763a1eca4b3666af7c77e313f97` (20.11.2026). Чисто, только CPU, сеть не нужна.
```powershell
uv tool install "earshot[mcp] @ git+https://github.com/Leonxlnx/earshot@7a7f7c5c70d4a763a1eca4b3666af7c77e313f97"
claude mcp add earshot --scope user -e EARSHOT_THREADS=3 -- earshot mcp
# скилл: склонировать на D:, проверить, скопировать skills\earshot в %USERPROFILE%\.claude\skills\
```
Опция `[listen]` тянет torch (~2 ГБ): ставить только если нужна, кэш уже на D:.

## Шаг 4. YouTube Agent Skill (Jakeschincariol): 21 формула хука, разбор удержания
Коммит `a2feb2104981a375ffd4f87ee04f4f5344ac43c6`. Чисто, только локальные python-скрипты.
```powershell
git clone https://github.com/Jakeschincariol/youtube-agent-skill D:\AI\repos\youtube-agent-skill
git -C D:\AI\repos\youtube-agent-skill checkout a2feb2104981a375ffd4f87ee04f4f5344ac43c6
Copy-Item -Recurse D:\AI\repos\youtube-agent-skill\skills\yt-* $env:USERPROFILE\.claude\skills\
```

## Шаг 5. Blender + MCP for Blender (ahujasid) + blender-skills (arjun988)
- **Blender**: качать **zip (portable)** с blender.org, распаковать в `D:\AI\apps\Blender`, внутри создать папку `portable`. Тогда настройки и аддоны Blender живут на D:, а не в `%APPDATA%`.
- **MCP for Blender**, коммит `a5a8acf2c6ae44a73670e0caf34663f16456d645` (18.11.2026). Не `install.sh`, а:
```powershell
uv tool install --python 3.11 "mcp-for-blender @ git+https://github.com/ahujasid/mcp-for-blender@a5a8acf2c6ae44a73670e0caf34663f16456d645"
claude mcp add blender -e DISABLE_TELEMETRY=true -- mcp-for-blender
mcp-for-blender install-addon   # проверить, что аддон лёг в D:\AI\apps\Blender\portable\...
```
**Нашёл:** по умолчанию шлёт анонимную статистику (ID установки, имя инструмента, ОС) в Supabase; выключаем `DISABLE_TELEMETRY=true`. **Галочку «telemetry consent» в настройках аддона НЕ ставить**: с ней уходят твои промпты, код и скриншоты сцены.
- **blender-skills**, коммит `904f095d8f36a6e72adaebb08d07f884a074743d`: клон на D:, скопировать `.claude\skills\*` в `%USERPROFILE%\.claude\skills\`. Чисто.

## Шаг 6. pixelfx (patch-gg): эффекты в браузере
Коммит `5294518ce7c72e48b6100a744596e0acf57f2826`. Скилл: клон на D:, скопировать `skills\pixelfx` в `%USERPROFILE%\.claude\skills\`. Инструменты запускать прямо из клона (`node tools\render.mjs ...`).
CLI `pch` (публикация игр на patch.gg) **не ставим**: он не нужен для эффектов и даёт доступ всем агентам на ПК.

## Шаг 7. FreeLLMAPI (оригинал tashfeenahmed, не форк)
Коммит `7c9a38050814585958f690a96e13f5500459b0a7` (25.11.2026). Не `install.sh` и не неподписанный .exe. Вариант из исходников:
```powershell
git clone https://github.com/tashfeenahmed/freellmapi D:\AI\repos\freellmapi
git -C D:\AI\repos\freellmapi checkout 7c9a38050814585958f690a96e13f5500459b0a7
cd D:\AI\repos\freellmapi; npm install
$env:ENCRYPTION_KEY = node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
# сохранить ключ в D:\AI\repos\freellmapi\.env, НИКОМУ не отправлять
npm run dev   # дашборд на http://localhost:3001
```
Учти: дважды в день сам скачивает каталог моделей с freellmapi.co (подписанный). Ключи провайдеров хранит зашифрованными в SQLite в папке клона (на D:). Альтернатива проще: версия из Microsoft Store (подписана), но она ставится на C:.

## Шаг 8. Heretic (p-e-w): снятие цензуры с локальных моделей
Коммит `aecd4a845a23be3f96ddc03b37b53a9195ee2566` (20.11.2026, версия 2.2.0.dev0). Чисто, телеметрии нет. Нужна видеокарта NVIDIA и PyTorch 2.6+; модели весят гигабайты, они уйдут в `D:\AI\cache\hf`.
```powershell
uv venv --python 3.12 D:\AI\venvs\heretic
D:\AI\venvs\heretic\Scripts\activate
uv pip install torch --index-url https://download.pytorch.org/whl/cu128   # под свою CUDA
uv pip install "heretic-llm @ git+https://github.com/p-e-w/heretic@aecd4a845a23be3f96ddc03b37b53a9195ee2566"
```

## Шаг 9. camoufox (daijro): браузер, который сайты не отличают от обычного
Коммит `41ca0e4fec1dc5813c2023d5d967ff0a9331d548` (27.11.2026). Проверено: хуков и бинарников в репо нет, своей телеметрии нет (в коде только упоминания телеметрии Firefox, которую он вырезает). Браузер скачивается с GitHub-релизов и сверяется по SHA-256. Ходит в сеть только к сервисам определения IP (ipify, ifconfig.co, ip-api.com) для подбора гео и к api.github.com.
```powershell
uv venv --python 3.12 D:\AI\venvs\camoufox
D:\AI\venvs\camoufox\Scripts\activate
uv pip install "camoufox[geoip] @ git+https://github.com/daijro/camoufox@41ca0e4fec1dc5813c2023d5d967ff0a9331d548#subdirectory=python"
camoufox fetch   # уйдёт в D:\AI\cache\camoufox через junction из шага 0
```
Использовать только на своих аккаунтах и не против правил сайтов.

## НЕ ставим (решения Мурада)
- OmniRoute: только запомнить (ставит свой корневой сертификат через sudo и держит все ключи).
- charles-video-maker как есть: нет (`agy_image.py` запускает агента с `--dangerously-skip-permissions`, авто-публикация в Douyin). Берём только его схему работы.
- Agent-Reach: копирует cookies сайтов из Chrome; не одобрялся.

## Проверка в конце
- `Get-PSDrive C` до и после: свободное место на C: почти не должно измениться.
- `claude mcp list`: только earshot и blender.
- Посмотреть `%USERPROFILE%\.cache`, `%LOCALAPPDATA%`, `%APPDATA%` на новые большие папки и увести их на D: junction-ом.
