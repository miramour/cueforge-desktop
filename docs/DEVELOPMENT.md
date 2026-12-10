# Сборка CueForge Desktop

Нужны Windows x64, Git и Node.js 24 LTS. Выполняйте команды из папки репозитория.

```powershell
npm ci
npm run setup:audio
npm run dev
```

Команда `npm run setup:audio` загружает архив FFmpeg из релиза Gyan на GitHub, сверяет SHA-256 и размещает двоичный файл и лицензию в `vendor/ffmpeg`.

```powershell
npm test
npm run build
npm run test:e2e
npm run package
```

Готовый файл появится в `release/` под именем `CueForge-<версия>-Windows-x64.exe`. Графическое ускорение можно отключить в настройках или запустить распакованный `CueForge.exe --safe-mode`.

## Проверки

`npm run test:controls` проверяет плеер, CUE и MIDI с имитацией устройств. `npm run test:formats` проверяет импорт, воспроизведение и обрезку аудио разных форматов. После упаковки можно запустить `npm run demo` и `node scripts/package-smoke.mjs` для проверки готовой сборки.

## Структура

Интерфейс и аудиодвижок находятся в `src/`, работа с файлами и системными функциями Windows — в `electron/`. GitHub Actions собирает приложение и запускает модульные тесты. Для публикации новой версии из `main` используется ручной запуск этого же процесса сборки.
