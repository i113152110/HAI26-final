# 庭院住宅漫遊 Courtyard House Walkthrough

以 Blender 建模、匯入 Unreal Engine 5 製作的庭院住宅，可第一人稱自由走動、開關門、拉窗簾、切換天氣。期中報告作品。

A first-person walkthrough of a courtyard house, modelled in Blender and built in Unreal Engine 5. You can walk around, open doors, draw the curtains and change the weather.

![screenshot](docs/screenshot1.png)
<!-- 截圖請放在 docs/ 資料夾，並修改上方檔名 -->

---

## 下載與執行 Download & Run

1. 到右側 **Releases**，下載最新版的 `CourtyardHouse_Win64.zip`（約 670 MB）。
2. 解壓縮到任意資料夾，路徑建議不要太深。
3. 執行 `CourtyardHouse_Win64\FinalProject.exe`。
4. 如果跳出缺少 DLL 或 VC++ 的訊息，請安裝 [Microsoft Visual C++ 可轉散發套件 (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)，再執行一次。

> Windows SmartScreen 可能顯示「Windows 已保護您的電腦」，點「其他資訊 → 仍要執行」即可。

## 操作方式 Controls

| 按鍵 | 功能 |
|---|---|
| W A S D | 移動 |
| 滑鼠 | 轉動視角 |
| 空白鍵 | 跳躍 |
| E | 靠近門時開門 / 關門（共 15 道門） |
| C | 拉開 / 拉上紗簾（客廳、主臥 A） |
| V | 拉開 / 拉上遮光簾（主臥 A） |
| 1 | 晴天 |
| 2 | 陰天 |
| 3 | 大霧 |
| 4 | 暴風雨 |
| 5 | 夕陽 |
| 6 | 夜晚 |
| 0 | 天氣自動輪播 |
| Alt + F4 | 離開 |

出生點在前院，往前走就是大門。浴室裡的門彼此很近，要站在門正前方再按 E。

## 系統需求 System Requirements

- Windows 10 / 11（64 位元）
- 支援 DirectX 12 的顯示卡，建議 NVIDIA RTX 2060 / AMD RX 6600 以上
- 記憶體 16 GB 以上
- 硬碟空間約 1 GB

## 製作 Built With

- **Blender**：建築主體建模
- **Unreal Engine 5**：材質、燈光（Lumen）、互動藍圖、天氣系統
- **Claude**：協作製作場景、藍圖與打包

## 素材授權 Asset Credits

場景中部分家具、材質和植物來自 Fab（含 Quixel Megascans），依 Fab 授權條款使用在打包後的成品中。本 repo 只提供打包好的執行檔，不含原始素材檔，也請勿把素材另外拆出來散布。

- JapaneseFurniture_Modern
- InfinityAssets 材質
- Nanite Plants Sample Collection
- Megaplant Library
- Quixel Megascans（混凝土、木板、碎石等材質）
- Archviz Corner Sofa、Three Drawer Nightstand 等 Fab 模型

---

## 上傳到 GitHub 的步驟（給作者自己看，可刪）

1. 在 GitHub 按右上角 **+ → New repository**，取名（例如 `courtyard-house`），選 Public，勾選 *Add a README*，建立。
2. 在 repo 頁面點 README 旁的鉛筆圖示，把這份內容貼上，按 **Commit changes**。
3. 截圖：在 repo 按 **Add file → Upload files**，上傳到 `docs/` 資料夾（檔名改成 `docs/screenshot1.png`），commit。
4. 執行檔：在 repo 右側點 **Releases → Create a new release**。
   - **Choose a tag** 輸入 `v1.0`，按建立。
   - 標題填 `v1.0`，說明可寫這版的內容。
   - 把 `CourtyardHouse_Win64.zip` 拖進下方附件區（單檔上限 2 GB），等上傳完成。
   - 按 **Publish release**。
5. 不要把 zip 直接 commit 進 repo：一般檔案上限是 100 MB，要用 Releases 上傳。
