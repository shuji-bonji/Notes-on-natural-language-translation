# 翻訳 QA（品質保証） プロセス（技術文書向け・正式版）

技術ドキュメント（RxJS / TypeScript / Web技術系）を
**日本語 → 英語** または **英語 → 日本語**
で翻訳する際に利用できる、公式ワークフロー形式の QA プロセスです。


## 1. Preparation（前準備）

### 1-1. 用語集（Glossary）の作成・更新

* operator → オペレーター
* subscription → 購読
* emit → 値を流す / 値を発行する
* complete → 完了
* teardown → 終了処理

**本プロセスの土台。必須。**
翻訳前に glossary を横に置いて進める。

### 1-2. 文書の構造を確認

* H1 / H2 / H3 の階層
* コードブロック
* 注釈（NOTE / TIP / WARNING）
* 画像・図
* 表の有無

👉 **構造を崩さないことが最も重要な QA 基準の1つ**


## 2. Machine Translation（機械翻訳）

### 2-1. DeepL / GPT / Claude でまず翻訳

* 日本語 → 英語
* 英語 → 日本語

※あなたの好みでOKだが、技術文書は DeepL が最も安定。

### 2-2. コードコメントは翻訳しすぎない

`// emits a new value` のような自然な英語に調整する。
英語のコードコメントはネイティブが違和感を覚えやすいため重要。


## 3. Round-Trip Translation（逆翻訳チェック）

あなたが普段やっている工程。
これが **翻訳 QA の中核**。

### 3-1. 英語 → 日本語に逆翻訳

目的：意味保持を確認すること。

### 3-2. 次の異常がある場合は誤訳の疑い

* 日本語の意味が原文とズレる
* 技術用語が違う語に変換される（emit → 発表など）
* 文脈が崩れる
* 主語が消える / 入れ替わる
* 概念の順序が変わる

逆翻訳が破綻した箇所は **精査すべき誤訳ポイント**。


## 4. Technical Consistency Check（技術的整合性チェック）

AI翻訳で最も壊れやすい部分。

### 4-1. 用語の一致

Glossary と照合：

* Observable
* Subject
* Event loop
* Operator
  など。

### 4-2. 文脈の一致確認

例：

* “stream” と “sequence” の使い分け
* “emit value” vs “push value”
* “completion” の扱い
* “subscription” と “observer” の区別

### 4-3. 公式英語ドキュメントとの比較

* RxJS docs
* Angular docs
* MDN

**とくに技術表現は MdN と RxJS が強い基準になる。**


## 5. Native English Polishing（英語ネイティブ校正）

GPT-5・Claude で「技術者英語ネイティブとして修正」と指示。

### 具体的な指示例：

```
Fix unnatural English expressions in this technical document.
Keep terminology accurate.
Keep the tone neutral and technical.
Do not change meaning.
```

または：

```
Rewrite this paragraph in natural, clear technical English
suitable for documentation (MDN / Angular style).
```

※ **翻訳ではなく“英語文書として自然化する”工程**


## 6. SEO / Discoverability Check（検索適合性チェック）

技術文書では非常に重要。

### 6-1. H1 / タイトルにキーワードが入っているか

例：

* “RxJS map Operator — Complete Guide with TypeScript examples”

### 6-2. 冒頭に概要が入っているか

Google はページ冒頭の 2〜3 行を強く評価。


## 7. Final QA（最終品質確認）

### 7-1. 誤訳なし

### 7-2. 用語統一

### 7-3. 文法自然

### 7-4. 技術的に正しい

### 7-5. SEO 適合

### 7-6. 文書構造が保たれている

最小限の DRY 原則で文章を終える。

## 翻訳 QA プロセスのフロー

```mermaid
flowchart TD

    A[原文（日本語 or 英語）]:::start


    B[1. 準備<br/>・用語集（Glossary）確認/更新<br/>・文書構造の確認]:::qa


    C[2. 機械翻訳（MT）<br/>・DeepL / GPT / Claude など<br/>・コードブロックは保持]:::qa


    D[3. 二重翻訳（Round-Trip）<br/>・英語→日本語の逆翻訳<br/>・意味保持の確認]:::qc


    E{逆翻訳で意味が<br/>崩れているか？}:::decision


    F[翻訳文・語彙選択を修正<br/>・表現見直し<br/>・Glossary再チェック]:::qc


    G[4. 技術的整合性チェック<br/>・用語の一貫性<br/>・RxJS / Angular / MDN と比較]:::qc


    H{技術的に誤解を<br/>生む箇所があるか？}:::decision


    I[専門用語の修正<br/>・誤訳/誤用の修正]:::qc


    J[5. 英語ネイティブ調整<br/>・GPT による自然な技術英語化<br/>・意味を変えず整形]:::qc


    K[6. SEO / 構造チェック<br/>・タイトル/H1<br/>・概要文<br/>・内部リンク<br/>・VitePress構造保持]:::qa


    L{品質基準を<br/>満たしているか？}:::decision


    M[7. 最終修正<br/>・微調整<br/>・用語統一の最終確認]:::qc


    N[公開 / デプロイ<br/>・GitHub Pages / VitePress<br/>・多言語サイト運用]:::endNode



    A --> B --> C --> D --> E
    E -- Yes --> F --> D
    E -- No --> G --> H
    H -- Yes --> I --> G
    H -- No --> J --> K --> L
    L -- No --> M --> L
    L -- Yes --> N


    classDef start fill:#e0f2fe,stroke:#0284c7,color:#0f172a,rx:6,ry:6;
    classDef endNode fill:#dcfce7,stroke:#16a34a,color:#022c22,rx:6,ry:6;
    classDef qa fill:#fef3c7,stroke:#d97706,color:#422006,rx:6,ry:6;
    classDef qc fill:#f3e8ff,stroke:#7c3aed,color:#2e1065,rx:6,ry:6;
    classDef decision fill:#fee2e2,stroke:#b91c1c,color:#450a0a,rx:12,ry:12;

```

### 図の読み方

* **黄色（QA）**：仕組み・ルール側（用語集、構造、SEO など）
* **紫（QC）**：実際の翻訳結果をチェックして直す工程
* **赤いひし形**：問題があれば前の工程に戻る分岐
* 最後に **「品質基準を満たした」ら公開**、という流れになっています。
