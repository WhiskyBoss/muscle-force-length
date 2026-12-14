# 肌肉力量模型 Muscle Force–Length

Hill 型肌肉模型：活化動力學（一階追隨神經興奮）× 力–長度 × 力–速度（含被動彈性力與羽狀角），驅動單一肘關節。使用者調節主動肌／拮抗肌興奮，協調前臂穩定停在目標角度區間。

## 功能
- 主動肌／拮抗肌神經興奮、負重、Fmax、目標角度、羽狀角控制，擾動與計分
- 肘關節動畫（肌肉粗細隨活化）、力–長度曲線、力–速度曲線、力–長度–速度曲面熱圖
- 單肌肉探測（長度／速度／活化 → 主動＋被動力分解）
- 單一自包含 `index.html`，零外部相依，`window.__app` 暴露純函數（hillForce / activeForceLength / passiveForce / forceVelocity / activationStep / stepSimulation 等）

## 免責聲明
非營利教育用途，教學示意模型；非醫療建議。參數為示意值，不能取代專業醫療、復健或訓練評估。
