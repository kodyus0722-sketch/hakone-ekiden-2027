# 箱根駅伝2027 観戦ノート

第103回箱根駅伝（2027年1月2日・3日）の観戦用Webアプリです。非公式で、大会主催者とは関係ありません。

- 全21チームの区間エントリーと補欠
- 区間記録、前回成績、注目選手
- 当日変更と区間結果（確定分）

## 動かし方

ビルドは不要です。`index.html` と `live.json` を同じ場所に置いて配信します。

```sh
python3 -m http.server 8000
```

## 公開のしかた（GitHub Pages）

1. Settings → General → Danger Zone で公開リポジトリに変更
2. Settings → Pages で Source を「Deploy from a branch」、Branch を `main` / `(root)` にして保存

## 結果の更新

`live.json` を書き換えてpushします。開いている画面は1分ごとに読み直します。

| キー | 内容 |
| --- | --- |
| `status` | `phase`, `headline`, `asOf`, `notes` |
| `changes.items` | `{"team":"waseda","leg":3,"in":"選手名"}` |
| `leg1`〜`leg10` | `{"rows":[{"team","name","time","rank","total","pos"}]}` |

チームのIDは `index.html` の `RAW` を見てください。

確定した走者と記録は[大会公式サイト](https://www.hakone-ekiden.jp/)で確認してください。
