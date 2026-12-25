# ビジュアルコンパニオンの手引き

モックアップ、図、選択肢を見せるための、ブラウザを使ったブレインストーミングの補助。

## 使う場面

セッションごとではなく、問いごとに決める。判定の基準: **ユーザーは、読むより見るほうがよく理解できるか。**

内容そのものが視覚的なときは、**ブラウザを使う**:

- **UI のモックアップ** — ワイヤーフレーム、配置、ナビゲーションの構造、コンポーネントのデザイン
- **アーキテクチャの図** — システムの構成要素、データの流れ、関係の地図
- **並べて比べる視覚的な比較** — 2つの配置、2つの配色、2つのデザインの方向
- **デザインの仕上げ** — 見た目と感触、余白、視覚的な階層についての問い
- **空間的な関係** — 状態機械、フローチャート、エンティティの関係を図にしたもの

内容が文章か表のときは、**ターミナルを使う**:

- **要件と範囲の問い** — 「X とはどういう意味か」「どの機能が範囲に入るか」
- **概念的な A/B/C の選択** — 言葉で説明した作り方から選ぶ
- **トレードオフの一覧** — 長所と短所、比較表
- **技術的な決定** — API の設計、データモデリング、アーキテクチャの作り方の選択
- **確認の問い** — 答えが視覚の好みではなく、言葉になるものすべて

UI の話題*についての*問いが、必ず視覚の問いになるわけではない。「どんなウィザードが欲しいですか？」は概念の問いなので、ターミナルを使う。「このウィザードの配置のうち、どれがしっくりきますか？」は視覚の問いなので、ブラウザを使う。

## 仕組み

サーバーは、あるディレクトリの HTML ファイルを監視し、最も新しいものをブラウザに配信する。HTML を `screen_dir` に書くと、ユーザーはそれをブラウザで見て、クリックで選択肢を選べる。選択は `state_dir/events` に記録されるので、次のターンで読む。

**コンテンツの断片と、完全な文書:** HTML ファイルが `<!DOCTYPE` か `<html` で始まるなら、サーバーはそのまま配信する（補助スクリプトを差し込むだけ）。それ以外は、サーバーが内容をフレームのテンプレートで自動的に包み、ヘッダー、CSS テーマ、接続の状態、対話に必要な仕組みをすべて足す。**既定では、コンテンツの断片を書く。** 完全な文書を書くのは、ページ全体を制御する必要があるときだけ。

## セッションを始める

```bash
# ユーザーがコンパニオンを承諾した後（AFTER）に起動する。--open は、最初の画面でブラウザを自動で開く。
# --project-dir は、モックアップを残し、同じポートでの再起動を可能にする。
bash scripts/start-server.sh --project-dir /path/to/project --open

# 返り値: {"type":"server-started","port":52341,
#           "url":"http://localhost:52341/?key=ab12…",
#           "screen_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000/content",
#           "state_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000/state"}
```

応答の `screen_dir` と `state_dir` を控えておく。`--open` を付けると、最初の画面を送ったときにブラウザが自動で開く。ユーザーに開くよう頼む必要は無いが、予備として URL は必ず伝える（ヘッドレスやリモートの環境では自動で開かない）。

**URL にはセッションキー（`?key=…`）が入っている。** サーバーは、キーの無い要求をすべて拒否する。そのため、
`url` の項目にある**完全な** URL を必ず（always）ユーザーに渡す。クエリ文字列を削らない（never）。
キーの無い `http://host:port` だけを渡さない（never）。このキーが HTTP と WebSocket のアクセスを制限するので、
無関係なブラウザのタブや、ネットワーク上の別のマシンは、画面を読んだりイベントを差し込んだりできない。
最初に読み込んだ後は、ブラウザがキーを cookie で覚えるので、再読み込みと `/files/*` の素材は、キーを
付け直さなくても動く。

