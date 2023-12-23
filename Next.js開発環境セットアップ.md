※本記事はMacで環境構築することを前提に作成しました。

### Nodejsインストール
Homebrew とは macOS用のパッケージマネージャーで、プログラムのインストールやアンインストールを簡単に行うことができます。
nodejsのホームページからダウンロードしてインストールすることもできますが、nodebrewと言うnodejsのバージョン管理プログラムを使うと、開発に合わせて簡単にバージョン変更ができますので、こちらを使うことをお勧めします。

・　Homebrewインストール
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

・　nodebrewインストール
```
brew install nodebrew
nodebrew setup
export PATH=$HOME/.nodebrew/current/bin:$PATH
source ~/.zshrc
```
上記のコマンドを実行後`nodebrew ls `でバージョンが表示されるか確認します。

```
nodebrew install-binary <使いたいバージョン>
ex) nodebrew install-binary v18.16.0
```
インストール可能なバージョンは`nodebrew ls-remote`で確認できます。
```
nodebrew use <使いたいバージョン>
nodebrew use v18.16.0
```
バージョンをダウンロードして`nodebrew use`で切り替えることができます。
