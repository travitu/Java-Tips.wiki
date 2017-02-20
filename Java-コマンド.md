## Javaのバージョン確認

`$ java -version`

## Javaのフルパス確認
`$ which java`  
> このコマンド実行後に表示される /usr/bin/java はシンボリックリンク。
> シンボリックリンクとは、ファイルや、ディレクトリを参照するファイルの事で、windowsのショートカットのようなもの。

## シンボリックリンクの実際のリンクを確認

`$ ls -l /usr/bin/java`

## Macにインストールされているjavaの一覧を取得

`$ ls -l /Library/Java/JavaVirtualMachines/`  
~~`$ ls -l /System/Library/Frameworks/JavaVM.framework/Versions`~~

## Macで現在利用しているjavaを確認

`$ /System/Library/Frameworks/JavaVM.framework/Versions/Current/Commands/java_home`

java_homeコマンドは引数にバージョンを指定することで、そのバージョンのインストール状況を確認できる　　　

`$ /System/Library/Frameworks/JavaVM.framework/Versions/Current/Commands/java_home -v "1.8"`



