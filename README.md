# graduation_research
卒業研究のソースコード

各プログラムは独立した `main()` を持つ単体のC++ファイルで、`src/` 配下にまとまっている。
エディタはCursorでもVSCodeでもいい。

## ディレクトリ構成
```
.
├── src/     ソースコード(.cpp)
├── images/  入力画像(.bmp / .yuv)
├── output/  実行結果の出力先(.yuv)
└── docs/    卒業論文(.pdf)
```
各プログラムは実行時のカレントディレクトリを `src/` として、`../images/` から入力を読み込み、`../output/` へ結果を書き出す(Code Runnerのデフォルト実行時カレントディレクトリはファイルのある場所になる)。

## 環境構築
1. VSCode または Cursor をインストール
2. YUView と Code Runner をインストール
3. **YCbCr** のYUVファイルはYUView で開ける。
設定方法は
表示 => コマンドパレット
>set height 480
>set wide 720
>set chr~~ 420
に設定
4. コード整理は shift + option + f
5. 右上の三角で実行(`src/` 配下のファイルを開いた状態で実行すること)

実行コマンドの最後に 「-> output.txt」 を付け加えるとコンソールログの結果がoutput.txtに出力される。

Macbookの場合、RGB画像は他のソフトを使用しないと見ることができない。(WindowsはView64で見れる)

## ソース一覧

| ファイル | 内容 |
| --- | --- |
| `src/main.cpp` | 背景画像・バイク画像・バイク拡大画像を合成し、合成画像とスペクトル線付き画像を出力 |
| `src/coefficient_determination.cpp` | 背景・バイク画像から合成係数を決定 |
| `src/affine_coefficient_value.cpp` | 背景画像に対するアフィン変換係数の算出 |
| `src/affine_transformation.cpp` | Boy_and_Toys動画像にアフィン変換(回転)を適用 |
| `src/spectre-dct.cpp` | Boy_and_Toys動画像のDCTスペクトルを算出(1ブロック) |
| `src/spectre-dct-1block.cpp` | AI生成画像のDCTスペクトルを算出(1ブロック) |
| `src/spectre-dct-64block.cpp` | 画像のDCTスペクトルを64ブロック単位で算出 |
| `src/spectre-dft.cpp` | Boy_and_Toys動画像のDFTスペクトルを算出(1ブロック) |
| `src/spectre-dft-64block.cpp` | 画像のDFTスペクトルを64ブロック単位で算出 |

なお、Boy_and_Toysは学校の有料動画像であるため、リポジトリには含まれていない(`images/Boy_and_Toys30p.yuv` に自分で配置する必要がある)。代わりにAIで生成してもらった画像(`ai_image.bmp` など)を一部プログラムで利用している。
