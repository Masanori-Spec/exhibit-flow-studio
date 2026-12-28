# ExhibitFlowStudio｜架空展示の設営計画台帳

**開発版 v0.1.0・この配布ZIPの実Chromium受入検証待ち。**

矩形平面図、指定順の閲覧経路、固定版比較、撤去・配置の段階記録、引渡し・復元を一つのローカルアプリに統合。

[配布ZIP](ExhibitFlowStudio-v0.1.0.zip) · [English](README.md) · [SHA-256](SHA256SUMS) · [MIT](LICENSE) · [ZIP検証](verify_bundle.py) · [受入CI](.github/workflows/verify.yml)

## 試す

1. GitHubのCode→Download ZIPではなく上記配布ZIPを取得し、展開します。
2. 展開内の ExhibitFlowStudio ディレクトリで Python 3.11以降を使い次を実行。追加ライブラリ・アカウント不要。

       python -m exhibit.server

   同じコンピュータのブラウザで表示されたローカルURLを開く（既定 http://127.0.0.1:8794）。日英の詳細READMEは展開したディレクトリ内。
3. 平面図で展示物を選択、数値または図の座標から編集。閲覧順・始終点・模型幅を変更し、経路を確認。
4. 基準BASE・固定候補NEXTを比較。19→27歩ですが閲覧条件も変わることを明示。移動2・撤去1・追加1の差分で設営票を発行。
5. 旧展示物が残っている間は重なる配置先を記録不可。撤去・配置計6件を確認し、誤記録の最後の1件を訂正、完了で基準版を更新。CSV引渡し。
6. 履歴を検証し、JSONバックアップから別ワークスペースへの復元・過去状態からの分岐。

整数セル・矩形・四方向前面・模型幅1または3セルの有限モデルです。実寸、物理的搬送、避難、法令、実アクセシビリティ、現場安全性の判断は対象外。実際の作業を観測せず確認入力を記録。合成データのみ。実行時の外部通信・有料サービスなし。単一ローカル利用。

## 検証

ZIP、SHA256SUMS、verify_bundle.py のあるディレクトリから、存在しない展開先を指定。

    python verify_bundle.py ExhibitFlowStudio-v0.1.0.zip SHA256SUMS --self-test --extract verified
    cd verified/ExhibitFlowStudio
    python tools/package.py --verify
    python -m unittest discover -s tests -v
    node --check web/app.js

31ローカルテスト合格、独立距離行列700ケース＋意図的分断30、独立設営250組・1,995段階。開発版の公式Playwright Chromium実ブラウザ検証17項目を標準無料Ubuntu CIで予定。ローカルでは実行ファイル不在で起動失敗、実ブラウザ合格未確認。リポジトリのルートには配布ZIPと検証用ファイルのみを配置。詳細モデル・競合一次資料比較・検証記録はZIP内のdocs/を参照。
