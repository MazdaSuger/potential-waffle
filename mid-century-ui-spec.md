
# ミッドセンチュリー UIデザイン仕様書
### 汎用型過去問分析ソフト — パンアメリカン航空 × ソ連民生品 美学

## 1. デザインフィロソフィー

このUIの精神は**「機能が形を決定する」**という20世紀中盤の工業設計思想から来ています。パンアメリカン航空（1955年のBlue Globe体系）が体現したのは「信頼・精密・越境」の感覚——青と白だけで世界を繋げた幾何学的な清潔さです。一方、ソ連のVNIITE（国立工業デザイン研究所、1962〜）が民生品に持ち込んだのは**機能主義的な素朴さ**——余計な装飾を削ぎ落とし、使い方が見た目から分かる形。ロシア構成主義（Rodchenko、El Lissitzky）の対角線・太字・プライマリーカラーの緊張感も加えます。

この3つの流れを統合した言葉は**「実用的な詩情」**です。美しいが気取らない。正確だが無機質ではない。

## 2. カラーシステム

### 2-1. プライマリーパレット（パンアメリカン由来）

```css
:root {
  /* === Pan Am Core === */
  --panblue-100: #E8F2FA;
  --panblue-300: #6AAED6;
  --panblue-500: #2767AD;
  --panblue-700: #1A4A7F;
  --panblue-900: #0E2D52;

  /* === ソ連アクセント === */
  --soviet-red:    #C0392B;
  --soviet-ochre:  #D4A017;
  --soviet-cream:  #F5F0E8;
  --soviet-slate:  #4A5568;

  /* === ニュートラル === */
  --neutral-000:   #FFFFFF;
  --neutral-050:   #FAFAF7;
  --neutral-100:   #F0EDE6;
  --neutral-300:   #C8C3B8;
  --neutral-500:   #7A7570;
  --neutral-700:   #3D3A35;
  --neutral-900:   #1A1814;

  /* === セマンティック === */
  --color-bg:         var(--soviet-cream);
  --color-surface:    var(--neutral-000);
  --color-nav-bg:     var(--panblue-900);
  --color-nav-text:   var(--neutral-000);
  --color-primary:    var(--panblue-500);
  --color-accent:     var(--soviet-ochre);
  --color-danger:     var(--soviet-red);
  --color-text-main:  var(--neutral-900);
  --color-text-sub:   var(--soviet-slate);
  --color-border:     var(--neutral-300);
}
```

### 2-2. カラーの使用原則

- 青は信頼行動（ボタン・リンク・アクティブ）専用。
- 赤は注意情報（エラー・難易度5・低正答率）に限定。
- 黄土は発見・注目インサイトのアクセント。
- 背景は `#F5F0E8` のウォーム系で、冷たい白を避ける。

## 3. タイポグラフィシステム

### 3-1. フォントスタック

```css
:root {
  --font-display: 'Futura PT', 'Century Gothic', 'Trebuchet MS', sans-serif;
  --font-body: 'Helvetica Neue', 'Helvetica', 'Inter', 'Arial', sans-serif;
  --font-mono: 'IBM Plex Mono', 'Courier New', 'Lucida Console', monospace;
  --font-label: var(--font-display);
}
```

### 3-2. タイポグラフィスケール

```css
:root {
  --text-xs:   0.694rem;
  --text-sm:   0.833rem;
  --text-base: 1rem;
  --text-md:   1.2rem;
  --text-lg:   1.44rem;
  --text-xl:   1.728rem;
  --text-2xl:  2.074rem;
  --text-3xl:  2.488rem;

  --tracking-display: 0.08em;
  --tracking-body:    0.01em;
  --tracking-caps:    0.15em;

  --leading-tight:  1.25;
  --leading-normal: 1.5;
  --leading-loose:  1.75;
}
```

### 3-3. テキストスタイル実例

```css
.label-caps {
  font-family: var(--font-label);
  font-size: var(--text-xs);
  font-weight: 700;
  letter-spacing: var(--tracking-caps);
  text-transform: uppercase;
  color: var(--color-text-sub);
}

.stat-number {
  font-family: var(--font-mono);
  font-size: var(--text-3xl);
  font-weight: 400;
  letter-spacing: -0.02em;
  color: var(--color-text-main);
  font-variant-numeric: tabular-nums;
}

.heading-display {
  font-family: var(--font-display);
  font-size: var(--text-xl);
  font-weight: 700;
  letter-spacing: var(--tracking-display);
  text-transform: uppercase;
  color: var(--panblue-900);
}
```

## 4. スペーシング・グリッドシステム

