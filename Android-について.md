サイズについて
 - px
Pixelsの略です。
実際の画面上のPixelがそのままの単位になります。
たとえば、480px × 800pxの画面であれば、
1pxは画面の1/480という事になります。

 - dp(dip)
Density-independent Pixels(密度に非依存のピクセル)の略です。
ディスプレイ解像度の物理的な密度に応じた抽象単位になります。
160dpi(dots per inch)を基準にした単位で、1dpは160dpiの画面で1pixelになります。
dpとpixelの比率は画面密度(dpi)によって変化しますが、必ずしも正比例ではありません。

 - sp
Scale-independent Pixels(スケールに非依存のピクセル)の略です。
dpの単位と似ていますが、画面上のサイズはユーザのフォントサイズ設定に準じます。

### DPサイズについて
|名前|解像度(W * H)|dpi|dp|
|:---:|:---:|---:|---:|
|ldpi  |日本の端末では無い|120|0.75|
|mdpi  |1280px × 800px  |160|1   |
|hdpi  |480px × 800px   |240|1.5 |
|xhdpi |720px × 1280px  |320|2   |
|xxhdpi|1080px × 1920px |480|3   |
※ 解像度は端末によって異なるため、参考程度に

- xhdpi(720×1280)で作るパターン
カンバスサイズ(Photoshop)は横720px縦1280pxで始める
この解像度の場合、1dpは4px
Photoshop上では4px単位でマージンやブロックを作っていくとdipが整数になる
iOSみたいに8px単位で作れるのでよくiOSデザインをしている人には作りやすいかも
最新の端末(xxhdpi)対応には最終的に解像度を少し大きくする必要がある

 - xxhdpi(1080×1920)で作るパターン
カンバスサイズ(Photoshop)は横1080px縦1920pxで始める
この解像度の場合、1dpは6px
Photoshop上では6px単位でマージンやブロックを作っていくとdipが整数になる
最新の端末にも最初から対応できる

参考:http://keisuke.tsukayoshi.com/blog/1313
参考:http://b-risk.jp/blog/2016/02/android_design/