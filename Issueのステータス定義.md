# この記事について
ほしのなか政府広報サイトでは、GitHub ProjectsでIssueの管理を行っている。Projectsのステータスをどう遷移させていくかを記載する。
前提として、各Issueは次の項目を持つ。
1. 理由（不具合として何が起こっているか）
1. 詳細
1. 受け入れ条件
1. [優先度](https://github.com/Snak0201/fpb-wwwsite/wiki/%E5%84%AA%E5%85%88%E5%BA%A6%E3%81%AE%E4%BB%98%E3%81%91%E6%96%B9)
1. 実装方針
1. 見積もり
## New issue
- アイデア等をひとまず書きとめておき、徐々に詳細にしていく状態
- 3.まで記載が終わった段階で、開発するかどうかを判断する
  - 開発する場合、優先度をつけてBacklogに移動する
  - 開発しない場合、IssueをNot planned（グレーの斜線）にしてReleased/Closedに移動する
## Epic, Backlog
- 受け入れ条件が分かっているIssueに対して、実装方針を書くまでの状態
- 受け入れ条件がタスクのIssue2つ以上になる場合、Epicとして取り扱ってタスク単位で子Issueを切っていく
  - 親IssueはEpicに移動し、milestoneを作成する
  - Epic issueテンプレートを使って子Issueを切り、milestoneに入れる
  - Epicは子Issueが全てCloseした段階でReleased/Closedに移動する
- 5.まで記載が終わった段階でReady条件の確認を行い、見積もりを行ってReadyに移動する
### Ready条件
  - Issueの理由を読み、考慮のうえで各項目が記載されている
  - 実装方針に参考になるファイル・部分や外部記事などが記載されている
  - 既存実行の変更の際は、実装方針に変更するファイルが記載されている
## Ready
- Issueの6.まで記載が終わっていて、すぐに実装開始可能である状態
- 実装の前にIssueを最終確認する
  - Issueの内容に不十分な部分がある場合はBacklogに戻す
  - 開発しない場合、IssueをNot planned（グレーの斜線）にしてReleased/Closedに移動する
- 開発を始めた場合、In progressに移動する
## In progress
- Issueの実装中である状態
- 開発ブランチは原則下書きのプルリクエストを出し、Issueに紐づける
- テストを書き、CIを通して、Pull Requestに必要な記載をおこなったら、In reviewに移動する
  - Issueの受け入れ条件に対応した動作を確認し、該当の条件にチェックをつけ、Pull Requestに動作のチェックリストを作成する
## In review
- レビューを受けている状態
- Pull Requestの動作を確認し、確認できた動作にチェックをつける
- レビューで問題がない場合、プルリクエストをマージしてIssueをDoneに移動する
## Done
- mainにマージが行われ、リリース待ちの状態
- IssueはすでにCloseしている
- リリースが行われた段階で、Released/Closedに移動する
## Released/Closed
- リリースされた／Issueに対応しないことが決められた状態
  - Released: リリースが行われた段階
    - Epicは子Issueが全てClose/Not plannedになった段階
  - Closed: Not plannedになった段階
- Closedは理由のラベルを付ける
  - duplicate: 実装済みなどですでにある
  - invalid: 内容が間違えている
  - wontfix: これは実装しないと決めた