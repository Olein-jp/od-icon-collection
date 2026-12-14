# 変更履歴

## 1.1.1

- WordPress 7.2でアイコンの登録、検索、描画と配布ZIPの動作を確認。

## 1.1.0

- Lucide 1.66.0を4つ目のコレクションとして追加。
- 線画SVGをオフラインで塗りのパスへ変換し、標準アイコンブロックから選択可能に。
- LucideのISC・Feather由来アイコンのMITライセンスと来歴を同梱。
- アイコン名は英語のまま維持。既存コレクションの識別子と保存済み設定を保持。
- 更新前に設定を保存済みの場合、Lucideは設定画面で有効化して利用。

## 1.0.0

- WordPress 7.1以降の標準アイコンライブラリへ3コレクションを追加。
- Feathericon 254件、Font Awesome Free Solid/Regular 2,274件、Material Symbols Outlined 4,153件をオフラインで同梱。
- Settings APIによる有効・無効設定と登録集計を追加。
- SVG変換・安全性検証・描画比較・来歴とライセンスの管理を追加。
- `od_icon_collection_collections`で外部コレクションを追加可能。
- 通常の無効化では設定を保持し、アンインストール時に設定だけを削除。

## 0.0.0

- wp-env、WPCS、翻訳、GitHub更新、配布ZIPの開発基盤を準備。
