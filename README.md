# Wazihwei MNDWI Time Series — S10 Creative Exploration

國立臺灣大學遙測與空間資訊分析  
第 13 週 S10／期末延伸分析獨立 repo

## 內容

| 路徑 | 說明 |
|---|---|
| `notebooks/Wazihwei_MNDWI_TimeSeries_S10_executed.ipynb` | 已執行版 notebook，含 MNDWI 時間序列輸出 |
| `notebooks/Wazihwei_MNDWI_TimeSeries_S10.ipynb` | 乾淨版 notebook，可重新執行 |

## 分析設定

- 研究區：新北市八里挖子尾紅樹林／河口濕地
- AOI：`[121.413, 25.160, 121.426, 25.171]`
- 指標：MNDWI = `(B3 - B11) / (B3 + B11)`
- 資料：Sentinel-2 L2A `COPERNICUS/S2_SR_HARMONIZED`
- 時間：`2020-01-01` 至 `2026-03-31`
- 事件標記：`2024-07-24` Typhoon Gaemi

## 結果

- 有資料月份數：`65`
- Sentinel-2 `B11` 是 20 m SWIR 波段。
- notebook 中時間序列 reduction 使用 `scale=100`，適合作為課堂延伸分析尺度；不描述為純 10 m 原生解析度產品。

## 備註

此 repo 專門放 S10 創意延伸分析，不混入 Week 13 本週核心作業繳交包。
