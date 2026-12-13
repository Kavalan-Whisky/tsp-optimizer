# 路線最佳化 (tsp-optimizer)

TSP 啟發式演算法競賽：最近鄰居、2-opt、模擬退火、基因演算法；5–60 城市、隨機／台灣城市預設／點按新增、動畫競賽、長度比較圖表、MST 下界參考。

- 單一 `index.html`，零外部相依，zh-Hant UI，行動優先響應式。
- 啟發式方法不保證最佳解；距離為平面示意單位，台灣位置為約略投影。
- `window.__app` 暴露核心邏輯（`tourLength`、`twoOpt`、`simulatedAnnealing`、`geneticAlgorithm`、`mstLength` 等）供測試。
