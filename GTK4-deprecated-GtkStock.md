# GTK4 GtkStockの廃止
**edit**: GtkStockは上流masterブランチから取り除かれた ([JDimproved/JDim#482](https://github.com/JDimproved/JDim/issues/482))

## はじめに
JDimは2020年10月時点でラベルやアイコンの設定に `GtkStock` を利用しています。
`GtkStock` はGTK4で廃止されるためラベルやアイコンの設定を変更する必要があります。

公式[GtkStock]のページより

> Since GTK+ 3.10, stock items are deprecated. You should instead set up whatever labels and/or icons you need using normal widget API, rather than relying on GTK+ providing ready-made combinations of these.

[GtkStock]: https://developer.gnome.org/gtk3/stable/gtk3-Stock-Items.html

## GtkStockとi18n(国際化)
`GtkStock` を使ったときに表示されるラベルのテキストはi18n対応しています。
そのため `GtkStock` をテキストに置き換えただけでは英語または日本語固定になってしまいます。

i18n対応を維持するにはgettext APIを使う必要があります。

- <https://developer.gnome.org/glib/2.62/glib-I18N.html>

## GtkStockから移行するための参考文献

GTK(GNOME)公式はボタンやメニュー項目にラベルを付ける場合アイコンの使用を控える方針を示しています。

- <https://developer.gnome.org/Buttons/#Icons_or_text_.3F>
- <https://developer.gnome.org/GMenu/#Icons>

Stack Overflow に `GtkStock` を置き換える方法について質問と回答があります。(Vala言語だが方法は同じ)

- <https://stackoverflow.com/questions/36805505/gtk-stock-is-deprecated-whats-the-alternative/36811163#36811163>

## GtkStockの移行案

方法 | 目標・動機
---  | ---
変更せず `GtkStock` を使う | GTK4には移行しない、または当分の間保留にする
`GtkStock` を置き換えるが従来の見た目を維持する | 公式の方針には従わずに見た目を維持する
`GtkStock` をアイコンまたはラベルに変更する | 公式の方針に倣って見た目を変更する

## GtkButtonの更新案 比較 スクリーンショット
KDE + GTK 3.24 環境で撮影

![gtkstock-label-icon](https://user-images.githubusercontent.com/15698961/94992078-5dc64000-05c2-11eb-9563-b2a048a014a3.png)
