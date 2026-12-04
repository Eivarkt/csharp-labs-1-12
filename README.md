# Сучасні мови програмування – лабораторні роботи №1–12

Звіти до лабораторних робіт з дисципліни «Сучасні мови програмування» (C# / .NET 10).

| Поле | Значення |
|------|----------|
| Студент | Терещенко Є.О. |
| Група | 301-пТК |
| Варіант | 3 – «Університет» |
| Перевірила | Двірна О.А. |

## Звіти

| № | Тема | Файл |
|---|------|------|
| 1 | Git, структура solution | [Звіт_ЛР01_Терещенко.docx](reports/Звіт_ЛР01_Терещенко.docx) |
| 2 | ООП-модель предметної області | [Звіт_ЛР02_Терещенко.docx](reports/Звіт_ЛР02_Терещенко.docx) |
| 3 | Сучасні можливості C#: record, pattern matching | [Звіт_ЛР03_Терещенко.docx](reports/Звіт_ЛР03_Терещенко.docx) |
| 4 | Колекції, generics, LINQ | [Звіт_ЛР04_Терещенко.docx](reports/Звіт_ЛР04_Терещенко.docx) |
| 5 | Делегати, події, extension methods | [Звіт_ЛР05_Терещенко.docx](reports/Звіт_ЛР05_Терещенко.docx) |
| 6 | Валідація та винятки | [Звіт_ЛР06_Терещенко.docx](reports/Звіт_ЛР06_Терещенко.docx) |
| 7 | JSON, файли та конфігурація | [Звіт_ЛР07_Терещенко.docx](reports/Звіт_ЛР07_Терещенко.docx) |
| 8 | Async та HTTP | [Звіт_ЛР08_Терещенко.docx](reports/Звіт_ЛР08_Терещенко.docx) |
| 9 | Модульні тести xUnit | [Звіт_ЛР09_Терещенко.docx](reports/Звіт_ЛР09_Терещенко.docx) |
| 10 | SOLID, DI та логування | [Звіт_ЛР10_Терещенко.docx](reports/Звіт_ЛР10_Терещенко.docx) |
| 11 | ASP.NET Core REST API | [Звіт_ЛР11_Терещенко.docx](reports/Звіт_ЛР11_Терещенко.docx) |
| 12 | Entity Framework Core та SQLite | [Звіт_ЛР12_Терещенко.docx](reports/Звіт_ЛР12_Терещенко.docx) |

## Код

Код лабораторних робіт лежить у корені репозиторію (стан після ЛР №12); історія комітів показує кожну роботу окремо – `Lab 01` … `Lab 12`.

```
ModernProgramming.slnx
src/University.Domain/   предметна модель, сервіси, правила
src/University.App/      консольний застосунок (демонстрації ЛР №1–10)
src/University.Api/      ASP.NET Core Minimal API + EF Core / SQLite (ЛР №11–12)
tests/University.Tests/  модульні тести xUnit
```

Запуск (потрібен .NET SDK 10):

```
dotnet build
dotnet run --project src/University.App
dotnet test
cd src/University.Api
dotnet ef database update
dotnet run
```

Початковий репозиторій з Pull Request до кожної роботи: [modern-programming-labs](https://github.com/Eivarkt/modern-programming-labs) (теги `lab-01` … `lab-12`).
