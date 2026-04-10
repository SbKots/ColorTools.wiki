# Methods

## 1. HexToRgb

### Назначение
Преобразует цвет из HEX-строки в объект `RgbColor`.

### Сигнатура
```csharp
RgbColor HexToRgb(string hex)
```

### Параметры
- `hex` — строка цвета в формате `#RGB`, `RGB`, `#RRGGBB` или `RRGGBB`

### Возвращаемое значение
Объект `RgbColor`

### Исключения
- `ArgumentNullException` — если строка равна `null`
- `ArgumentException` — если строка пустая или состоит только из пробелов
- `FormatException` — если строка имеет неверный формат или содержит недопустимые символы

### Пример
```csharp
var color = ColorConverter.HexToRgb("#FF0000");
Console.WriteLine(color); // RGB(255, 0, 0)
```

---

## 2. RgbToHex

### Назначение
Преобразует цвет из RGB в строку HEX.

### Сигнатура
```csharp
string RgbToHex(int r, int g, int b)
```

### Параметры
- `r` — красный компонент от 0 до 255
- `g` — зелёный компонент от 0 до 255
- `b` — синий компонент от 0 до 255

### Возвращаемое значение
Строка в формате `#RRGGBB`

### Исключения
- `ArgumentOutOfRangeException` — если хотя бы один компонент выходит за диапазон 0–255

### Пример
```csharp
string hex = ColorConverter.RgbToHex(255, 136, 0);
Console.WriteLine(hex); // #FF8800
```

---

## 3. RgbToHsl

### Назначение
Преобразует цвет из RGB в HSL.

### Сигнатура
```csharp
HslColor RgbToHsl(int r, int g, int b)
```

### Параметры
- `r` — красный компонент от 0 до 255
- `g` — зелёный компонент от 0 до 255
- `b` — синий компонент от 0 до 255

### Возвращаемое значение
Объект `HslColor`

### Исключения
- `ArgumentOutOfRangeException` — если значения RGB выходят за допустимый диапазон

### Пример
```csharp
var hsl = ColorConverter.RgbToHsl(255, 0, 0);
Console.WriteLine(hsl); // HSL(0, 100%, 50%)
```

---

## 4. HslToRgb

### Назначение
Преобразует цвет из HSL в RGB.

### Сигнатура
```csharp
RgbColor HslToRgb(double h, double s, double l)
```

### Параметры
- `h` — оттенок от 0 до 360
- `s` — насыщенность от 0 до 100
- `l` — светлота от 0 до 100

### Возвращаемое значение
Объект `RgbColor`

### Исключения
- `ArgumentOutOfRangeException` — если значения HSL выходят за допустимый диапазон

### Пример
```csharp
var rgb = ColorConverter.HslToRgb(0, 100, 50);
Console.WriteLine(rgb); // RGB(255, 0, 0)
```

---

## 5. Lighten

### Назначение
Осветляет цвет на заданный процент.

### Сигнатура
```csharp
RgbColor Lighten(RgbColor color, double percent)
```

### Параметры
- `color` — исходный цвет
- `percent` — процент осветления от 0 до 100

### Возвращаемое значение
Новый объект `RgbColor`

### Исключения
- `ArgumentNullException` — если `color == null`
- `ArgumentOutOfRangeException` — если процент выходит за диапазон 0–100

### Пример
```csharp
var color = new RgbColor(100, 100, 100);
var lighter = ColorConverter.Lighten(color, 20);
Console.WriteLine(lighter);
```

---

## 6. Darken

### Назначение
Затемняет цвет на заданный процент.

### Сигнатура
```csharp
RgbColor Darken(RgbColor color, double percent)
```

### Параметры
- `color` — исходный цвет
- `percent` — процент затемнения от 0 до 100

### Возвращаемое значение
Новый объект `RgbColor`

### Исключения
- `ArgumentNullException` — если `color == null`
- `ArgumentOutOfRangeException` — если процент выходит за диапазон 0–100

### Пример
```csharp
var color = new RgbColor(100, 100, 100);
var darker = ColorConverter.Darken(color, 20);
Console.WriteLine(darker);
```

---

## 7. Blend

### Назначение
Смешивает два цвета по коэффициенту.

### Сигнатура
```csharp
RgbColor Blend(RgbColor first, RgbColor second, double ratio)
```

### Параметры
- `first` — первый цвет
- `second` — второй цвет
- `ratio` — коэффициент смешивания от 0 до 1

### Возвращаемое значение
Новый объект `RgbColor`

### Исключения
- `ArgumentNullException` — если один из цветов равен `null`
- `ArgumentOutOfRangeException` — если `ratio` выходит за диапазон 0–1

### Пример
```csharp
var first = new RgbColor(255, 0, 0);
var second = new RgbColor(0, 0, 255);

var mixed = ColorConverter.Blend(first, second, 0.5);
Console.WriteLine(mixed); // примерно RGB(128, 0, 128)
```

---

## Дополнительные замечания

Библиотека специально проверяет входные данные и выбрасывает понятные исключения при ошибках. Это позволяет безопасно использовать её в приложениях и тестировать граничные случаи.


