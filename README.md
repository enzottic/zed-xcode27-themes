# Xcode Default Themes for Zed

The **Default (Light)** and **Default (Dark)** color themes from Xcode 27, ported to [Zed](https://zed.dev).

| Theme | Appearance |
| --- | --- |
| Xcode Default Light | light |
| Xcode Default Dark | dark |

The themes only set colors. Your font settings stay as they are.

## Install

**From the Zed extension gallery** (once published): open the command palette, run `zed: extensions`, search for **Xcode Default Themes**, and click Install.

**Manually:** copy `themes/xcode-default.json` into `~/.config/zed/themes/`.

Then pick a theme with `theme selector: toggle`, or set it in `settings.json`:

```json
{
  "theme": {
    "mode": "system",
    "light": "Xcode Default Light",
    "dark": "Xcode Default Dark"
  }
}
```

## Notes

The editor colors come directly from the `.xccolortheme` files that ship inside Xcode.

Xcode's semantic highlighter can tell symbols from your project apart from symbols in system frameworks. Zed's tree-sitter highlighting can't, so the port uses these defaults:

| Zed token | Xcode color |
| --- | --- |
| `keyword`, `boolean`, `self` | Keywords |
| `type` | Other Type Names (system) |
| `type.definition` | Type Declarations |
| `function` | Project Function and Method Names |
| `function.definition` | Other Declarations |
| `property`, `constant` | Project Property / Constant Names |
| `attribute` | Attributes |
| macros, `#if` | Preprocessor Statements |

Zed also needs colors that Xcode's theme doesn't define, such as panels, tabs, the terminal, and git status. They're derived from the Xcode palette and macOS system colors.

## Disclaimer

Not affiliated with or endorsed by Apple. Xcode is a trademark of Apple Inc.
