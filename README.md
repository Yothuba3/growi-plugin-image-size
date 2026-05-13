# growi-plugin-image-size

GROWI のページ内画像を、HTML タグを使わずに **Markdown の `alt` テキスト** に書いた数値でリサイズできるようにするスクリプトプラグインです。

## 使い方

通常の Markdown 画像構文の `alt` 末尾にサイズを書くだけで、`<img>` の `width` / `height` (CSS) として反映されます。

```markdown
![猫|300](./cat.png)             <!-- 幅 300px -->
![猫|300x200](./cat.png)         <!-- 幅 300px × 高さ 200px -->
![猫|50%](./cat.png)             <!-- 幅 50% -->
![猫|x200](./cat.png)            <!-- 高さ 200px のみ (幅は自動) -->
![猫 =300x200](./cat.png)        <!-- markdown-it-imsize 互換: 区切りは = でも可 -->
```

対応する区切り文字: `|` または `=` (前後の空白は許容)
対応する単位: 単位省略時は **px**。`px` / `em` / `rem` / `%` / `vh` / `vw` を明示することも可能。

サイズマーカーは `<img>` への適用後 `alt` から除去されるため、スクリーンリーダーには「猫」と読み上げられます。

## 仕組み

GROWI のスクリプトプラグインはサーバ側 Markdown レンダラに介入できないため、本プラグインは **レンダ済みの `<img>` をクライアントで走査し、`alt` のサイズマーカーを解釈して `style.width` / `style.height` を `!important` で付与** します。

- 初回マウント時に本文配下の `img` を一括スキャン
- `MutationObserver` で本文 DOM の追加・`alt` 属性変更を監視し、編集中プレビューにも追随
- 既存テーマの `max-width:100%` などで縮まないよう、適用時に `max-width:none` を付与

## ビルド

```bash
npm install
npm run build
```

`dist/client-entry.js` が生成されます。

## 開発

```bash
npm run dev     # 変更を監視して再ビルド
npm run lint    # tsc による型チェック
```

## GROWI へのインストール

1. このリポジトリを GitHub に push (リポジトリのトピックに `growi-plugin` を付けると公式リストにも反映されます)
2. ビルド成果物 (`dist/`) もリポジトリにコミット (GROWI はリポジトリから直接読み込むため)
3. GROWI の管理画面 → プラグイン → 「インストール」から GitHub URL を入力
4. プラグインを有効化

## 既知の制約

- スクリプトプラグインのため **印刷時/エクスポート時の HTML** に CSS が反映されるかは GROWI 側の挙動に依存します
- GROWI が `alt` を `title` 等にも転写している場合、`title` 側にはマーカー文字列が残ることがあります (画像にホバー時のみ視認)
- 画像が `loading="lazy"` の場合でも `alt` を読むだけなので適用は即時に行われます

## ライセンス

MIT
