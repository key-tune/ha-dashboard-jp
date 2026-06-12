# 和ホームUI — 日本の家のための Home Assistant ダッシュボード

Nature Remo / SwitchBot が動いている「日本の家」を前提に設計した、スマホ向け Home Assistant ダッシュボードテンプレートです。コピペと置換だけで動くことを目標にしています。

| ホーム | リビング | ダークテーマ(有償版) |
|---|---|---|
| ![ホーム](docs/images/home.png) | ![リビング](docs/images/living.png) | ![ダーク](docs/images/home-dark.png) |

## 特徴

- **日本のデバイス前提**: Nature Remo(エアコン/テレビ/照明のIR)、SwitchBot(ボット/カーテン/ロック/温湿度計)のエンティティ命名を前提にした対応表つき
- **スマホ最適化**: 片手操作前提の5画面構成(ホーム / リビング / 空調 / セキュリティ / エネルギー)
- **モダンなUI**: HA標準の Sections ビュー + [Mushroom Cards](https://github.com/piitaya/lovelace-mushroom)
- **日本語ドキュメント**: 導入手順・エンティティ対応表・つまずきポイント込み

## 構成

```
dashboards/
  mobile.yaml          # スマホ用ダッシュボード(5ビュー)
docs/
  setup-jp.md          # 導入手順(HACS / Mushroom / テンプレ適用)
  entity-mapping.md    # Nature Remo / SwitchBot エンティティ対応表
demo/
  configuration.yaml   # 実機なしでUIを確認できるデモ用エンティティ定義
```

## 必要なもの

- Home Assistant 2024.3 以降(Sections ビュー対応)
- [HACS](https://hacs.xyz/) + Mushroom Cards
- Nature Remo / SwitchBot のHA統合(詳細は `docs/entity-mapping.md`)

## 解説記事

導入の背景と全体手順はZennの記事にまとめています:
[Nature Remo × Home Assistantで「脱クラウド頼みのスマートホーム」を作る(2026年版)](https://zenn.dev/keytune/articles/ha-dashboard-jp-2026)

## クイックスタート

1. `docs/setup-jp.md` の手順で HACS と Mushroom を導入
2. `dashboards/mobile.yaml` を新規ダッシュボード(YAMLモード)として貼り付け
3. `docs/entity-mapping.md` の表に従い、エンティティIDを自宅のものに置換

## 有償完全版もあります

タブレット/壁掛けパネル用レイアウト、和風ダークテーマ、日本の生活動線前提の自動化レシピ10本、PDF手順書、1年間の無償アップデートが付く完全版キット(¥3,500)をBOOTHで販売しています。

![壁掛けパネル(有償版)](docs/images/tablet-paid.png)

**→ [完全版キットをBOOTHで見る(¥3,500)](https://wahome-ui.booth.pm/items/8503340)**

## ライセンス

MIT License(このリポジトリの無料版)。
