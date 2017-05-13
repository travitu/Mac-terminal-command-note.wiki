# よく使うやつ

|コマンド名|説明|
|:--|:--|
|$ ls|今いるディレクトリ内のファイルをすべて表示させる|
|||
|||
|||
|||
|||
|||

#### 今いるディレクトリ内のファイルをすべて表示させる
`$ ls`

#### 今いるディレクトリの場所を表示する
`$ pwd`  

#### ホームディレクトリに移動する。ちなみに、ホームディレクトリは~で表す。
`$ cd`  

#### 指定したディレクトリに移動する
`$ cd 移動先のディレクトリ`  

#### 1つ親のディレクトリに移動する
`$ cd ..`  

#### ディレクトリを作成する
`$ mkdir ディレクトリ名`  

#### ファイルを移動する
`$ mv 移動させるファイル 移動先のディレクトリ`  

#### ファイル名を変更する
`$ mv 変更元ファイル 変更後ファイル`  

#### ディレクトリを移動させる
`$ mv 移動元ディレクトリ名 移動先ディレクトリ名`  

#### ファイルをコピーする
`$ cp コピーしたいファイル 新しいファイル名`  

#### ディレクトリをコピーする
`$ cp -r コピーしたいディレクトリ 新しいディレクトリ名`  

#### ファイルの中身を表示する
`$ cat ファイル名`  

#### ファイルを削除する
`$ rm 削除したいファイル`  

#### ディレクトリを削除する
`$ rm -r 削除したいディレクトリ`  

#### インストールされているPHPのバージョンを確認する
`$ php -v`  

#### インストールされているapacheのバージョンを確認する
`$ httpd -v`  

#### インストールされているJavaのバージョンを確認する
`$ java -version`  

#### 空のファイルを作成する
`$ touch ファイル名`  

#### CUIでファイルを編集する
`$ vim ファイル名`  

#### 例）$ find htdocs/ -name ‘*.html’ -print
`$ find ディレクトリ -name ‘ファイル名’`  

#### カレントディレクトリをzipにする & シンボリックリンクを維持する
`$ zip -ry hoge.zip * -x * .DS_Store`  

#### zipファイルから.DS_Storeを削除する
`$ zip —delete hoge.zip “*.DS_Store”`  

#### zipファイルから__MACOSXを削除する
`$ zip —delete hoge.zip “*__MACOSX”`  

# Tips of Finder

### show all files
`$ defaults write com.apple.finder AppleShowAllFiles -boolean true`

### reboot Finder

`$ killall Finder`

### restore show all files

`$ defaults delete com.apple.finder AppleShowAllFiles`