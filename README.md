# 2048

Учебная реализация **2048** на WinForms: поле, стрелки, счёт, рекорды.

<!-- ![2048](docs/screenshot.png) -->

> 📷 **Скриншот:** превью в репо нет. Запустите игру, сделайте кадр поля (лучше с цифрами 2/4/8…) → `docs/screenshot.png`, раскомментируйте строку выше.

## Возможности

- размер поля настраивается (`FieldSizeForm`)
- управление стрелками
- счёт и лучший результат
- имя игрока + таблица результатов (файлы: `ResultStorage` / `FileSystem`)

## Стек

- .NET 6 WinForms (`net6.0-windows`)
- `2048WinFormsApp.sln`

## Запуск

Только Windows:

```bash
dotnet run --project 2048WinFormsApp/2048WinFormsApp.csproj
```
