# 2048

Учебная реализация игры 2048 на WinForms.

- поле с настраиваемым размером (`FieldSizeForm`)
- управление стрелками
- счёт и лучший результат
- имя игрока и таблица результатов (хранилище на файлах: `ResultStorage` / `FileSystem`)

## Стек

- .NET 6 WinForms (`net6.0-windows`)
- `2048WinFormsApp.sln`

## Запуск

Только Windows:

```bash
dotnet run --project 2048WinFormsApp/2048WinFormsApp.csproj
```