**接続情報の見つけ方:** サーバーは、起動時の JSON を `$STATE_DIR/server-info` に書く。サーバーをバックグラウンドで起動して標準出力を取らなかったときは、このファイルを読んで URL とポートを得る。`--project-dir` を使ったときは、セッションのディレクトリを `<project>/.superpowers/brainstorm/` で探す。

**注意:** `--project-dir` にはプロジェクトのルートを渡す。モックアップが `.superpowers/brainstorm/` に残り、サーバーを再起動しても消えない。渡さないと、ファイルは `/tmp` に置かれ、片付けられる。`.gitignore` に `.superpowers/` がまだ無ければ、足すようユーザーに伝える。

**プラットフォームごとのサーバーの起動:**

**Claude Code:**
```bash
# 既定のモードで動く。スクリプトが自分でサーバーをバックグラウンドに回す。
bash scripts/start-server.sh --project-dir /path/to/project --open
```

Windows では、スクリプトが自動で判別してフォアグラウンドモードに切り替える（ツールの呼び出しが止まったままになる）。Bash ツールの呼び出しに `run_in_background: true` を付けて、サーバーが会話のターンをまたいで生き残るようにし、次のターンで `$STATE_DIR/server-info` を読んで URL とポートを得る。

**Codex:**
```bash
# Codex はバックグラウンドのプロセスを終了させる。スクリプトは CODEX_CI を自動で判別し、
# フォアグラウンドモードに切り替える。普通に実行すればよく、追加のフラグは要らない。
bash scripts/start-server.sh --project-dir /path/to/project --open
```

**Gemini CLI:**
```bash
# --foreground を使い、シェルツールの呼び出しに is_background: true を設定して、
# プロセスがターンをまたいで生き残るようにする
bash scripts/start-server.sh --project-dir /path/to/project --open --foreground
```

**Copilot CLI:**
```bash
# Copilot CLI のノンブロッキング・バックグラウンドのシェルの仕組みで起動し、サーバーがターンを
# またいで生き残るようにする。バックグラウンド化はスクリプトではなくハーネスが受け持つので、
# --foreground は付けたままにする。起動用のファイルは .sh なので bash で呼ぶ
# （Windows では、PowerShell ツールから Git Bash の bash.exe を呼ぶ）。
bash scripts/start-server.sh --project-dir /path/to/project --open --foreground
```

**Cursor:**
```bash
# Cursor は切り離されたプロセスを終了させる。スクリプトは Cursor を自動で判別し、フォアグラウンド
# モードに切り替える。Shell ツールの呼び出しに block_until_ms: 0 を設定して、サーバーがターンをまたいで
# 生き残るようにする。次のターンで <project>/.superpowers/brainstorm/<session>/state/server-info を読み
# （すでに出ていれば server-started の JSON を使い）、url、screen_dir、state_dir を得る。
bash scripts/start-server.sh --project-dir /path/to/project --open
```

**そのほかの環境:** サーバーは、会話のターンをまたいでバックグラウンドで動き続けなければならない（must）。切り離されたプロセスを終了させる環境では、`--foreground` を使い、そのプラットフォームのバックグラウンド実行の仕組みでコマンドを起動する。

ブラウザから URL に届かないとき（リモートやコンテナの環境でよくある）は、ループバックでないホストに bind する:

```bash
bash scripts/start-server.sh \
  --project-dir /path/to/project \
  --host 0.0.0.0 \
  --url-host localhost
```

返ってくる URL の JSON に書かれるホスト名は、`--url-host` で決める。

## ループ

1. **サーバーが動いていることを確かめてから**、`screen_dir` の新しいファイルに **HTML を書く**:
   - **必須（Required）: URL に触れる前、画面を送る前に、サーバーが動いていることを確かめる。** `$STATE_DIR/server-info` があり、`$STATE_DIR/server-stopped` が無いことを見る。止まっていたら、**同じ `--project-dir`** で `start-server.sh` を実行して再起動する。同じポートを使い直すので、ユーザーが開いているタブは自動でつなぎ直す（サーバーが止まっている間は「paused」の表示が重なる）。新しい URL を送る必要は無い。サーバーは、4時間操作が無いと自動で終了する（`--idle-timeout-minutes` で変えられる）。
   - 意味のわかるファイル名を使う: `platform.html`、`visual-style.html`、`layout.html`
   - **ファイル名を使い回さない（Never）** — 画面ごとに新しいファイルにする
   - ファイル作成のツールを使う。**cat やヒアドキュメントは使わない（never）**（ターミナルに余計な出力が流れる）
   - サーバーは、最も新しいファイルを自動で配信する

