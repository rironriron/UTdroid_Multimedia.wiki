# マルチメディア
* このサンプルコードでは、アプリ内で音声ファイルや動画ファイルを扱う方法を紹介する
* 音声については自前でUIを用意する必要があるが、動画に関してはVideoViewに任せれば良い
    * このサンプルで使用している音声・動画素材は、[NHKクリエイティブ・ライブラリー](http://www1.nhk.or.jp/creative/)から提供を受けたものである

#### 確認すべきファイル
* manifests/AndroidManifest.xml
    * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_multimedia/MainActivity.java
    * ロジック
* res/layout/activity_main.xml
    * 画面レイアウト
* raw/aurora.mp4
    * 動画ファイル
* raw/beethoven.mp4
    * 音声ファイル


## プロジェクト内のファイル名の制約
* Android Studioでは規制緩和されているようだが、Eclipse環境との互換性を考えると、以下のルールに従うべき

#### ファイル名に使って良いのは…
* 半角英字（小文字）
* 半角数字
* _（アンダーバー）
* .（ドット）

#### 先頭にして良いのは…
* 半角英字（小文字）

## Androidで再生可能なファイル形式
* 音声・動画はコーデックに依存するので注意
* 詳細は[Android Developers](http://developer.android.com/intl/ja/guide/appendix/media-formats.html)を参照

#### 音声
* MP3（基本）
* MPEG-4
* WAVE
* MIDI
* 3GPP
* AAC

#### 動画
* MPEG-4（基本）
* 3GPP
* WebM

#### 画像
* PNG（基本）
* JPEG
* BMP
* GIF
* WebP

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)