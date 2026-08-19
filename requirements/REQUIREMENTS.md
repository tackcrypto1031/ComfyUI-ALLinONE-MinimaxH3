# 模型與自訂節點

**T2V、I2V 與 R2V 不需要額外元件**－它們使用的所有節點（H3 conditioning、sigma shift、取樣器、影片／音訊解碼、影片儲存）都隨近期 ComfyUI 提供。其他模式與預設會使用幾個社群套件；請透過 ComfyUI-Manager（搜尋套件名稱）只安裝你會使用的套件，然後完整重新啟動 ComfyUI 並強制重新整理瀏覽器（`Ctrl+F5`）。

## 模型

來自 [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3) 的官方 MiniMax H3 檔案，請放入標準的 `ComfyUI/models/` 資料夾：

| 檔案 | 資料夾 |
|------|--------|
| `minimax_h3_fl2va_pruned_int8_convrot.safetensors` | `diffusion_models/` |
| `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | `diffusion_models/` |
| `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `text_encoders/` |
| `minimax_h3_video_vae_fp16.safetensors` | `vae/` |
| `minimax_h3_audio_vae_fp32.safetensors` | `vae/` |

## 自訂節點

### 依模式

| 模式 | 所需套件 |
|------|----------------|
| T2V／I2V／R2V | —（只需要 ComfyUI 核心） |
| 音訊驅動 | [comfyui-vrgamedevgirl](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl) |
| 關鍵影格 | [ComfyUI-H3-Motion-Context-MultiRef](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef) |
| 延伸影片 | [ComfyUI-H3-Motion-Context-MultiRef](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef) |
| 串接 | [ComfyUI-H3-Motion-Context-MultiRef](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef) |
| 放大－RTX VSR | [Nvidia_RTX_Nodes_ComfyUI](https://github.com/Comfy-Org/Nvidia_RTX_Nodes_ComfyUI)（僅限 NVIDIA RTX GPU） |
| 放大－SeedVR2 | [ComfyUI-SeedVR2_VideoUpscaler](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler) |
| 圖片 | [ComfyUI-MiniMax-H3-Studio](https://github.com/thaakeno/ComfyUI-MiniMax-H3-Studio) |

### 依品質預設（設定 → 品質）

| 預設 | 所需套件 |
|--------|----------------|
| Turbo | [ComfyUI-MiniMax-H3-Turbo](https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo) ＋ Turbo LoRA（如下） |
| 快速 | [ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton) |
| 平衡 | [ComfyUI-SolAttn_triton](https://github.com/kijai/ComfyUI-SolAttn_triton) |
| 高品質 | [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)（SageAttention） |
| 原生 | —（只需要 ComfyUI 核心） |

每個加速器也都有「品質」下拉選單中的啟用／停用晶片（SolAttn／SageAttn／Kitchen）；可以任意混搭，預設標籤會切換為 **自訂**。停用的加速器不會寫入工作流，因此不必安裝對應套件。

**Comfy Kitchen**（`pip install comfy-kitchen`，接著重新啟動 ComfyUI）是 ComfyUI 自己的 int8 注意力後端。偏好此方案時可用它取代 SageAttention：Kitchen 晶片可單獨使用或與 SolAttn 搭配，但不能與 SageAttention 同時使用；開啟其中一個會關閉另一個。未安裝套件時，晶片會停用並顯示提示。CUDA wheel 需要 r580 或更新版本的 NVIDIA 驅動；沒有套件時節點會回退至 PyTorch 注意力。

**不儲存時的預覽**（關閉自動儲存）：[ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite)

**即時預覽**（影片下方的切換按鈕）：[ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)，以及放在 `ComfyUI/models/vae_approx/` 的 `taeh3.safetensors`（[Kijai/MiniMax-H3-TAE](https://huggingface.co/Kijai/MiniMax-H3-TAE)）。由 KJNodes Model Preview Override 提供：取樣時片段會在預覽框播放。切換按鈕旁的品質下拉選單可選擇快速、平衡或詳細預覽，在預覽流暢度與產生速度之間取捨。可用於所有影片模式，但 Turbo 預設與圖片模式除外。檔案可以放在 `vae_approx` 的子資料夾，請在設定的「即時預覽解碼器」中選取。已在 ComfyUI 0.33 測試。

**圖片模式提示詞**：遵循 H3 Studio 結構，以 `summary:` 行描述目標，以 `detailed_description:` 描述完整場景。請將參考素材命名為 `@Image1`、`@Image2`，並為每張圖指定清楚用途（身分、姿勢、風格、服裝）。編輯是對來源圖片進行語意重生成，不是像素修補；請描述要改變的內容，不要期待完美去背。探索分頁內建文字轉圖片、圖片編輯與參考混合範本。

**圖片模式模型**：除了平常的 H3 檔案外，H3 Studio 的提示詞機制還需要兩個放在 `ComfyUI/models/text_encoders/` 的小型 Qwen3.5 模型：

| 模型 | 下載 |
|-------|----------|
| `qwen3.5_2b_bf16.safetensors` | [Comfy-Org/Qwen3.5](https://huggingface.co/Comfy-Org/Qwen3.5/resolve/main/text_encoders/qwen3.5_2b_bf16.safetensors) |
| `qwen3.5_4b_bf16.safetensors` | [Comfy-Org/Qwen3.5](https://huggingface.co/Comfy-Org/Qwen3.5/resolve/main/text_encoders/qwen3.5_4b_bf16.safetensors) |

**圖片模式的 LightX LoRA**（只有 LightX 取樣設定檔需要，基礎設定檔不需要）。將檔案放入 `ComfyUI/models/loras/`，節點會在產生前檢查：

| 設定檔 | LoRA 檔案 |
|---------|-----------|
| LightX v1.0 FL2VA 8 步 | [官方完整版](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors) 或 [Kijai rank 24](https://huggingface.co/Kijai/MiniMax-H3_comfy/resolve/main/loras/minimax_h3_fl2v_lightx2v_turbo_8step_v1.0_resized_avg_rank_24_bf16.safetensors) |
| LightX v1.0 FL2VA 4 步 | [Kijai rank 31](https://huggingface.co/Kijai/MiniMax-H3_comfy/resolve/main/loras/minimax_h3_fl2v_lightx2v_turbo_4step_v1.0_768p_resized_avg_rank_31_bf16.safetensors) |
| LightX v0.1 ER-SDE／SA-Solver | [Kijai rank 21](https://huggingface.co/Kijai/MiniMax-H3_comfy/resolve/main/loras/minimax_h3_fl2v_lightx2v_turbo_4step_v0.1_comfy_resized_avg_rank_21_bf16.safetensors) |
| LightX v0.1 REF2V（參考混合） | [Kijai rank 20](https://huggingface.co/Kijai/MiniMax-H3_comfy/resolve/main/loras/minimax_h3_ref2v_lightx2v_turbo_4step_v0.1_resized_avg_rank_20_bf16.safetensors) |

**Turbo LoRA**（Turbo 預設使用）：從 [larryvrh/MiniMax-H3-Turbo-Lora](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora) 下載 `minimax_h3_turbo_v4_step600_ema.safetensors`，放入 `ComfyUI/models/loras/`。

> **看到「找不到節點」？** 代表缺少上方表格中的套件。最常見的是：
> - `Audio Drive` 節點 → 安裝 **comfyui-vrgamedevgirl**
> - 延伸影片／串接／關鍵影格節點 → 安裝 **ComfyUI-H3-Motion-Context-MultiRef**
>
> 請透過 ComfyUI-Manager 安裝，完整重新啟動 ComfyUI，再強制重新整理瀏覽器。