2. **何が見えるかをユーザーに伝えて、ターンを終える:**
   - URL を伝える（最初だけでなく、毎回）
   - 画面にあるものを短い文章でまとめる（例: 「ホームページの配置の案を3つ出しています」）
   - ターミナルで答えるよう頼む: 「見てみて、どう思うか教えてください。よければ、クリックで選択肢を選べます。」

3. **次のターン**（ユーザーがターミナルで答えた後）:
   - `$STATE_DIR/events` があれば読む。ユーザーのブラウザでの操作（クリック、選択）が、JSON の行で入っている
   - ユーザーがターミナルに書いた文章と合わせて、全体をつかむ
   - 主なフィードバックはターミナルのメッセージ。`state_dir/events` は、構造化された操作のデータを補う

4. **直すか、進む** — フィードバックで今の画面が変わるなら、新しいファイルを書く（例: `layout-v2.html`）。次の問いに進むのは、今の段階が確かめられたときだけ。

5. **ターミナルに戻るときは、画面を下ろす** — 次の段階でブラウザが要らないとき（例: 確認の問い、トレードオフの議論）は、待機の画面を送って古い内容を消す:

   ```html
   <!-- ファイル名: waiting.html（または waiting-2.html など） -->
   <div style="display:flex;align-items:center;justify-content:center;min-height:60vh">
     <p class="subtitle">ターミナルで続けています...</p>
   </div>
   ```

   会話が先に進んでいるのに、ユーザーが決着済みの選択を見続けるのを防ぐ。次に視覚の問いが出てきたら、いつもどおり新しいコンテンツのファイルを送る。

6. 終わるまで繰り返す。

## コンテンツの断片を書く

ページの中に入る内容だけを書く。サーバーが、フレームのテンプレート（ヘッダー、テーマの CSS、接続の状態、対話に必要な仕組みのすべて）で自動的に包む。

**最小の例:**

```html
<h2>どちらの配置がよいですか？</h2>
<p class="subtitle">読みやすさと視覚的な階層を見てください</p>

<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>1カラム</h3>
      <p>すっきりして、読むことに集中できる</p>
    </div>
  </div>
  <div class="option" data-choice="b" onclick="toggleSelect(this)">
    <div class="letter">B</div>
    <div class="content">
      <h3>2カラム</h3>
      <p>サイドバーのナビゲーションと本文</p>
    </div>
  </div>
</div>
```

これだけでよい。`<html>` も、CSS も、`<script>` タグも要らない。サーバーがすべて用意する。

## 使える CSS クラス

フレームのテンプレートは、内容のために次の CSS クラスを用意している:

### 選択肢（A/B/C の選択）

```html
<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>題名</h3>
      <p>説明</p>
    </div>
  </div>
</div>
```

**複数選択:** 入れ物に `data-multiselect` を足すと、ユーザーは選択肢を複数選べる。クリックするたびに、その項目の選択の見た目が切り替わる。

```html
<div class="options" data-multiselect>
  <!-- 選択肢のマークアップは同じ。ユーザーは複数を選んだり外したりできる -->
</div>
```

### カード（視覚的なデザイン）

```html
<div class="cards">
  <div class="card" data-choice="design1" onclick="toggleSelect(this)">
    <div class="card-image"><!-- モックアップの内容 --></div>
    <div class="card-body">
      <h3>名前</h3>
      <p>説明</p>
    </div>
  </div>
</div>
```

`.card-image` は子要素を縦に積む（`min-height: 140px`）ので、複数の部品から成るモックアップ（例: `.mock-nav` と `.mock-content`）が横に切れない。直下の `img` と `svg` は中央に置かれたままになる。

