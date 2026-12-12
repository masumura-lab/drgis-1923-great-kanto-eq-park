# 関東大震災震災復興公園（東京市）

[災害復興GISデータアーカイブ](https://masumura-lab.jp/dr_gis/) のデータセットです。

- 最新版のダウンロード：[Releases](../../releases/latest)。常に `https://github.com/masumura-lab/drgis-1923-great-kanto-eq-park/releases/latest/download/<ファイル名>` で最新版を取得できます
- 解説ページ：https://masumura-lab.jp/dr_gis/datasets/drgis-1923-great-kanto-eq-park/
- 更新履歴：[CHANGELOG.md](CHANGELOG.md)

<!-- drgis:metadata:start -->
<!-- この範囲は metadata.yml から自動生成されます。直接編集せず、metadata.yml を直して `drgis.py meta` を実行してください。 -->

## データの概要

関東大震災からの復興事業で整備された公園と、既設の公園・準公園の区域を、『帝都復興事業圖表』（東京市役所, 1930）の図から作成したデータです。

国が施行した3つの復興大公園（隅田公園・浜町公園・錦糸公園）、東京市が施行した復興小公園、既設公園、準公園（神社境内など）を区分して収録しています。

復興小公園の現在の位置と概要は、別のデータセット「関東大震災復興小公園（東京市）」（drgis-1923-great-kanto-eq-smallpark）にポイントで収録しています。

| 項目 | 内容 |
|---|---|
| 対象災害 | 関東大震災（1923年） |
| 対象地域 | 東京市 |
| 対象時期 | 1923-1930 |
| 座標系（正本・GeoPackage） | EPSG:6668（GeoJSON は EPSG:4326） |
| 版 | 1.0.0 |
| 作成者 | 佐々木里菜（東京都立大学）、益邑明伸（東京都立大学） |
| ライセンス | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) |
| DOI | [10.5281/zenodo.25132396](https://doi.org/10.5281/zenodo.25132396) |

### ファイル

| ファイル | 内容 | ジオメトリ |
|---|---|---|
| `drgis-1923-great-kanto-eq-park.gpkg` のレイヤー `tokyo` / `drgis-1923-great-kanto-eq-park_tokyo.geojson` | 東京市 | Polygon |

## 元のデータ（出典資料）

- 東京市『帝都復興事業圖表』東京市役所, 1930（（公財）後藤・安田記念東京都市研究所 市政専門図書館所蔵、同館よりデータの提供を受けた）

## データ作成方法

（公財）後藤・安田記念東京都市研究所 市政専門図書館所蔵の『帝都復興事業圖表』のデータの提供を受け、公園の図を独自にジオリファレンスし、佐々木里菜が公園の区域をトレースした（2022年）。

2026年の移行時に、GISソフトが付けた列（FID・Shape_Leng・Shape_Area）を除き、区分の番号（category）に区分名（category_name）を加えた。

### 精度・利用上の注意

原図のジオリファレンスとトレースによる位置誤差を含む。

原図に名称が書かれていない区域は、公園名（name）を空欄としている。

同じ公園が複数の区域に分かれている場合がある（例：隅田公園）。

## 属性の定義

| 列名 | 型 | 説明 |
|---|---|---|
| `category` | 整数 | 公園の区分（1：復興大公園（国施行）、2：復興小公園（市施行）、3：既設公園、4：準公園） |
| `category_name` | 文字列 | 公園の区分名 |
| `name` | 文字列 | 公園名（原図に名称がない区域は空欄） |

## 関連情報

- 地図：[地図と振り返る関東大震災100年](https://experience.arcgis.com/experience/b200443172c240b1b14bac79fb8e386b)

## 引用

出典として「災害復興GISデータアーカイブ」と記載してください。論文等では CITATION.cff（GitHub の「Cite this repository」）または DOI を使ってください。

<!-- drgis:metadata:end -->
