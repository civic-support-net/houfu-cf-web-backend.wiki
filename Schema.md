すべての`id`をFirestoreのドキュメントIDとする。

# managers

コミュニティ管理者（個人）。

LINEアカウントのフォローからレコードが作成/更新される。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | mXXXX | 管理者ID。`m{ランダム文字列}`で決定。 |
| lineId | string | U06ff368f15aee841221e41c4ece767a９ | LINEID |
| name | string | 松浦 | 氏名 |
| status | string | 投稿削除中 | ステータス |
| enable | boolean | true | 利用可否。followして名前登録完了でtrue, unfollow時はfalse |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 | 作成日付 |

# messages

メッセージ。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | 230610-112233 | メッセージID。タイムスタンプ。 |
| managerId | string | mXXXX | 管理者ID。 |
| position | string | 受給 | 受給 or 支給 |
| status | string | 画像処理確認 | 各種ステータス |
| imageUrl | string | "https://...../messages/YYmmdd-HHMMSS.png" | 画像URL（ファイル名は投稿ID） |
| isWorkInProgress | boolean | true | 編集中フラグ |
| createdAt | timestamp | 2023年3月26日　8:48:00 UTC+9 | 作成日付 |
| approvedAt | timestamp | 2023年3月29日　15:30:00 UTC+9 | 承認日付 |
| canceledAt | timestamp | 2023年3月29日　15:30:00 UTC+9 | キャンセル日付 |
| publishedAt | timestamp | 2023年3月28日　15:20:00 UTC+9 | 公開日付 |
