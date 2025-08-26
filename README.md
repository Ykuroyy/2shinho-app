# 2進法マスター

コンピュータの基礎である2進法を楽しく学習できるReact Nativeアプリです。

## 🚀 機能

- **学習モード**: 2進法、8進法、16進法の基礎を学習
- **練習モード**: 進数変換を実際に練習
- **試験モード**: 15問の問題で実力をテスト
- **進捗管理**: 学習の進捗を自動保存

## 📱 対応プラットフォーム

- iOS
- Android
- Web (Vercelでデプロイ可能)

## 🛠 開発・ビルド

### 必要条件
- Node.js 18以上
- Expo CLI

### インストール
```bash
cd BinaryStudyApp
npm install
```

### 開発環境での実行
```bash
# モバイル開発サーバー起動
npm start

# Web版の起動
npm run web

# iOS シミュレーター
npm run ios

# Android エミュレーター  
npm run android
```

### Webビルド (Vercel用)
```bash
npm run build
```

## 🌐 Vercelデプロイ

### 自動デプロイ
1. GitHubリポジトリを作成しプッシュ
2. Vercelで「New Project」
3. GitHubリポジトリを選択
4. プロジェクトディレクトリ: `BinaryStudyApp`
5. デプロイ

### 手動デプロイ
```bash
cd BinaryStudyApp
npm run build
npx vercel --prod
```

## 📚 学習内容

### 基礎編
- 2進法の概念と計算方法
- 8進法の使い方
- 16進法とプログラミングでの応用

### 応用編
- 進数間の変換テクニック
- IPアドレスと2進法
- 色コードと16進法
- ファイル権限と8進法

## 🎯 問題難易度

- **初級**: 基本的な変換問題 (5問)
- **中級**: 複合的な変換問題 (5問)  
- **上級**: 実践的な応用問題 (5問)

## 🏗 技術構成

- **フレームワーク**: React Native + Expo
- **ナビゲーション**: React Navigation
- **データ保存**: AsyncStorage
- **TypeScript**: 型安全な開発
- **デプロイ**: Vercel (Web版)

## 📄 ライセンス

MIT License