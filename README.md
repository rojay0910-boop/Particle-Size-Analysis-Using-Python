# Pythonによる粒子画像処理と粒径測定精度の統計的評価

## 1. Overview（概要）

本プロジェクトでは、PythonおよびOpenCVを用いて模擬粒子画像を生成し、画像処理による粒子の検出、面積測定および等価円直径の算出を行う。

ノイズ強度や粒子の重なり度合いなどの画像条件を段階的に変化させ、粒径測定精度への影響を統計的に評価する。

さらに、重なり合う粒子に対してWatershed法を適用し、粒子の分離性能および分離後の粒径測定誤差を検証する。

## 2. Experimental Design（実験設計）

本プロジェクトは、以下の3段階の実験で構成される。

| 実験 | 画像条件 | 検証目的 |
|---|---|---|
| Experiment 1 | 粒子の重なりなし・ノイズなし | 基本的な粒径測定誤差の評価 |
| Experiment 2 | 粒子の重なりなし・ノイズあり | ノイズ強度が粒径測定精度に及ぼす影響の評価 |
| Experiment 3 | 粒子の重なりあり・ノイズなし | Watershed法による粒子分離性能および分離後の測定精度の評価 |

## 3. Technologies & Methods（使用技術および分析手法）

### 3.1 使用言語・ライブラリ

| 使用技術 | 用途 |
|---|---|
| Python | 画像処理、データ処理および統計解析 |
| OpenCV | 模擬粒子画像の生成、二値化、輪郭抽出、粒子分離 |
| NumPy | 配列操作、乱数生成、数値計算 |
| Pandas | 実験結果の集計およびデータ分析 |
| Matplotlib | 測定結果および誤差の可視化 |
| Seaborn | ヒートマップによる実験結果の可視化 |
| Jupyter Notebook | 実験、分析および結果の記録 |

### 3.2 模擬粒子画像の生成（Synthetic Image Generation）

真値が既知の模擬粒子画像を生成し、画像処理による測定値と真値を比較することで、測定精度を定量的に評価する。

実験条件として、以下のパラメータを設定した。

- 粒子半径（Particle Radius）
- ガウシアンノイズの標準偏差（Noise Standard Deviation）
- 粒子間の中心距離（Center Distance）
- 距離変換画像に対する閾値比率（Threshold Ratio）

これらの条件を段階的に変化させ、粒径測定精度および粒子分離性能への影響を検証する。

### 3.3 画像処理手法（Image Processing Methods）

| 処理手法 | OpenCV関数 | 処理目的 |
|---|---|---|
| 円形粒子の生成 | `cv.circle()` | 真の粒径が既知の模擬画像を生成 |
| 二値化 | `cv.threshold()` | 粒子領域と背景領域の分離 |
| 輪郭抽出 | `cv.findContours()` | 粒子輪郭の検出 |
| 輪郭面積の算出 | `cv.contourArea()` | 粒子面積の測定 |
| 膨張処理 | `cv.dilate()` | Watershed法における背景領域の推定 |
| 距離変換 | `cv.distanceTransform()` | 粒子内部の距離情報の取得 |
| ラベリング | `cv.connectedComponents()` | 前景領域の識別およびマーカーの生成 |
| Watershed法 | `cv.watershed()` | 重なり合う粒子の分離 |

### 3.4 粒径測定方法（Particle Size Measurement）

抽出された粒子領域の面積を基に、等価円直径（Equivalent Circular Diameter：ECD）を算出する。

粒子面積の測定には、実験条件に応じて以下の方法を用いる。

- 輪郭に基づく面積算出（Contour Area）
- 粒子領域内の画素数に基づく面積算出（Pixel Counting）

等価円直径は、測定された粒子面積と同じ面積を持つ円の直径として定義する。

$$
D_{eq}=2\sqrt{\frac{A}{\pi}}
$$

ここで、

- $A$：測定された粒子面積（px²）
- $D_{eq}$：等価円直径（px）

算出された等価円直径と模擬粒子の真の直径を比較し、測定誤差を評価する。

### 3.5 評価指標および統計解析（Evaluation Metrics & Statistical Analysis）

粒径測定精度および粒子分離性能を評価するため、以下の指標を用いる。

| 評価指標 | 評価目的 |
|---|---|
| Bias（個々の測定誤差） | 真値に対する測定値の過大・過小評価の確認 |
| ME（Mean Error） | 測定誤差の平均的な方向および大きさの評価 |
| MAE（Mean Absolute Error） | 測定誤差の絶対的な大きさの評価 |
| Marker Count | Watershed法の初期マーカー領域数の確認 |
| Detected Count | 検出・分離された粒子数の確認 |
| Separation Success / Failure | 粒子分離の成否の判定 |

測定誤差は以下の式により算出する。

**Bias（個々の測定誤差）**

$Bias_i=D_i-D_{true,i}$

**Mean Error（ME）**

$$
ME=\frac{1}{n}\sum_{i=1}^{n}(D_i-D_{true,i})
$$

**Mean Absolute Error（MAE）**

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|D_i-D_{true,i}|
$$

また、実験結果をグラフやヒートマップによって可視化し、ノイズ強度、粒子間の中心距離および閾値比率が測定精度や粒子分離性能に及ぼす影響を分析する。

