# カスタムCSSで使用できる変数

| 変数 | 説明 |
| :-- | :-- |
| `--yt-lcf-animation-duration` | 基本設定のアニメーション秒数（単位`s`） |
| `--yt-lcf-font-size` | 基本設定の文字サイズ（単位`px`） |
| `--yt-lcf-line-height` | 基本設定の行の高さ（単位なし） |
| `--yt-lcf-stroke-color` | 縁取りの色 |
| `--yt-lcf-stroke-offset` | 縁取りの太さ（単位`px`） |
| `--yt-lcf-stroke-blur` | 縁取りのぼかし（単位`px`） |

# 種類別設定の例

* メンバーのメッセージの縁取りの色を濃い緑（`#050`）にする\
メンバーのカスタムCSS: `--yt-lcf-stroke-color: #050;`
* モデレーターのメッセージが流れるスピードを1/2にする\
モデレーターのカスタムCSS: `animation-duration: calc(var(--yt-lcf-animation-duration) * 2);`
* チャンネル管理者のメッセージの文字サイズを2倍にする\
チャンネル管理者のカスタムCSS: `font-size: calc(var(--yt-lcf-font-size) * 2);`
* （強制的に）背景を消す\
カスタムCSS: `background: none !important;`