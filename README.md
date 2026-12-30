# Theme Plugins

Theme plugins for Orca, with matching app, editor, and terminal colors. They contain only data and request no permissions.

## Themes

Each theme is available for the app, editor, and terminal.

| Theme | Description | App and editor | Terminal |
|---|---|---|---|
| High Contrast Dark | White text on black, light blue borders, orange focus rings | [JSON](themes/high-contrast-dark.json) | [JSON](terminal/high-contrast-dark.json) |
| High Contrast Light | Dark gray text on white, deep blue borders, blue focus rings | [JSON](themes/high-contrast-light.json) | [JSON](terminal/high-contrast-light.json) |
| ANSI Classic Dark | Light gray text on black, classic ANSI terminal colors | [JSON](themes/ansi-classic-dark.json) | [JSON](terminal/ansi-classic-dark.json) |
| ANSI Classic Light | Black text on white, ANSI colors darkened for readability | [JSON](themes/ansi-classic-light.json) | [JSON](terminal/ansi-classic-light.json) |

## Use a theme

1. Enable **Theme Plugins** under **Settings → Plugins**.
2. In **Settings → Appearance**, choose a **Light** theme for the light theme setting and a **Dark** theme for **Dark theme**.
3. Set the editor theme to **Same as app theme**. To use these colors only in the editor, select the theme there and leave the app theme unchanged.
4. In **Settings → Terminal**, choose the matching terminal palette.

## Try it locally

Run these commands from the folder containing `orca-plugin.json`. On Linux outside Orca use `orca-ide`.

```sh
orca plugin validate . --json
orca plugin dev load . --json
```

Use `orca plugin dev unload . --json` to remove the development folder. To install a snapshot, unload the development copy first and run `orca plugin install . --json`.

## 색상 수정하기

테마마다 앱·편집기 색은 `themes/`, 터미널 색은 `terminal/`의 같은 이름 파일에 있습니다.

- `themes/<테마>.json`의 `tokens`에서 앱 색을 바꿉니다. `--border`는 구분선, `--ring`은 키보드 포커스, `--worktree-sidebar-active-border`는 선택된 작업 공간의 테두리입니다.
- 편집기는 같은 파일의 `tokenColors`를 사용합니다. 예를 들어 `comment`의 `settings.foreground`를 바꾸면 주석 색이 달라집니다.
- `terminal/<테마>.json`을 수정한 뒤에는 **설정 → 터미널**에서 테마를 다시 선택하세요. Orca는 선택 시점의 색상을 설정에 복사합니다.
- 개발 폴더는 저장할 때 자동으로 새로 고칩니다. 반영되지 않으면 `orca plugin dev reload . --json`을 실행하세요. 각 테마 JSON은 16 KiB 이내로 유지하고 `orca plugin validate . --json`으로 검사하세요.

## Release

See [the repository README](../../README.md#버전과-릴리스).

[Theme reference](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-themes.md) · [Supported tokens](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-theme-tokens.md) · [Publishing guide](https://orca.dev/docs/plugins/publish)

## License

Distributed under the MIT license.
