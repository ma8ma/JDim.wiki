#  GTK4対応の問題

2022年現在、ユーザーインターフェースの更新を行って将来のGTK4対応を目指しています。
いくつか気になる点があるので挙げます。

## 要約
- GTK4で使えなくなるUIがあるため見た目や使用感が変わってしまう
- GTKアプリの開発は特定のデスクトップ用に特化する流れが来そう
- GTKのC++バインディングGTKMMは将来性に不安がある
- GNOMEが進めるUIデザインはJDimに合わないかもしれない
- GTK3に留まると将来GTK3がサポート終了したときに死ぬ (2030年ころ？)

---

## 直接的な影響
GTK3からGTK4へバージョンアップで使えなくなる機能があります。

- 右クリックメニュー
- ツールバー
- 多段ポップアップ
- 他にも

代替手段はありますがルック・アンド・フィールや使用感は変わり現状と同じにはならないと予想してます。

## GTKを開発しているGNOMEの動きとUIの分派
GNOME公式はGNOMEアプリ向けライブラリとして[libadwaita]を開発してGTKとは別にGNOME固有のUIを開発しています。
他のデスクトップはまだGTK3ですが大なり小なりデスクトップ固有のUIを開発しています。
追加のUIライブラリを使うGTKアプリは特定のデスクトップに特化して属する感じになります。

有用なUIが個別のライブラリで提供されるとJDimがどのデスクトップに入るか選択を迫られるかもしれません。


## C++バインディングGTKMMの将来性
GNOMEはRust言語のGTKバインディングに[注目][gtk-rs]しているようでC++のGTKMMは将来に不安を感じます。
2022年6月の時点でDebian系ディストロにはGTKMM4のパッケージが入っていません。
C APIを使えば最近リリースされたディストロでもGTK4対応可能ですがGTKMMよりもっと修正が必要です。

また、libadwaitaをはじめそれぞれのデスクトップに向けたUIライブラリにC++バインディングができるか微妙です。

## GNOMEとJDim
GNOMEの方針とJDimの機能が合ってないと感じる部分があります。
- Client-Side Decoration(CSD)の導入など従来のUIを維持するJDimとデザイン性の違いがある
- 見た目のカスタマイズはアプリごとではなくデスクトップ全体の設定にまかせる
- flatpakなどディストロから独立したシステムを軸にアプリ開発するため古い環境でのビルドを考慮しない

## 主なGTK系デスクトップとUIライブラリの表
Desktop | GTK3 | GTK4
--- | --- | ---
GNOME | libhandy | libadwaita
Xfce | libxfce4ui | n/a
MATE | libmate-desktop | n/a
Cinnamon | libcinnamon-desktop | n/a

- https://gitlab.gnome.org/GNOME/libhandy
- https://gitlab.gnome.org/GNOME/libadwaita/
- https://gitlab.xfce.org/xfce/libxfce4ui
- https://github.com/mate-desktop/mate-desktop
- https://github.com/linuxmint/cinnamon-desktop

## GTK4対応の候補
リストの下にいくほど難しい作業になります。
このうちGNOME特化 vs デスクトップ中立どちらが容易か判断が難しいです。

- GTK4に対応せずGTK3を維持する。2030年前後に寿命が来るか？
- GNOME向けに特化していく
- デスクトップが提供するUIライブラリは利用せず中立を保つ
- Xfce、MATE、CinnamonなどGNOME以外のデスクトップがGTK4のUIライブラリを開発するのを待つ
- GTKに見切りをつけて他のGUIに移る

[libadwaita]: https://gitlab.gnome.org/GNOME/libadwaita/
[gtk-rs]: https://gtk-rs.org/

## GTK4対応のステップ
1. GTK3の廃止予定機能を置き換える ←今ここ
2. ディストロでGTKMM4の提供が始まらない場合はGTKMMの使用をやめてC APIに移行する
3. コードを改修してGTK4に対応しやすくなるよう準備する
4. 条件コンパイルまたはブランチを分けてGTK4を使うコードを追加する

--- 

## 所感
GNOMEの主張を受け入れてくとGNOME以外では使いづらいアプリケーションになるかもしれません。
C++バインディングが無くC言語のライブラリを使用する状況になると開発保守が難航する恐れがあります。

個人的には現状のUIを維持するために他のGUIツールキット(qt, wxwidgets, etc.)に乗り換えを想像します。
ただ、作業量が検討つかないのでメンテナーの傍らにやれるかは無理と思います。
