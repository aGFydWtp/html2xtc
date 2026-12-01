# サードパーティ・ソフトウェアに関する表示

本プロジェクト（html-to-xtc）は **Xteink 社とは無関係な非公式ツール**です。Xteink・X3 は各権利者の商標であり、本プロジェクトはそれらの権利者による承認・提携・保証を受けていません。

本リポジトリ自体のコードは [GNU AGPL-3.0-or-later](LICENSE) です。リポジトリにはサードパーティのソースコード本体は含まれませんが（ビルド時に適用するパッチファイル内の変更対象箇所の diff 引用を除く）、Docker イメージのビルド時・実行時に以下のソフトウェアを取得・使用します。**この Docker イメージを第三者に配布する場合**（レジストリでの公開、イメージファイルの受け渡し、変換サーバー一式の納品などを含む）は、以下の各ライセンスの条件（ライセンス本文・著作権表示・対応ソースの提供等）に従う必要があります。サーバー上で実行し変換結果のみをネットワーク越しに提供する現在の形態では、GPL-3.0 のいう「convey」には通常該当しません（ネットワーク条項を持つ AGPL-3.0 の PyMuPDF については下記の項を参照）。

## xtctool

- リポジトリ: https://github.com/chazeon/xtctool
- 使用コミット: `d7bff34ff835889e158ca8ff2253de06a3e825cf`（2026-07-17 検証）
- ライセンス: リポジトリの `LICENSE` ファイルは **GPL-3.0**。ただし同コミットの `pyproject.toml` は `license = {text = "MIT"}` と宣言しており、両者は矛盾している。本プロジェクトでは保守的に **GPL-3.0 として扱う**。
- 利用形態: `converter/Dockerfile` のビルド時に上記コミットを clone し venv へ `pip install --no-deps`（extras: `[performance,markdown]`）。依存パッケージは事前に [converter/requirements.lock](converter/requirements.lock) からバージョン・ハッシュ固定でインストールされる。実行時はコンテナ内で CLI として subprocess 起動する（`converter/app.py`）。本リポジトリに xtctool のコード本体は含まれない（ビルド時パッチ `converter/xtctool-*.patch` に変更対象箇所の diff 引用が含まれる）。
- ビルド時に加えている変更:
  - `pyproject.toml` の `[tool.hatch.build.targets.wheel.force-include]` セクション（2 行）を `sed` で削除している。新しめの hatchling が `packages = ["xtctool"]` と重複する include を拒否するための、パッケージング設定のみの変更。
  - [converter/xtctool-packbits.patch](converter/xtctool-packbits.patch) を `git apply` で適用し、`xtctool/core/xtg.py` の `_encode_bitmap` を `np.packbits` ベースの実装に置換している（出力バイト列は不変のままエンコードを高速化する改変。詳細はパッチファイルのヘッダコメント参照）。
  - [converter/xtctool-chapters.patch](converter/xtctool-chapters.patch) を `git apply` で適用し、`xtctool/core/xtc.py` と `xtctool/cli/convert.py` に章（目次）情報の書き込みと読み取りの経路を加えている（詳細はパッチファイルのヘッダコメント参照）。
  - [converter/xtctool-pymupdf.patch](converter/xtctool-pymupdf.patch) を `git apply` で適用し、`xtctool/utils/pdf.py` の `import fitz` を `import pymupdf as fitz` に置き換えている（PyMuPDF 2.x で `fitz` が非推奨エイリアスになったための互換対応。動作は不変）。
  - **改変後のソースは本リポジトリ（パッチ + pin コミット）から完全に再構成できる**ため、GPL-3.0 の対応ソース提供は本リポジトリの公開で満たされる。

## PyMuPDF

- https://pymupdf.readthedocs.io/ （xtctool の必須依存としてインストールされる）
- ライセンス: **AGPL-3.0 と Artifex 商用ライセンスのデュアルライセンス**。
- 利用形態: xtctool が内部で使用するほか、`converter/app.py` が PDF のメタデータ読み取りのために直接 import する。**改変せず**、そのまま使用している。
- 対応方針: FSF は一般に、ライブラリの import やリンクによって結合されたプログラムは「combined work」になり得るという立場を示しており、本サービスは `converter/app.py` が PyMuPDF を直接 import し、xtctool も PyMuPDF を直接依存に持つ。さらに権利者の Artifex は公式ライセンスページで、AGPL 版をサーバーベースのアプリケーションやサービスに組み込む場合はアプリケーション全体のソースを AGPL で開示する必要があるとの立場を明示している。本プロジェクトはこの保守的な解釈に沿い、**本リポジトリ全体を AGPL-3.0-or-later で公開している**。サービスの利用者は WebUI フッターのリンク（https://github.com/aGFydWtp/html2xtc）から、稼働版に対応するソースコードを取得できる（稼働版との対応関係はデプロイごとに記録する Git タグ / commit で示す。[README のライセンス節](README.md#ライセンス)参照）。イメージを第三者に配布する場合は、別途 AGPL-3.0 の条件（ライセンス本文と対応ソースの提供等）に従う必要がある。

## その他の依存関係

- xtctool の推移的依存（click、Pillow、numpy、requests、tqdm、numba、typst、jinja2 など）は、それぞれのライセンスに従ってビルド時にインストールされる。
- PyMuPDF 2.x の必須依存（onnxruntime〔MIT〕、networkx〔BSD-3-Clause〕、protobuf〔BSD-3-Clause〕、flatbuffers〔Apache-2.0〕、psutil〔BSD-3-Clause〕、PyYAML〔MIT〕、tabulate〔MIT〕、packaging〔Apache-2.0 / BSD-2-Clause〕）も同様にインストールされる。同じく必須依存の pymupdf4llm と pymupdf_layout は、PyPI 上ではメタデータだけのパッケージで、機能は PyMuPDF 本体に含まれる（ライセンスは上記 PyMuPDF の項に従う）。変換処理ではこれらを使わず、`import pymupdf` でも読み込まれない。全 pip 依存は [converter/requirements.lock](converter/requirements.lock) でバージョン・ハッシュとも完全固定しており、同じ Git リビジョンから再ビルドすれば稼働版と同一バージョンの依存構成が再現される（AGPL の対応ソースの再現性確保）。ただしビルド時依存（xtctool の PEP 517 ビルドに使われる hatchling 等の build-system.requires）は固定対象外で、将来のバージョン更新によりビルド自体が失敗する可能性は残る。
- Worker 側の npm 依存は [package.json](package.json) を参照。フロントエンド側の npm 依存（svelte、vite など。いずれも MIT）は [frontend/package.json](frontend/package.json) を参照。

本ファイルは網羅的なライセンス調査の結果ではない。イメージや成果物を配布する際は、その時点の依存関係で改めてライセンスを確認すること。
