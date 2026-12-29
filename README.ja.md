# Gemini-chan Elements — Antigravity UI テーマコレクション

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語**

Gemini 4 の化学元素コードネームに着想を得た **Google Antigravity** 向け UI テーマプラグイン 4 種セットです：**Oxygen（`08 O`）**、**Carbon（`06 C`）**、**Neon（`10 Ne`）**、**Helium（`02 He`）**。**[Gemini-chan & Claude-chan Antigravity Pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet)** サイドバープラグインともシームレスに連携します。

---

## プレビュー

### Gemini · Oxygen（`08 O`、Dark）— v2.1.0 新規追加
![Gemini Oxygen Animated Home](assets/home-oxygen.webp)

### Gemini · Carbon（`06 C`、Dark）
![Gemini Carbon Home](previews/01_carbon_home.png)
![Gemini Carbon Chat and Synced Pet](previews/04_carbon_chat_pet.png)

### Gemini · Neon（`10 Ne`、Dark）
![Gemini Neon Home](previews/02_neon_home.png)
![Gemini Neon Chat and Synced Pet](previews/05_neon_chat_pet.png)

### Gemini · Helium（`02 He`、Light）
![Gemini Helium Home](previews/03_helium_home.png)
![Gemini Helium Chat and Synced Pet](previews/06_helium_chat_pet.png)

---

## 収録テーマ

| テーマ | モード | 元素・スペクトル | カラーの雰囲気 |
| --- | --- | --- | --- |
| **Gemini · Oxygen** | Dark | `08 O` · 水庭＆常磁性オービタル | ニュートラルなチャコール `#1A1C20` にオキシジェンスカイブルー `#3B79B8` とシームレス循環 WebP 壁紙 |
| **Gemini · Carbon** | Dark | `06 C` · グラフェン＆ダイヤ屈折 | 低グレアのチャコール `#1B1C20` に暖色ゴールドのヘアラインとコバルトアクセント |
| **Gemini · Neon** | Dark | `10 Ne` · `640 nm` ネオン放電グロー | 深いインディゴチャコール `#1A1C25` に柔らかなコーラルレッド＆バイオレットアクセント |
| **Gemini · Helium** | Light | `02 He` · アイスブルー＆`587.6 nm` D3 ゴールド | 穏やかなクールグレー `#C4CDDB` にくっきりしたスレート文字とオーロラブルーアクセント |

### デザインの特徴
- **目に優しい WCAG AA コントラスト**：長時間のコーディングでも目が疲れにくい低グレアのチャコール系ダークと落ち着いた霧グレーのライト設計。眩しすぎる純白テキストや極端なシンタックス配色を避けて調整しています。
- **ホーム画面とチャット画面の切り替え**：**New Chat** ホーム画面では動く Gemini-chan 壁紙（Oxygen はシームレス循環アニメーション WebP、Carbon / Neon / Helium は 2K CSS アニメーション SVG）を表示。チャットを始めると Gemini-chan はそっと退場し、文字やコードが読みやすいシンプルな草花・軌道背景に切り替わります。
- **ネイティブ CSS アニメーション SVG**：チャット画面には Oxygen の淡い草花・花びらと泡、または右上でゆっくり周回する電子殻（Carbon `2,4`、Neon `2,8`、Helium `2`）と漂う光の粒子を搭載。スクリプト不要・トークン消費ゼロで、`prefers-reduced-motion` にも対応しています。
- **サイドバーペット自動連携**：**[Gemini-chan & Claude-chan Antigravity Pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet)** と組み合わせると、適用中のテーマ配色をサイドバーが自動継承します。

---

## インストール方法

### クイックインストール（macOS / Linux）

Antigravity のグローバルプラグインディレクトリに直接クローンします：

```bash
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git ~/.gemini/config/plugins/gemini-chan-theme
```

### クイックインストール（Windows）

**PowerShell：**

```powershell
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
```

**コマンドプロンプト（CMD）：**

```cmd
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git "%USERPROFILE%\.gemini\config\plugins\gemini-chan-theme"
```

**Git を使わない場合（ZIP ダウンロード）：** **Code → Download ZIP** からアーカイブをダウンロードし、`%USERPROFILE%\.gemini\config\plugins\gemini-chan-theme\` に展開してください（`plugin.json` がそのフォルダ直下に配置され、余分なサブフォルダが入れ子にならないようにします）。一覧にすぐ表示されない場合は Antigravity を再起動してください。

### アップデート

```bash
# macOS / Linux
git -C ~/.gemini/config/plugins/gemini-chan-theme pull

# Windows (PowerShell)
git -C "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme" pull
```

### Antigravity での適用手順

1. Antigravity で **Plugins**（または **Settings > Appearance > Preset**）を開きます。
2. **Gemini-chan Elements** を探し、**Gemini · Oxygen**、**Gemini · Carbon**、**Gemini · Neon**、**Gemini · Helium** のいずれかで **Apply** をクリックします。
3. **New Conversation** を開くと 2K ホーム壁紙、通常の会話画面では軌道チャット背景と右上の原子エンブレムが表示されます。

元のテーマに戻したい場合は、いつでも **Settings > Appearance > Preset** から **Default**（または他のプリセット）を選択できます。

---

## ライセンス・クレジット

- **プラグイン設定・SVG アニメーション**：MIT License（詳細は [LICENSE](LICENSE) を参照）。
- **Gemini-chan イラスト・壁紙アートワーク**：[@OrangeOrcaDraws](https://x.com/OrangeOrcaDraws) 制作、個人テーマ用途向けに CC BY-NC-SA 4.0 で公開。
- LLM-chan キャラクターコンセプトは ZipZipPipe 氏およびオープンな LLM-chan コミュニティに着想を得ています（CC BY-NC-SA 4.0）。
