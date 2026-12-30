# 組分け道場（kumiwake-dojo）

早稲アカの組分けテスト対策クイズPWA（理科・社会）。教科書の重要用語・基本事項を **4択・穴埋め・マルバツ** で出題する。
`C:\dev\開発用テンプレ\drill-app` から作成した（2026-12-30）。

- 収録済み（予習シリーズ4年下 第16〜19回の範囲）: 社会10単元、理科6単元。
- 問題は `index.html` の `UNITS` に書く。形式は配列のすぐ上のコメントを参照。
  **番号は進捗キー（`単元ID:形式:番号`）に使うので、変えない・使い回さない。**
- 新しい回を足すときは `UNITS` に単元を追加する。`subject`（`'shakai'` / `'rika'`）でトップの教科カードに自動で入る。
  トップの説明文は `sections` の `desc` を直す。
- 図つき問題は `FIG_ITEMS`（単元IDごと）に書く。図は `FIG` の関数やSVGで描く。教科書の写真・図版は、公開リポジトリなので入れない。
- 穴埋めは `normText` で全角/半角・カタカナ/ひらがなの違いを無視し、別表記（ひらがななど）も正解にする。
- 記録は Supabase（joshiki-dojo・tokushuzan-dojo と同じプロジェクト）の `drill_records` / `drill_progress` に保存する。ローカル確認のポートは3465。

以下はテンプレから引き継いだ説明（「モジュールの作り方」の例はテンプレのサンプル）。

## 含まれる機能

| 機能 | 場所 |
|---|---|
| 画面: トップ(セクション一覧) → セクション(モジュールタイル) → クイズ → きろく / 暗記表 | `showScreen` と各 `render*` |
| あだな登録（認証なし。あだなが記録の持ち主） | `getNickname` / `confirmNickname` |
| レベル切替（モジュールが持つレベルだけ表示） | `APP.levels` / `renderLevelSwitcher` |
| 1回の問題数の選択、同じ問題が続かない引き直し、Enterで採点/次へ | `qCounts` / `loadQuestion` |
| 入力タイプ: 数値 / 小数 / 文字 / 選択式（4択ボタン）。未入力では採点しない | `loadQuestion` / `readValues` |
| 採点→かいせつ（steps）→次の問題→セッション結果（🎉😊💪） | `checkAnswer` / `showSessionResult` |
| 習熟度: 項目ごとに「◯回正解でクリア」。正解+1/不正解-1。タイル・セクションにクリア率 | `bumpProgress` / `moduleProgress` |
| みんなの進捗ランキング（🥇🥈🥉・モジュール別） | `renderPlayersProgress` |
| きろく画面: 合計/正答率/連続パーフェクト、正答率・問題数・推移グラフ、最近の結果、履歴表、リセット | `renderGraph` |
| 暗記表（リファレンス）画面 | `reference` / `showReference` |
| バージョンバッジ + 更新履歴モーダル | `APP.version` / `CHANGELOG` |
| Service Worker（network-first・バージョン自動・自動リロード1回） | `sw.js` と末尾のスクリプト |

## モジュールの作り方（ここが教材ごとに書く部分）

```js
registerModule({
  id: 'kuku', name: '九九', icon: '✖️', unlocked: true,   // unlocked:false → 「きんじつ公開」で押せない
  items: { basic: 64, applied: 64 },     // クリア管理の対象件数（レベルごと）。省略するとクリア管理なし
  generators: {
    basic()   { /* 1問ぶんの「問題オブジェクト」を返す */ },
    applied() { /* ... */ },
  },
  reference: { title, concept, method, exQ, groups: [{ title, rows: [['7×8','56'], ...] }] },  // 任意
});
```

**問題オブジェクト**

| フィールド | 内容 |
|---|---|
| `key` | 進捗キー。`'モジュールID:レベル:項目ID'`。**先頭は必ず `moduleId + ':'`**（クリア数の集計に使う）。同じ項目は同じキーにする。クリア管理しないなら省略 |
| `text` | 問題文（HTML可。数字は `<span class="num">…</span>` で強調） |
| `inputs` | `[{ id:'ans-A', label, unit, decimal, text, type:'choice', options:[…] }]`。複数並べられる（分子/分母など）。`decimal:true`=小数可、`text:true`=文字入力、`type:'choice'`=選択式 |
| `answers` | `{ 'ans-A': 正解 }`。数値は誤差1e-6で比較、文字列はtrim後に完全一致 |
| `answerText` | 結果に出す答え（例 `7 × 8 = 56`） |
| `title` / `steps` | かいせつ。`steps` はHTML文字列の配列（`<em>` で強調）。無ければ非表示 |
| `check(values)` | 任意の独自採点。`({correct, answerText})` を返す（順序不問・複数正解など） |

- **項目の数え方を揃える**: `items.basic` は「そのレベルで `key` が取りうる種類の数」。数が合わないとクリア率が100%にならない。
- **レベル**: 共通の `APP.levels`（`id` と表示ラベル）から、モジュールが `generators` に持つものだけが切替に出る。レベルを増やすときは `APP.levels` に足す。
- **セクション**: `sections` にモジュールIDを並べてグルーピング（トップのカードになる）。色は `color`。
- **ランダム性**: `randPick` / `randInt` / `shuffle` が使える。選択式の誤答は他の項目から取ると簡単（サンプル参照）。
- **教材データはモジュールの上に配列で置く**（サンプルの `WORDS`）。数が増えたら別の `<script src>` に切り出してもよい。

## 守ること

- **ビルドなし・単一HTML**。外部はCDN（Chart.js, supabase-js）のみ。
- **デプロイのたびに `APP.version` と `APP.buildTime` を更新**し、`CHANGELOG` の先頭に追記する。
  Service Worker のキャッシュ名はここから自動生成されるので **`sw.js` は書き換えない**。
- **入力欄は `font-size:16px` 以上**（iOSの自動ズーム防止）。`user-scalable=no` は付けない。
- **秘密情報はHTMLに書かない**。書いてよいのは publishable/anon キーだけ。
  AIが必要なら Edge Function 経由（ひな形は `..\learning-app\supabase\functions\ai-example`）。
- 保存先は、Supabase設定済みなら**Supabaseが正**（起動時に読み直す）。未設定なら localStorage。
  共用テーブルなので、`APP.id` が他のアプリと被らないこと、`like 'APP.id:%'` で自分の分だけ消す/読むことを守る。
- 問題文・かいせつはモジュール作者が書くHTMLなので `innerHTML` で表示している。**ユーザー入力は `esc()` を通す**（あだな等）。
- Chart.js は再描画前に `destroy()`。オフラインで Chart が無くても画面が壊れないようにしてある。

## 手本（joshiki-dojo）から移植できる部品

| 部品 | 場所（`C:\dev\joshiki-dojo\index.html`） |
|---|---|
| 分数のHTML表示（`.frac`）、3.14算、約分などの計算ヘルパー | 1527〜1590 |
| 図解つきの解説（SVGで面積図・線分図） | `tokushuzan-dojo/index.html` の `buildSVGDiagram` 以降 |
| 3レベル目「おうよう」「中学受験」のボタンと生成関数 | `_genJuken` / `_genGosanke`（`APP.levels` に足せば同じ仕組みで使える） |
| 時間制限・タイマー、効果音、音声読み上げ | 未実装（eiken2-trainer の `speechSynthesis` が手本） |
