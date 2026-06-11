# 導入手順(日本語)

所要時間: 30分前後。前提: Home Assistant 2024.3以降が起動済み(OS / Container / Supervisedいずれも可)。

## 1. HACS を入れる

1. https://hacs.xyz/docs/use/download/download/ の手順どおりにHACSを導入(Container版は `wget -O - https://get.hacs.xyz | bash -` をconfigディレクトリで実行 → HA再起動)
2. HAの「設定 → デバイスとサービス → 統合を追加」→ HACS → GitHubアカウントで認証

## 2. Mushroom Cards を入れる

1. HACS → 「Mushroom」で検索 → ダウンロード
2. 求められたらブラウザをリロード(リソースは自動登録される)

## 3. ダッシュボードを適用する

1. 「設定 → ダッシュボード → ダッシュボードを追加」→ 名前: `わが家`、URL: `lovelace-mobile`
2. 作成したダッシュボードを開き、右上「︙ → 生YAML設定エディター」
3. `dashboards/mobile.yaml` の中身を全文貼り付けて保存

> URLを `lovelace-mobile` 以外にした場合は、YAML内の `navigation_path: /lovelace-mobile/...` を自分のURLに置換してください。

## 4. エンティティIDを置換する

`docs/entity-mapping.md` の対応表に従い、テンプレ内のIDを自宅の実IDに一括置換します。

## 5. 「全部消す」スクリプトを登録する

```yaml
# 設定 → オートメーションとシーン → スクリプト → 新規(YAMLモード)
alias: 全部消す
sequence:
  - action: light.turn_off
    target:
      entity_id: all
  - action: switch.turn_off
    target:
      entity_id: switch.living_tv
mode: single
icon: mdi:power
```

登録後のエンティティIDが `script.all_off` になるよう、「エンティティID」欄を確認してください。

## 6. スマホに表示する

HAコンパニオンアプリ(iOS/Android)でこのダッシュボードを開き、
「設定 → コンパニオンアプリ → 一般 → デフォルトダッシュボード」を `わが家` にすると常時このUIになります。

## うまくいかないとき

| 症状 | 原因と対処 |
|---|---|
| 赤い「カスタム要素が見つかりません: mushroom-xxx」 | Mushroom未導入 or ブラウザキャッシュ。HACS導入確認後、強制リロード(Ctrl+Shift+R) |
| カードが「エンティティが利用できません」 | 置換漏れ。entity-mapping.md の表を再確認 |
| 天気カードが空 | `weather.home` を実際の天気エンティティ(例: `weather.forecast_home`)に置換 |
