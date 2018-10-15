## 手順

### 初期設定
初めてマージ作業をする場合は以下のコマンドを実行して下さい。
```
$ git remote add scratch https://github.com/LLK/scratch-gui.git
```
以下のコマンドで、設定を確認することができます。
```
$ git remote -v
scratch	https://github.com/LLK/scratch-gui.git (fetch)
scratch	https://github.com/LLK/scratch-gui.git (push)
```
### マージ方法
```
$ git pull scratch develop
```
ここで、コンフリクトが発生すれば解消します。

（任意）コンフリクトを解消した後、以下のコマンドでSmalruby3を起動します。
```
$ npm install
$ npm run start
```
（任意）プログラムが正常に動作していることを確認した後、テストを実行します。
```
$ npm run test
```
以上でマージ作業は完了です。

## レビュー観点

smalrubyで検索。
smalrubyにマッチしたのが削除されたコードであれば、マージミスの可能性あり。

メニューバーに意見を送るのボタンが復活する可能性あり。

スプライトのリストにCatとCat-Flyが復活する可能性あり。

## マージの注意点

これまでミスったもの

- src/components/menu-bar/menu-bar.jsx
   - ｀{'scratch-cat'}｀ がもとにもどたった