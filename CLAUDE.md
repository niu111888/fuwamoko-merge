# fuwamoko-merge — ふわもこゲーム集

HTML・CSS・JavaScript だけの1ファイル完結ゲーム集（ビルドも外部ライブラリもなし）。GitHub Pages（`niu111888/fuwamoko-merge` の main 直下）で配信。ゲーム一覧と手順は @README.md、タイピングゲームの仕様は TYPING.md。

## ルール

- 1ゲーム = 1つの `〇〇.html`。外部ライブラリやビルド工程を足さない。新しいゲームを作ったら `index.html` のメニューにも追加する
- main に push すると数十秒で公開URLに反映される。push は所有者の確認を取ってから
- push 先は `origin`（niu111888）。`old-gennri` リモートは push 権限がないので使わない
- README の手順にある `git add -A` は人向け。Claude はファイルを明示して add する
- プレビューは `.claude/launch.json`（ポート 8141）
