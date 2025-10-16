# Б&Р Ассистент PRO v2 (WPF .NET 8)
Функции: чат с GPT, TTS/STT, трей, автозапуск, Ctrl+Alt+B, DOCX-кнопки.

## GitHub EXE (без SDK)
1) Залей содержимое папки в новый репозиторий.
2) Открой вкладку Actions — workflow появится автоматически.
3) Нажми Run workflow.
4) Скачай артефакт BRDesktopAssistant-PRO-v2-win-x64 → в нём publish/BRDesktopAssistant_Pro_v2.exe

## Локальная сборка
```
dotnet restore
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```
