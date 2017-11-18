## ダウンロード
## インストール
## Eclipseの日本語化
[Pleiades プラグイン・ダウンロード](http://mergedoc.osdn.jp/) より環境に応じて必要なファイルをダウンロードする。
<img width="767" alt="ecipse_jpn_download" src="https://user-images.githubusercontent.com/25605159/32978544-bc25fe32-cc87-11e7-8cd5-c783239ff2af.PNG">

ダウンロードしたファイルを展開する
<img width="485" alt="default" src="https://user-images.githubusercontent.com/25605159/32978599-c4bf85f8-cc88-11e7-986c-29b75ae18cc8.PNG">

上記、Pleiadesのフォルダ内のpluginsとfeaturesの中身を、
Eclipseをインストールしたフォルダのpluginsとfeaturesにそれぞれコピーする。
**\pleiades-win\readme\readme_pleiades.txt　にREADMEがあります。**
***

<img width="533" alt="default" src="https://user-images.githubusercontent.com/25605159/32978617-1f593ce8-cc89-11e7-834c-af00b457d62f.PNG">

Eclipseのeclipse.iniファイルをテキストエディタで開き、最下行に以下の行を追加する。
```
-Xverify:none
-javaagent:plugins/jp.sourceforge.mergedoc.pleiades/pleiades.jar
```

Eclipseを起動し日本語化されている事を確認する。

