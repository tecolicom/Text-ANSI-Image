# kitty 方式: 画像を送る命令を本文に入れる (inline)

## 目的

今は画像のデータを最初に一度だけ /dev/tty に送る。端末が画像を捨てる
(herdr・Ghostty の容量の上限で古い画像が消される) と、alternate screen に
切り替える (less、画像は画面ごと) と、画像は二度と出ない。送る命令 (APC) を
本文に入れておけば、less が描くたびに届くので、どちらも解ける。
mdee の新しい機能として使う (ユーザーの案)。

## 決まったこと (ユーザー)

- 方式は 3 つ、全部作る:
  - file: 1 行目の先頭に、ファイルのパスで送る APC (t=f)。
    mdee の画像 (mermaid も) は実行後もファイルが残る前提でよい。
  - data: 1 行目の先頭に、データそのもの (PNG を base64、4096 ごとの APC)。
  - rows: 画像を行ごとに横に切り、各行の先頭にその行の切れ端だけを送る。
- mdee はページ単位で描き直すので、1 行目だけで足りる (file・data)。

## Claude の判断

- オプション `inline => 'file'|'data'|'rows'` (Text::ANSI::Image の new)。
  ansipic に `--inline`。未指定なら今までどおり (flush で送る)。
- inline のとき flush は何も送らない (queue に積まない)。
- file: PNG で縮小の要らないもの、および縮小の要る PNG も元ファイルのまま
  (端末が縮める)。JPEG・GIF は変換した一時ファイルが残らないので data にする。
- data: png() の PNG (縮小・変換済み) を base64 で。
- rows: pixels() (sips の TIFF か ImageMagick) で RGB/RGBA にし、行 r に画素の
  行 floor(r*H/R) .. floor((r+1)*H/R)-1 を f=24/32,o=z,s=W,v=h,c=COLS,r=1 で。
  各行が別の id、placeholder の行番号は 0。H < R のときも 1 画素行は持たせる。
  pixels() が作れなければ画像を出さない。
- id: rows で 1 画像に行数ぶん要るので、連番を 8 ビットから 16 ビットに広げる
  (pid の下位 7 ビット + 連番 16 ビット、最上位ビットを立てる)。全方式で同じ式。
- mdee 側 (別リポジトリ) は Text::ANSI::Image の後で: image_inline、
  less に LESSANSIOSCCHARS=']_*'、inline のときは resend を使わない。

## 目標外

- ssh 越しの file。kitty-rgb の raw (herdr で自動 RGB)。
