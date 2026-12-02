# SoloRide Trainer サポート

Zwift 等の月額サブスクリプションに頼らず、ソロトレーニングに特化した個人向けサイクリングトレーニング iOS / iPadOS（iPhone / iPad 対応）アプリ **SoloRide Trainer** の公開サポート・プライバシーポリシー・フィードバック窓口です。

- サポート・使い方: https://yoshi2perth.github.io/solo-ride-trainer-support/support.html
- プライバシーポリシー: https://yoshi2perth.github.io/solo-ride-trainer-support/privacy.html
- 不具合報告・フィードバック（ログイン不要）: https://docs.google.com/forms/d/e/1FAIpQLScef2aOcB_rFon2oj3RnEavyCDE18XQZjhD25uWah6xYIdPhA/viewform

---

## JSON ファイルからワークアウトを読み込む方法

外部で作成した `.json` ファイルを取り込んで、新しいカスタムワークアウトとして一覧へ追加できます（1ファイルにつき **1ワークアウトのオブジェクト** または **複数ワークアウトの配列** に対応）。

1. **「ファイル」アプリ等から共有して開く**
   - iPhone の「ファイル」アプリ等で `.json` ファイルを開き、共有メニューから **SoloRide Trainer** を選択します（または「このアプリで開く」）。
   - アプリが起動／前面表示され、読み込み完了ダイアログとともにワークアウト一覧へ追加されます。
2. **アプリ内から読み込む**
   - ワークアウト一覧画面右上の **`+`** メニュー → **「JSONファイルから読み込み」** を選択し、`.json` ファイルを選びます。

---

## ワークアウト JSON フォーマット仕様

### トップレベル構造

単一オブジェクト `{ ... }` または配列 `[ { ... }, { ... } ]` を指定できます。

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `title` | `String` | 必須 | ワークアウト名（空文字不可） |
| `detail` | `String` | 任意 | 説明・メモ（省略時は空文字） |
| `blocks` | `[Block]` | 必須 | 区間ブロックの配列（1件以上） |

### 区間ブロック（`Block`）

| フィールド | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `type` | `String` | 必須 | 区間種別：`warmup` / `main` / `rest` / `cooldown`（大文字・小文字は区別しません） |
| `title` | `String` | 任意 | 区間名（例：`VO2Max 1本目`） |
| `durationSeconds` | `Int` | 必須 | 継続時間（秒）。`1` 〜 `14400`（最大4時間） |
| `target` | `Target` | 必須 | 目標強度オブジェクト |

### 目標強度（`Target`）

`mode` に応じて以下の 3 種類を指定できます。

| `mode` | 必須パラメータ | 値の範囲 | 意味 |
| --- | --- | --- | --- |
| `ftpPercent` | `value` (`Double`) | `10` 〜 `400` | FTP に対する割合（`%`）。例：`90` → `90% FTP` |
| `watts` | `value` (`Double` / `Int`) | `10` 〜 `2000` | 絶対パワー（W）。例：`220` → `220W` |
| `ramp` | `startFtpPercent`, `endFtpPercent` (`Double`) | 各 `10` 〜 `400` | 開始〜終了まで連続変化（ランプアップ / ランプダウン）。例：`45` → `75` |

### JSON サンプル

```json
{
  "title": "Sweet Spot 3x8min (Custom)",
  "detail": "ウォーミングアップ後に88〜92% FTPのSweet Spotを3本行う45分メニュー。",
  "blocks": [
    {
      "type": "warmup",
      "title": "段階ウォームアップ",
      "durationSeconds": 480,
      "target": {
        "mode": "ramp",
        "startFtpPercent": 45,
        "endFtpPercent": 75
      }
    },
    {
      "type": "main",
      "title": "SST 1",
      "durationSeconds": 480,
      "target": {
        "mode": "ftpPercent",
        "value": 88
      }
    },
    {
      "type": "rest",
      "title": "リカバリー",
      "durationSeconds": 180,
      "target": {
        "mode": "ftpPercent",
        "value": 55
      }
    },
    {
      "type": "main",
      "title": "SST 2",
      "durationSeconds": 480,
      "target": {
        "mode": "ftpPercent",
        "value": 90
      }
    },
    {
      "type": "rest",
      "title": "リカバリー",
      "durationSeconds": 180,
      "target": {
        "mode": "ftpPercent",
        "value": 55
      }
    },
    {
      "type": "main",
      "title": "SST 3 (固定出力例)",
      "durationSeconds": 480,
      "target": {
        "mode": "watts",
        "value": 200
      }
    },
    {
      "type": "cooldown",
      "title": "クールダウン",
      "durationSeconds": 420,
      "target": {
        "mode": "ramp",
        "startFtpPercent": 60,
        "endFtpPercent": 40
      }
    }
  ]
}
```