### モックアップの入れ物

```html
<div class="mockup">
  <div class="mockup-header">プレビュー: ダッシュボードの配置</div>
  <div class="mockup-body"><!-- モックアップの HTML --></div>
</div>
```

### 分割表示（横に並べる）

```html
<div class="split">
  <div class="mockup"><!-- 左 --></div>
  <div class="mockup"><!-- 右 --></div>
</div>
```

### 長所と短所

```html
<div class="pros-cons">
  <div class="pros"><h4>長所</h4><ul><li>利点</li></ul></div>
  <div class="cons"><h4>短所</h4><ul><li>欠点</li></ul></div>
</div>
```

### モックの要素（ワイヤーフレームの部品）

```html
<div class="mock-nav">ロゴ | ホーム | 概要 | 問い合わせ</div>
<div style="display: flex;">
  <div class="mock-sidebar">ナビゲーション</div>
  <div class="mock-content">本文の領域</div>
</div>
<button class="mock-button">操作ボタン</button>
<input class="mock-input" placeholder="入力欄">
<div class="placeholder">プレースホルダーの領域</div>
```

### 文字と節

- `h2` — ページの題名
- `h3` — 節の見出し
- `.subtitle` — 題名の下に置く補足の文
- `.section` — 下に余白のある内容のまとまり
- `.label` — 小さな大文字のラベル

## ブラウザのイベントの形式

ユーザーがブラウザで選択肢をクリックすると、その操作が `$STATE_DIR/events` に記録される（1行に JSON オブジェクトが1つ）。新しい画面を送ると、このファイルは自動で空になる。

```jsonl
{"type":"click","choice":"a","text":"Option A - Simple Layout","timestamp":1706000101}
{"type":"click","choice":"c","text":"Option C - Complex Grid","timestamp":1706000108}
{"type":"click","choice":"b","text":"Option B - Hybrid","timestamp":1706000115}
```

イベントの流れ全体から、ユーザーがどう検討したかがわかる。決めるまでに、複数の選択肢をクリックすることがある。最後の `choice` のイベントがたいてい最終の選択だが、クリックの並びから、尋ねる価値のある迷いや好みが見えることもある。

`$STATE_DIR/events` が無ければ、ユーザーはブラウザを操作していない。ターミナルの文章だけを使う。

## デザインのこつ

- **忠実度を問いに合わせる** — 配置の問いにはワイヤーフレーム、仕上げの問いには仕上げたもの
- **各ページで問いを説明する** — ただ「1つ選んでください」ではなく、「どちらの配置がよりプロらしく見えますか？」
- **進む前に直す** — フィードバックで今の画面が変わるなら、新しい版を書く
- 1画面の**選択肢は2〜4個まで（max）**
- **大事なときは本物の内容を使う** — 写真のポートフォリオなら、実際の画像を使う（Unsplash）。仮の内容は、デザインの問題を隠す。
- **モックアップは簡素に保つ** — 配置と構造に集中する。ピクセル単位の完璧なデザインにはしない

## ファイル名の付け方

- 意味のわかる名前を使う: `platform.html`、`visual-style.html`、`layout.html`
- ファイル名を使い回さない（Never）。画面ごとに必ず新しいファイルにする（must）
- 直した版には、`layout-v2.html`、`layout-v3.html` のように版の接尾辞を付ける
- サーバーは、更新時刻が最も新しいファイルを配信する

## 片付け

```bash
# セッションのディレクトリ（server-info の state_dir の親）を渡す:
bash scripts/stop-server.sh /path/to/project/.superpowers/brainstorm/12345-1706000000
```

セッションで `--project-dir` を使ったなら、モックアップのファイルは、後で見られるように `.superpowers/brainstorm/` に残る。停止時に消えるのは、`/tmp` のセッションだけ。

## 参照

- フレームのテンプレート（CSS の参照）: `scripts/frame-template.html`
- 補助スクリプト（クライアント側）: `scripts/helper.js`
