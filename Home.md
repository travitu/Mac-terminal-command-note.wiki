# よく使うやつ

|コマンド|説明|
|:--|:--|
|$ ls|今いるディレクトリ内のファイルをすべて表示させる|
|$ pwd|今いるディレクトリの場所を表示する|
|$ cd|ホームディレクトリに移動する。ちなみに、ホームディレクトリは~で表す。|
|$ cd 移動先のディレクトリ|指定したディレクトリに移動する|
|$ cd ..|1つ親のディレクトリに移動する|
|$ mkdir ディレクトリ名|ディレクトリを作成する|
|$ mv 移動させるファイル 移動先のディレクトリ|ファイルを移動する|
|$ mv 変更元ファイル 変更後ファイル|ファイル名を変更する|
|$ mv 移動元ディレクトリ名 移動先ディレクトリ名|ディレクトリを移動させる|
|$ cp コピーしたいファイル 新しいファイル名|ファイルをコピーする|
|$ cp -r コピーしたいディレクトリ 新しいディレクトリ名|ディレクトリをコピーする|
|$ cat ファイル名|ファイルの中身を表示する|
|$ rm 削除したいファイル|ファイルを削除する|
|$ rm -r 削除したいディレクトリ|ディレクトリを削除する|
|$ php -v|インストールされているPHPのバージョンを確認する|
|$ httpd -v|インストールされているapacheのバージョンを確認する|
|$ java -version|インストールされているJavaのバージョンを確認する|
|$ touch ファイル名|空のファイルを作成する|
|$ vim ファイル名|CUIでファイルを編集する|
|$ find ディレクトリ -name ‘ファイル名’|例）$ find htdocs/ -name ‘*.html’ -print|
|$ zip -ry hoge.zip * -x * .DS_Store|カレントディレクトリをzipにする & シンボリックリンクを維持する|
|$ zip —delete hoge.zip “*.DS_Store”|zipファイルから.DS_Storeを削除する|
|$ zip —delete hoge.zip “*__MACOSX”|zipファイルから__MACOSXを削除する|
|$ defaults write com.apple.finder AppleShowAllFiles TRUE|Macの隠しファイルやフォルダを表示する|
|$ defaults delete com.apple.finder AppleShowAllFiles|Macの隠しファイルやフォルダを表示する設定を元に戻す|
|$ killall Finder|Finderを再起動する|