---

## AI にワークアウト JSON を作らせるためのプロンプト例

ChatGPT / Gemini / Claude などに以下のプロンプトをそのまま貼り付け、末尾の「リクエスト」部分だけ書き換えて使ってください。出力された JSON を `.json` ファイルとして保存し、iPhone の「ファイル」アプリ等から本アプリへ共有すると読み込めます。

```text
あなたはロードバイク・インドアサイクリングのコーチです。
私のトレーニング目的に合わせて、iOSアプリ「SoloRide Trainer」で読み込めるワークアウトJSONを作成してください。

# 出力ルール
- 解説や前置きは出力せず、有効な JSON のみをコードブロックで出力してください。
- 以下の JSON 仕様を厳密に守ってください。

## JSON 仕様
- トップレベル:
  - title (string, 必須): ワークアウト名
  - detail (string, 任意): 狙いや構成の簡潔な説明（日本語）
  - blocks (array, 必須, 1件以上): 区間ブロックの配列
- blocks の各要素:
  - type (string, 必須): "warmup" / "main" / "rest" / "cooldown" のいずれか
  - title (string, 任意): 区間名（例: "VO2Max 1/4"）
  - durationSeconds (integer, 必須): 区間の継続時間（秒、1〜14400）
  - target (object, 必須): 次のいずれかの形式で指定
    1. FTP比固定: { "mode": "ftpPercent", "value": <数値 10〜400> }
    2. 絶対ワット: { "mode": "watts", "value": <数値 10〜2000> }
    3. ランプ変化: { "mode": "ramp", "startFtpPercent": <数値 10〜400>, "endFtpPercent": <数値 10〜400> }

## 設計指針
- warmup は ramp（例: 45% → 75%）を含めて 5〜10分程度にする。
- cooldown は ramp（例: 60% → 40%）を含めて 3〜5分程度にする。
- インターバル時は main と rest を交互に明示的に並べる（省略しない）。
- 原則として target は "ftpPercent" または "ramp" を使い、合計時間がリクエスト通りになるよう秒数を正確に計算する。

# リクエスト
- 合計時間: 45分
- 目的: ヒルクライムに向けた FTP・LT 向上（オーバーアンダー中心）
- 難易度: 中〜高強度
```

### そのまま使える目的別リクエスト例

末尾の `# リクエスト` 部分を書き換えて使えます。

- **時短・SST（40分）**
  ```text
  # リクエスト
  - 合計時間: 40分
  - 目的: 平日夜向けの時間効率が良い Sweet Spot（88〜94% FTP）メニュー
  - 備考: ウォームアップ短め（5分）、メイン区間の合計を25分以上にする
  ```
- **VO2max・心肺強化（50分）**
  ```text
  # リクエスト
  - 合計時間: 50分
  - 目的: VO2max（115〜120% FTP）インターバルで最大酸素摂取量を刺激する
  - 備考: 3分×4本または2分×6本＋十分なリカバリーを入れる
  ```
- **疲労抜き・Z2 有酸素（35分）**
  ```text
  # リクエスト
  - 合計時間: 35分
  - 目的: 翌日に疲れを残さないリカバリー〜Z2ベース走（50〜70% FTP）
  - 備考: 飽きないように数分おきに緩やかな負荷変化をつける
  ```
