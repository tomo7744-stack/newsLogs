# newsLogs

毎日のニュースまとめを蓄積するリポジトリ。表示はアーティファクト側で行う。

## 置き場所

`YYYY/MM/YYYY-MM-DD.json`（1日1ファイル）

## 形式

```json
{
  "date": "2026-12-21",
  "edition": "evening",
  "collected_at": "2026-12-21T23:30:00+09:00",
  "items": [
    {
      "id": "2026-12-21-01",
      "category": "国内 | 海外 | 経済 | テクノロジー | AI",
      "title": "見出し（自分の言葉で）",
      "summary": "要約（自分の言葉で。元記事の本文は保存しない）",
      "importance": 1,
      "pick": false,
      "sources": [{ "name": "媒体名", "url": "https://..." }]
    }
  ]
}
```

- `importance`: 1〜3（3が最重要）
- `pick`: 「今日の気になる1本」なら true（1日1件）
- 朝の分を追加するときは `edition` を `morning` にした別ファイル `YYYY-MM-DD-morning.json` にする
