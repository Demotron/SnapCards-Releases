# SnapCards

SnapCards is a Windows desktop app that reads playing cards from a selected area of the screen. It captures the image,
detects the cards, and shows the parsed result beside the screenshot.

SnapCards currently supports screenshots from **DriveHUD 2** and **Holdem Manager 3 (HM3)**. It reads what is visible on
screen; it does not connect directly to either program.

## Use SnapCards

1. Start SnapCards. It appears in the Windows notification area. Double-click its icon or choose **Show results** from
   the tray menu to open the results window.
2. Press **Ctrl+Shift+S**, then drag to select the screen area containing the cards.
3. Review the parsed cards and screenshot in the results window.
4. Click a result row to copy its cards to the clipboard.
5. Use **Clear all detected cards** to clear the current results list.

Press **Ctrl+Shift+R** to show the results window again. Closing the window hides SnapCards in the notification area;
choose **Exit** from its tray menu to quit. Captures are kept in memory while the app is running.

## Card format

Each card is written as a rank followed by a lowercase suit letter. Cards are concatenated without spaces or separators.
Ten is written as `T`.

| Output   | Meaning                                         |
|----------|-------------------------------------------------|
| `AhKs`   | Ace of hearts, King of spades                   |
| `2d5c`   | Two of diamonds, five of clubs                  |
| `2d7h5c` | Two of diamonds, seven of hearts, five of clubs |

Suit letters are `h` for hearts, `d` for diamonds, `c` for clubs, and `s` for spades.

## Requirements

- Windows
- .NET 11 SDK to build or run from source

## Run

From the repository root:

```powershell
dotnet run --project .\src\SnapCards.csproj
```

## Build

```powershell
dotnet build .\src\SnapCards.csproj
```

## Releases and updates

SnapCards checks the public GitHub Releases page for `Demotron/SnapCards`. To publish an update:

1. Set the `<Version>` in `src/SnapCards.csproj` and create a matching stable release tag, such as `v1.0.1`.
2. Publish the self-contained Windows x64 app and zip the **contents** of the publish directory so `SnapCards.exe` is at
   the ZIP root:

   ```powershell
   dotnet publish .\src\SnapCards.csproj -c Release -r win-x64 --self-contained true -o .\publish
   Compress-Archive -Path .\publish\* -DestinationPath .\SnapCards-win-x64.zip -Force
   ```

3. Attach `SnapCards-win-x64.zip` to the matching public GitHub release.

In Settings, **Check for updates** finds a newer release and **Install** downloads and applies it, then restarts
SnapCards. The app verifies the ZIP against GitHub's SHA-256 release-asset digest. Self-updates require SnapCards to be
installed in a folder the current user can write to; an installation under `Program Files` needs a regular installer
instead.

## Tests

The reference-image tests cover supported DriveHUD 2 and Holdem Manager 3 screenshots, including different hand sizes
and board layouts.

```powershell
dotnet test .\tests\SnapCardsTests\SnapCardsTests.csproj
```
