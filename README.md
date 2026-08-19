# ComfyUI ALL-in-ONE MiniMax H3

![Status: Beta](https://img.shields.io/badge/status-beta-orange)
![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)

一個節點，完整的 MiniMax H3 影片流程。

不需要建立節點圖、不需要連線，也不用在十幾個自訂節點套件中尋找正確工作流。選擇模式、輸入提示詞或參考素材，按下 **產生**，其餘交給節點處理。

## 模式

| 模式 | 功能 |
|------|--------------|
| **圖片** | 透過 H3 Studio 產生靜態圖片：文字轉圖片、圖片編輯或參考混合（最多 9 張參考圖） |
| **T2V** | 使用原生音訊的文字轉影片（fl2va 模型） |
| **I2V** | 將首幀動畫化，也可以變形至末幀 |
| **R2V** | 由參考圖片／影片／音訊驅動片段（ref2va 模型） |
| **音訊驅動** | 你的音訊軌作為配樂，並驅動嘴型動作（口型同步） |
| **關鍵影格** | 在任意影格位置固定靜態圖片 |
| **延伸影片** | 無縫延續既有影片 |
| **動作上下文串接** | 使用 H3 Motion Context 串接多個片段（潛在路徑，不重新編碼） |
| **放大** | RTX／SeedVR2 影片超解析度介面 |

## 螢幕截圖

**模式**－在 R2V、T2V、T2I、I2V、音訊驅動、關鍵影格、延伸影片與串接之間切換。

![ALL in ONE MiniMaxH3 — T2V tab](assets/R2V2.png)

**即時預覽**－取樣時即時預覽影片。

![ALL in ONE MiniMaxH3 — demo](assets/liveprev.gif)

**歷史紀錄**－可搜尋、重用提示詞，並逐筆預覽。

![歷史紀錄](assets/history.png)

**媒體庫**－集中管理所有輸出：內嵌預覽、加入最愛、開啟資料夾、刪除與 RTX 放大介面。

![媒體庫](assets/library.png)

**設定**－主題強調色、音效與模型。

![設定](assets/settings2.png)

## 需求

T2V、I2V 與 R2V 只需要 ComfyUI 核心。其他可能需要的模型與選用自訂節點套件，都列在 **[requirements/REQUIREMENTS.md](requirements/REQUIREMENTS.md)**。

## 安裝

```bash
# 在 ComfyUI/custom_nodes/ 內執行
git clone https://github.com/LeonQ8/ComfyUI-ALLinONE-MinimaxH3.git
```

重新啟動 ComfyUI，接著雙擊畫布並搜尋 **ALL in ONE MiniMaxH3**。

## 相容性

本節點是依固定版本組合（ComfyUI 版本、自訂節點提交版本、模型檔案）開發與測試。完整資訊列在 **[COMPATIBILITY.md](COMPATIBILITY.md)**；更新任何項目後若渲染失敗，請先從這裡開始排查。

## 致謝

- 「一個節點」的概念與介面設計：Ján－[one-node-flux-2-klein](https://github.com/yanokusnir-ai/one-node-flux-2-klein) 與 [one-node-gemma-4](https://github.com/yanokusnir-ai/one-node-gemma-4)
- 串接／關鍵影格／延伸影片的連線：由 seitanism 開發的 [ComfyUI-H3-Motion-Context-MultiRef](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef)
- 基礎圖：Comfy-Org 官方 MiniMax H3 原生工作流
- Turbo 預設：ComfyUI-MiniMax-H3-Turbo 套件
- 圖片模式：[ComfyUI-MiniMax-H3-Studio](https://github.com/thaakeno/ComfyUI-MiniMax-H3-Studio)，作者 thaakeno

## 支援

本節點目前仍是 **Beta** 版本；若遇到問題，請[提交 issue](https://github.com/LeonQ8/ComfyUI-ALLinONE-MinimaxH3/issues)，這是最快的修復方式。

如果這個節點幫你省下幾個小時的節點圖整理時間，歡迎請作者喝杯咖啡。<3

<a href="https://ko-fi.com/leonq8" target="_blank"><img height="36" style="border:0px;height:36px;" src="https://storage.ko-fi.com/cdn/kofi5.png?v=3" border="0" alt="在 ko-fi.com 請作者喝杯咖啡" /></a>

## 授權

GPL-3.0－詳見 [LICENSE](LICENSE)。
