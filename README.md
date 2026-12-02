# 2048

Учебная реализация **2048** на WinForms: поле, стрелки, счёт, рекорды.

## Демо

<p align="center">
  <img src="docs/demo.gif" alt="Геймплей 2048 (поле 4×4)" width="480" />
</p>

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
