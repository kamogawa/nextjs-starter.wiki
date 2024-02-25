※本記事はMacで環境構築することを前提に作成しました。

### 1. Nodejsインストール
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

### 2. Nextjsインストール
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

### 3. ESlint
ESlintはjavasciprtの構文エラーをチェックしてくれるツールです。
構文エラー以外にも、コーディングスタイルもチェックしてくれるので、チームでプロジェクトを進む場合役立ちます。
```
npm install --save-dev @typescript-eslint/eslint-plugin @typescript-eslint/parser 
```
軽く説明すると

@typescript-eslint/eslint-plugin : typescriptにlintルールを適用するプラグイン

@typescript-eslint/parser : eslintがtypescriptをlintできるようtypescript estree?を活用する ← コードを直してくれるそう

```
{
  "settings": {
    "react": {
      "version": "detect"
    }
  },
  "extends": [
    "next/core-web-vitals",
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:@typescript-eslint/recommended-requiring-type-checking",
    "prettier"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true
    },
    "ecmaVersion": 12,
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["react", "@typescript-eslint", "prettier", "simple-import-sort"],
  "rules": {
    "react/react-in-jsx-scope": "off", // import React from 'react' を記載しなくもよい
    "@typescript-eslint/no-unused-vars": "error", // 変数を宣言して使わない場合エラー
    "@typescript-eslint/no-explicit-any": "error" // any を使うとエラー
  }
}
```
Lintルールはプロジェクトに必要なルールで設定してください。

プロジェクトの中に「.vscode/settings.json」を設定するか、VScodeのSettingファイルを修正して保存時、自動的に修正されるようにすることができます。

### 4. Husky

Huskyを使うことで、git hookを利用して、設定したイベント（push, commitなど）でスクリプトを実行することができます。
チームメンバー全員同じHookを共有することで、コードの品質向上と事前にエラーチェックを行うことができます。

パッケージインストール
```
npm install husky --save-dev
npx husky install
```

事前にインストールするようにpackage.jsonに追加
```
  "scripts": {
    "postinstall": "husky install"
  },
```

hookを設定するコマンドを実行します。
```
※ 例）pushをする前に'npm test'を実行するhookを設定
npx husky add .husky/pre-push "npm test"
```

### 5. env-cmd
env-cmdはNodejsで環境変数を管理するライブラリです。
このライブラリを使って簡単に環境別の環境変数を設定することができます。

インストール
```
npm install env-cmd
```
「.env.環境名」などで環境変数ファイルを作成してKey=valueで環境変数を記載します。

```
※.env.dev
NEXT_PUBLIC_YOUR_KEY=dev
```

package.jsonにbuildやlocal起動時環境変数を呼び出すように修正します。
```
  "scripts": {
    "dev": "env-cmd -f .env.dev next dev",
    "build:dev": "env-cmd -f .env.dev next build",
  },
```

### 6. msw
msw(Mock Service Worker)は実際のリクエストをインジェクションして、予め設定してレスポンスを返すことでクライアント側でAPIをMockすることができます。
mswを使うことでテスト環境以外にも開発時BEがなくてもデバッグできるようになります.
```
npm install -D msw
```

サービスワーカーを追加
```
npx msw init public/ --save
```

handler追加
ハンドラーはモックAPIのエンドポイントに対するリクエストを処理するための関数です。
下記の公式文書や本リポジトリの実装を参考に作成してください。
https://mswjs.io/docs/network-behavior/rest#request-handler

ブラウザのインスタンスファイルを作成「./mocks/browser」
```
import { setupWorker } from "msw/browser";
import { handlers } from "./api/handlers";

export const worker = setupWorker(...handlers);
```

_app.tsxでモックを起動
package.jsonでmockで起動するscriptを追加します。（環境変数名は任意でOK）
_app.tsxでmockインスタンスが呼び出されるように下記を追記します。
```
if (process.env.環境変数名 === 'enabled') {
  require('../mocks')
}
```




