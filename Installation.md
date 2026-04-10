
# Installation

## Установка пакета

Библиотека опубликована в GitHub Packages под именем:

```text
SbKots.ColorTools
```

## Добавление источника GitHub Packages

Перед установкой пакета необходимо добавить источник пакетов GitHub Packages:

```powershell
dotnet nuget add source "https://nuget.pkg.github.com/SbKots/index.json" --name GitHubPackages --username "SbKots" --password "YOUR_GITHUB_TOKEN" --store-password-in-clear-text
```

Где:

- `SbKots` — имя пользователя GitHub
- `YOUR_GITHUB_TOKEN` — Personal Access Token с правом `read:packages`

## Установка пакета через терминал

```powershell
dotnet add package SbKots.ColorTools --version 1.0.0 --source "https://nuget.pkg.github.com/SbKots/index.json"
```

## Установка пакета через Visual Studio

1. Открыть проект в Visual Studio.
2. Перейти в меню **Tools -> NuGet Package Manager -> Manage NuGet Packages**.
3. Добавить источник:
   ```text
   https://nuget.pkg.github.com/SbKots/index.json
   ```
4. При необходимости указать данные для входа:
   - Username: `SbKots`
   - Password: GitHub token
5. Найти пакет `SbKots.ColorTools`.
6. Нажать **Install**.

## Подключение пространства имён

После установки пакета можно использовать следующие пространства имён:

```csharp
using ColorTools;
using ColorTools.Models;
```

## Пример

```csharp
using ColorTools;

string hex = ColorConverter.RgbToHex(255, 0, 0);
Console.WriteLine(hex);
```

