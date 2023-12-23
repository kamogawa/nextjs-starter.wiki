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

### Nextjsインストール
プロジェクトを作成するディレクトリで下記のコマンドを実行します。
```
npx create-next-app@latest .

✔ Would you like to use TypeScript? … Yes
✔ Would you like to use ESLint? … Yes
✔ Would you like to use Tailwind CSS? … No
✔ Would you like to use `src/` directory? … Yes
✔ Would you like to use App Router? (recommended) … No
✔ Would you like to customize the default import alias (@/*)? … Yes
✔ What import alias would you like configured? … @/*
```
実行後、設定について何点聞かれますが、自分は上記で設定しました
必要に応じて設定してください

```
 npm run dev 
```
インストールが完了したら、プロジェクトを起動してみます。` ✓ Ready in *.*s`が表示されたら、ブラウザーから[http://localhost:3000](http://localhost:3000)にサクセスして、サンプルページが表示されることが確認できます。



