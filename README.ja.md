[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextForm

> この非公開リポジトリは Framework の仕様を基に作成しました。実装、リリース、運用準備は別途レビューが必要です。元の資料と履歴は Framework に残します。
>
> [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextForm/README.md) · [計画と分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextForm)

英語が文書の正本かつ既定の言語です。翻訳でもコマンドやパスは変更しません。 [ローカライズ方針](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## 関連リポジトリとモジュール

設計上の参考情報であり、実行時統合を証明するものではありません。

- [NextForm](https://github.com/human-centered-computing/nextform)
- [Framework リポジトリ一覧](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)
- [NextID](https://github.com/human-centered-computing/nextid)
- [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextData](https://github.com/human-centered-computing/nextdata)
- [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.md)
- [NextVoice](https://github.com/human-centered-computing/nextvoice)
- [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVoice/README.md)
- [NextVote](https://github.com/human-centered-computing/nextvote)
- [元の仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVote/README.md)

## 目的

NextLife のフォーム、データ収集、検証、構造化された提出のための作業領域です。

## 設計と受け入れ基準（案）

アクセシブルな項目ラベル、入力検証、同意、データ最小化、多言語のフォーム定義、提出権限を定めます。

## アーキテクチャ

アプリ固有の設定、インターフェース、統合はここで管理します。共通のオープンソース Core コンポーネントは独立して版を管理し、本モジュールに複製せず中央の Core 一覧から参照します。 [Core 一覧](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md).

## 既存の作業

個人用 NextLife リポジトリには既存の作業領域があります。今後の評価や移行の参考用で、ソースコードと設定はここにコピーしていません。移行前に依存関係、ライセンス、プライバシー、秘密情報の管理を審査してください。 [NextForm](https://github.com/muratdelen/NextLife/tree/main/apps/NextForm).

**状況:** 現在は文書のひな形のみです。移行済みアプリの実装は含みません。
