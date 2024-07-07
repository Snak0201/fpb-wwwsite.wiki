GitHub Projectsにおける各issueの優先度（Priority）の付け方を記載する。
## 優先度をつける時期
[Issueのステータス定義](https://github.com/Snak0201/fpb-wwwsite/wiki/Issue%E3%81%AE%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E5%AE%9A%E7%BE%A9)において、New issueからBacklogへ移行する前に優先度を付与する。**Backlogに優先度がないissueを置くことはできない**。
## enhancement優先度
- P1
  - P2のタスクをブロックしているもの
  - P2のタスクより優先すべきもの
- P2
  - 必要なもの（通常）
- P3
  - あると良いもの
## bug優先度
- P0
  - あらゆるユーザーがサイトに接続できないもの
  - 解決しなければ他の開発が行えないもの
- P1
  - 必要機能について、特定条件下で動かないもの
- P2
  - その他のもの

※特に軽微なものはenhancementで対応する
## 対応の優先度
P0 >> P1 > P2 >= P3