# エンティティ対応表 — Nature Remo / SwitchBot → このテンプレート

テンプレート内のエンティティIDを、自宅の実エンティティIDに置換するための対応表です。
エディタの一括置換(`Ctrl+H`)で `dashboards/mobile.yaml` を書き換えてください。

## 置換一覧

| テンプレ内のID | 役割 | 実体の例(Nature Remo) | 実体の例(SwitchBot) |
|---|---|---|---|
| `light.living_main` | リビング主照明 | Remo経由IR照明: `light.living_light`(hass-nature-remo) | スマート電球: `light.switchbot_bulb_xxxx` |
| `light.living_floor` | フロアランプ | 同上 | プラグミニ経由: `switch.switchbot_plug_xxxx`(※switchをlight化は下記) |
| `climate.living_aircon` | リビングエアコン | `climate.living_ac`(Remo IRエアコンは climate になる) | ハブ2のIR: `climate.switchbot_hub2_ac` |
| `climate.bedroom_aircon` | 寝室エアコン | 同上 | 同上 |
| `cover.living_curtain` | カーテン | — | カーテン: `cover.switchbot_curtain_xxxx` |
| `lock.entrance` | 玄関ロック | — | ロック: `lock.switchbot_lock_xxxx` |
| `switch.living_tv` | テレビ電源 | Remo IR: `remote.living_remo` + ボタン or `switch.tv` | ボット(物理ボタン押し): `switch.switchbot_bot_xxxx` |
| `sensor.living_temperature` | リビング温度 | Remo内蔵温度計: `sensor.living_remo_temperature` | 温湿度計: `sensor.switchbot_meter_temperature` |
| `sensor.living_humidity` | リビング湿度 | Remo内蔵湿度計 | 同上 humidity |
| `sensor.bedroom_temperature` | 寝室温度 | 同上 | 同上 |
| `binary_sensor.entrance_door` | 玄関ドア開閉 | — | 開閉センサー: `binary_sensor.switchbot_contact_xxxx` |
| `binary_sensor.living_motion` | リビング人感 | Remo人感: `binary_sensor.living_remo_motion` | 人感: `binary_sensor.switchbot_motion_xxxx` |
| `sensor.home_power` | 家全体の消費電力 | **Remo E lite**: `sensor.smart_meter_power` | プラグミニ単位: `sensor.switchbot_plug_power` |
| `weather.forecast_home` | 天気 | HA初期設定で自動で入るMet.noのデフォルトID(そのままで動く家が多い) | 同左 |
| `person.owner` | 在宅判定 | HAコンパニオンアプリの `person.<名前>` | 同左 |
| `script.all_off` | 全消しスクリプト | docs/setup-jp.md のサンプルを登録 | 同左 |

## 統合の入れ方(要点)

### Nature Remo
公式のHA統合はなく、選択肢は2つ:
1. **hass-nature-remo**(カスタム統合、HACSカスタムリポジトリ追加): https://github.com/yutoyazaki/hass-nature-remo — エアコンが `climate`、テレビ等は `remote`/`switch` になる
2. **Homebridge/Matter経由**: Remoの新しめの機種はMatter対応が進んでいるため、Matter統合で直接入る場合がある(機種依存)

### SwitchBot
1. **公式BLE統合**(推奨・ローカル): HAの「統合を追加」→ SwitchBot。Bluetoothアダプタ(またはESPHome Bluetooth Proxy)が必要
2. **SwitchBot Cloud統合**: トークン+シークレットで入る。ハブ経由のIR家電もエンティティ化される

### switchをlightとして扱う(プラグ経由の照明)
```yaml
# configuration.yaml
light:
  - platform: switch
    name: フロアランプ
    entity_id: switch.switchbot_plug_xxxx
```

## つまずきポイント

- Remo IRエアコンは「Remoアプリ側で温度設定済み」でないとHAから温度操作できないことがある
- SwitchBot BLEは距離に弱い。2部屋以上ならESPHome Bluetooth Proxy(M5Stack ATOM等、1台2,000円弱)を推奨
- エンティティIDは HA の「設定 → デバイスとサービス → エンティティ」で確認できる
