`es-toolkit` ライブラリへの貢献にようこそ！

`lodash`からの移行を容易にするために、[`es-toolkit/compat`](https://es-toolkit.slash.page/compatibility.html)互換レイヤーを作成しています。この互換レイヤーは、`lodash`と完全に同じ動作をするライブラリを作ることを目指しています。どのように貢献できるかをご説明します。

## 1. 実装する関数を選んでください
[このGitHub Issue](https://github.com/toss/es-toolkit/issues/91)で、まだ担当者がいない関数を探してください。サブイシューの領域で、まだ実装が必要な関数を見つけることができます。
<img width="803" alt="find-a-function" src="https://github.com/user-attachments/assets/e0e3e7bb-7720-4b4e-a245-c9a364f8fa36" />

## 2. 関数の動作を理解してください
すぐに実装に入る前に、各関数がどのように動作するかを明確に理解する必要があります。以下の資料を参考にしてください：
- [Lodashのドキュメント](https://lodash.com/docs/4.17.15)
- [@types/lodashの型定義](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/lodash)
- [Lodash `v5-wip` ブランチのテストコード](https://github.com/lodash/lodash/tree/v5-wip)

Lodash `v5-wip` ブランチのテストコードは、`{関数名}.test.js`という名前で書かれています。関数の動作を理解するのに大いに役立ちます。
<img width="831" alt="read-test" src="https://github.com/user-attachments/assets/6428cc4e-419f-40cc-98fe-4262f4dc5d38" />

## 3. 関数を実装し、テストコードを作成してください
[compatディレクトリ](https://github.com/toss/es-toolkit/tree/main/src/compat)に関数の実装を追加してください。
関数がLodashと完全に同じ動作をすることを検証するために、[Lodash `v5-wip` ブランチ](https://github.com/lodash/lodash/tree/v5-wip)のテストコードをそのままコピー＆ペーストしてください。

### 実装チェックリスト
- あなたの関数のシグネチャは@types/lodashの型と一致していますか？
- 同一の動作を検証するためにLodashからテストコードをコピーしましたか？

## 4. JSDocコメントを追加してください
新しく実装された関数の動作を説明する明確なJSDocコメントを追加してください。以下のようなプロンプトでAIに質問すると、草案を作成してくれるでしょう：
```
Add JSDoc comments to each function declaration, including helpful examples in each one. Print the code in markdown.
{Your code here}
```

## 5. ドキュメントを生成してください
複数の言語でのドキュメントファイルが必要です。コードを`./src/array/test.ts`に作成した場合、以下の場所にドキュメントファイルを生成してください：
- 英語：`./docs/reference/array/test.md`
- 日本語：`./docs/ja/reference/array/test.md`
- 中国語（簡体字）：`./docs/zh_hans/reference/array/test.md`
- 韓国語：`./docs/ko/reference/array/test.md`

### ドキュメント生成ツールを使用する
より簡単にドキュメントを生成するための自動スクリプトがあります。まず、[Deno](https://deno.com)がなければインストールしてください：
```sh
curl -fsSL https://deno.land/install.sh | sh
```

次のコードを使用してドキュメント生成ツールを実行してください：
```sh
# リポジトリのルートで実行してください
deno run -A ./.scripts/docs/generate-docs.mts
```

### ドキュメントを翻訳する
ライブラリは世界中で使用されているため、ドキュメントの翻訳が重要です。OpenAI APIキーをお持ちであれば、次のコマンドを実行して翻訳を自動化することもできます：
```sh
OPENAI_API_KEY=your_key_here deno run -A ./.scripts/docs/generate-docs.mts
```