```css
:root {
  --space-1:  4px;
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-5:  24px;
  --space-6:  32px;
  --space-7:  48px;
  --space-8:  64px;
  --space-9:  96px;
  --space-10: 128px;

  --card-padding-sm: var(--space-4);
  --card-padding-md: var(--space-5);
  --card-padding-lg: var(--space-6);

  --radius-sm:  2px;
  --radius-md:  4px;
  --radius-lg:  8px;
  --radius-xl:  12px;
}
```

## 5. コンポーネントライブラリ

- サイドバー: `--panblue-900` 背景、`--soviet-ochre` のアクティブライン。
- データカード: 上辺 3px のPan Blueライン、モノスペ数値。
- テーブル: 濃紺ヘッダ + 偶数行 `--panblue-100`。
- ボタン: プライマリ（青塗り）/セカンダリ（青アウトライン）/デンジャー（赤）。
- 難易度バッジ: 角丸2pxで工業刻印感。

## 6. グラフ・チャートスタイル

```javascript
export const MID_CENTURY_THEME = {
  colorway: ['#2767AD', '#C0392B', '#D4A017', '#6AAED6', '#4A5568', '#1A4A7F', '#E8793A'],
  layout: {
    font: { family: 'IBM Plex Mono, Helvetica Neue, sans-serif', size: 12, color: '#1A1814' },
    paper_bgcolor: '#F5F0E8',
    plot_bgcolor: '#FAFAF7'
  }
};
```

- ヒートマップ: 青階調中心、極端低値のみ赤。
- トレンドライン: 細線 + squareマーカー。
- バイオリン: 単色紺 + 白中央線。

## 7. ロゴ・アイコン

- ロゴ: 円形グリッド + データ点（Pan Am Globe × 分析座標）。
- タイトルは大文字+広トラッキング、下線でチートライン表現。
- アイコンは 1.5〜2px の均一線幅で統一。

## 8. モーション

```css
:root {
  --duration-instant:  80ms;
  --duration-fast:    150ms;
  --duration-normal:  220ms;
  --duration-slow:    350ms;
  --ease-mechanical: cubic-bezier(0.25, 0, 0.25, 1);
  --ease-meter:      cubic-bezier(0.34, 1.2, 0.64, 1);
}
```

## 9. 画面構成

- 左サイドバー（Overview/Input/Analysis/Compare/Forecast/Export）
- 上部フィルター（学校・教科・年度）
- KPIカード列
- ヒートマップ / 難易度分布 / 年度別トレンド

## 10. 禁則事項

- ドロップシャドウ多用禁止（必要なら inset / border）
- グラデーション背景禁止
- 過度な角丸（24px以上）禁止
- 極細ウェイト（100〜200）禁止
- アイコン過多禁止（ラベル優先）

---

# 汎用型過去問分析ソフト — 設計・技術仕様書

## 1. プロダクトビジョン

Excel運用を、ドメイン特化UI・データ構造・自動分析で置き換える。LLMなしでルールベース + 統計解析 + パターンマッチングを採用。

## 2. 推奨技術スタック

- Desktop: Tauri v2 (Rust)
- UI: React + TypeScript + Shadcn/ui + Tailwind CSS
- Charts: Plotly.js / Recharts
- Backend: Python FastAPI (Sidecar)
- DB: SQLite (SQLAlchemy)
- Analytics: Pandas, NumPy, SciPy, scikit-learn
- OCR: PaddleOCR / Tesseract
- Export: openpyxl, ReportLab

## 3. データモデル（概要）

主要テーブル:
- `schools`
- `subjects`
- `exams`
- `questions`
- `categories`
- `results`
- `students`

## 4. 入力補助

- テンプレート入力（学校×年度×教科）
- CSV/Excelインポート + 列マッピング
- OCR候補抽出 + 人手確認フロー
- Excelライクショートカット（Tab/Ctrl+D/Ctrl+Enter）

## 5. 分析エンジン

- 基本統計（平均・中央値・歪度・尖度）
- 分野別トレンド
- 難易度推定（正答率+配点+時間）
- 頻度ヒートマップ
- 問題間相関
- KMeansクラスタリング
- 加重移動平均による出題予測

## 6. UI/UX

4ペイン設計: 左ナビ / メイン / インサイト / ステータス。

## 7. 比較・クエリ

- 複数学校・年度・教科のオーバーレイ比較
- ビジュアルクエリビルダー
- 保存済みフィルター

## 8. ロードマップ

- Phase 1（1〜2ヶ月）: CRUD + 取込 + 基本統計
- Phase 2（2〜3ヶ月）: 高度分析 + 相関 + クエリ
- Phase 3（1〜2ヶ月）: OCR + 予測 + クラスタ表示
- Phase 4（1ヶ月）: 出力 + 最適化

## 9. まとめ

Excelの弱点（多軸比較・再利用可能クエリ・高度統計）を直接補完することで、実務に直結する分析体験を実現する。

