# GTKライブラリのライフサイクルについて予想

このページではGUIライブラリ"GTK"のライフサイクルについて予想をまとめる。
JDimは2021年1月時点でGTK3を利用している。

GTKライブラリの将来は今後のJDimメンテナンスに大きな影響がある。

## ライブラリのライフサイクル
公式がサポート終了したライブラリはバグ修正が行われなくなる。
ツールの更新にも対応しないためビルドが不能になることもある。

ライブラリによってはディストロがメンテナンスを行い維持するものもあるがそれも限界がありいずれはパッケージが削除される。
<!--
ユーザーに選択を委ねるディストロではビルド不能になるまで利用できる可能性がある。
-->

例: GUIライブラリ"Qt4"は[2015年12月][2]に公式サポートが終了し[2020年3月][3]にDebian sidからパッケージが削除された。

[2]: https://www.qt.io/blog/2014/11/27/qt-4-8-x-support-to-be-extended-for-another-year
[3]: https://wiki.debian.org/Qt4Removal


## GTK2
最新バージョンは2.24

開発は終わりメンテナンスが行われていたが公式からサポート終了が[アナウンス][1]されている。
> It does mean, however, that GTK 2 has reached the end of its life. We will do one final 2.x release in the coming
> days, and we encourage everybody to port their GTK 2 applications to GTK 3 or 4.

[1]: https://blog.gtk.org/2020/12/16/gtk-4-0/

### GTK2はいつまで使えるか
直ぐに利用できなくなることはないと考えられる。
Qt4と同じパターンならばDebianだと2025年頃まで([Debian trixie?][6])は最新リリースで使えるはず。

[6]: https://wiki.debian.org/DebianTrixie


## GTK3
最新バージョンは3.24

積極的な開発は終わったがメンテナンスは行われておりGTK4リリース後もサポートが続くと[アナウンス][1]されている。
> That does not mean GTK 3 is dead –we will continue to support and update it for the foreseeable future
> (the latest release, 3.24.24, quietly went out a few days ago).

### GTK3はいつまで使えるか
GTK2がサポート終了するため公式では3つ以上のバージョンをサポートしないと考えられる。
[2016年時点][4]の計画では2〜3年ごとにメジャーバージョンがリリースされることになっている。
> GTK+ will continue to publish major, minor and micro releases. New major versions will be released once new features
> have stabilised, which is expected to be roughly every 2-3 years.

GTK4リリースから3年後の2024年にGTK5がリリースされてGTK3がサポート終了するならば、2030年前後にDebian sidからGTK3が削除される可能性がある。

[4]: https://blog.gtk.org/2016/09/01/versioning-and-long-term-stability-promise-in-gtk/


## GTK4
最新バージョンは4.0

[2020年12月][1]に安定版としてリリースされた。
2021年1月時点ではまだディストロに普及が進んでいないので本格的な利用は2022年からと考えられる。

### GTK4はいつから使えるか
Debian bullseyeには[おそらくGTK4が入らない][5]ためDebianとUbuntu両方にそろうのは2023年になる。
また、bullseyeをサポートしている間(2026年頃まで)はJDim GTK3版を維持する必要がある。

[5]: https://tracker.debian.org/pkg/gtk4


## まとめ
- ライブラリの更新を何もしない場合は2030年くらいまではJDimをビルドできるはず
- 早期にバージョンを移行するとGTK4が利用できないディストロはサポートできなくなる
- 現状のサポート体制では2026年頃になるまでGTK4をフルに利用できない

## 参考文献

- <https://blog.gtk.org/2020/12/16/gtk-4-0/>
- <https://developer.gnome.org/gtk4/>
- <https://tracker.debian.org/pkg/gtk4>
- <https://rpms.remirepo.net/rpmphp/zoom.php?rpm=gtk4>