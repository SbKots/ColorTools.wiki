# SbKots.ColorTools

`SbKots.ColorTools` — это библиотека на C# для работы с цветами.

Библиотека предназначена для преобразования цветов между различными цветовыми моделями и выполнения базовых операций над цветами. Она позволяет работать с моделями **RGB**, **HEX** и **HSL**, а также осветлять, затемнять и смешивать цвета.

## Основные возможности

В библиотеке реализованы следующие методы:

- `HexToRgb(string hex)` — преобразование HEX в RGB
- `RgbToHex(int r, int g, int b)` — преобразование RGB в HEX
- `RgbToHsl(int r, int g, int b)` — преобразование RGB в HSL
- `HslToRgb(double h, double s, double l)` — преобразование HSL в RGB
- `Lighten(RgbColor color, double percent)` — осветление цвета
- `Darken(RgbColor color, double percent)` — затемнение цвета
- `Blend(RgbColor first, RgbColor second, double ratio)` — смешивание двух цветов

## Структура библиотеки

Библиотека содержит следующие основные классы:

- `RgbColor` — модель цвета в формате RGB
- `HslColor` — модель цвета в формате HSL
- `ColorConverter` — статический класс с методами преобразования и обработки цветов

## Пример использования

```csharp
using ColorTools;
using ColorTools.Models;

var rgb = ColorConverter.HexToRgb("#FF8800");
var hex = ColorConverter.RgbToHex(255, 136, 0);
var hsl = ColorConverter.RgbToHsl(255, 0, 0);

Console.WriteLine(rgb); // RGB(255, 136, 0)
Console.WriteLine(hex); // #FF8800
Console.WriteLine(hsl); // HSL(0, 100%, 50%)
```

## Обработка ошибок

Библиотека проверяет входные данные и выбрасывает понятные исключения, если были переданы неверные значения. Это позволяет безопасно использовать методы в приложениях и тестах.

## Навигация

- [[Installation]]
- [[Methods]]
- [[Running Tests Locally]]

