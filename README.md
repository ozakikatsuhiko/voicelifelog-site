# VoiceLifeLOG サポートサイト — GitHub Pages 公開手順

App Store提出に必須の **Support URL** 用のサイト雛形です。
CutForceCal と同じ要領で GitHub Pages に公開します。

---

## 公開先

最終URL（App Store提出時のSupport URL）:
```
https://ozakikatsuhiko.github.io/voicelifelog-site/
```

---

## 手順

### 1. GitHub に新規リポジトリを作成

ブラウザで https://github.com/new を開き:

| 項目 | 値 |
|---|---|
| Repository name | `voicelifelog-site` |
| Public/Private | **Public** （GitHub Pages 無料プラン用） |
| Add README | チェック不要 |

「Create repository」をクリック。

### 2. 本フォルダの中身をリポジトリにプッシュ

ターミナルで：

```bash
cd "/Users/katsuhikoozaki/Documents/07_program/VoiceLifeLOG/Submission/support-site"

git init
git add index.html
git commit -m "Initial commit: VoiceLifeLOG support site"
git branch -M main
git remote add origin https://github.com/ozakikatsuhiko/voicelifelog-site.git
git push -u origin main
```

### 3. GitHub Pages を有効化

1. GitHubリポジトリページ → 上タブ **Settings**
2. 左サイドバー **Pages**
3. **Source** で `Deploy from a branch` を選択
4. **Branch** で `main` / `/ (root)` を選択 → **Save**
5. 数分待つと `https://ozakikatsuhiko.github.io/voicelifelog-site/` で公開される

### 4. 動作確認

ブラウザで上記URLを開き、サイトが正常表示されることを確認。

---

## 後からの編集

`index.html` を編集してコミット＆プッシュすれば自動更新されます。

```bash
cd "/Users/katsuhikoozaki/Documents/07_program/VoiceLifeLOG/Submission/support-site"
# 編集
git add index.html
git commit -m "Update FAQ"
git push
```

---

## このサイトに含まれる項目

- アプリ概要
- 使い方（6ステップ）
- FAQ（音声認識・メモ書き出し・プライバシーなど）
- お問い合わせ（メールリンク）
- プライバシーポリシー・特定商取引法へのリンク（OZ-LABO公式）
- フッター
