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

- [Архитектура](ARCHITECTURE.md)
- [Проверки](TESTING.md)
