# 自主研究與學習、Debug日誌
- **[點我回「README.md」](./README.md)**
- **[點我回「learning_log_1.md」](./learning_log_1.md)**


<a id="toc"></a>

## 目錄（點日期跳轉）

| 日期 | 內容摘要 |
|---|---|
| [12/29](#m12d29) | 影片：Digital Design and Computer Architecture(Spring 2025) L20 |
| [12/29](#m12d30) | 影片：Digital Design and Computer Architecture(Spring 2025) L21 |

---
<a id="m12d29"></a>

## 2026 年 12 月 29 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L20](https://www.youtube.com/watch?v=f4O6vcXCZx8&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=25)


## 關鍵知識/詞彙：
### 本堂課定位

承接 Lecture 19 的 GPU 基本概念（SPMD 程式模型、SIMT、warp、warp 層級 FGMT），這堂課處理兩件事：

1. GPU 的一個核心效能問題：**warp 內的 thread 走不同路徑（branch divergence）**，以及硬體上的改善方法
2. 真實 NVIDIA GPU 從 GTX 285 到 Blackwell 的演進

回顧兩個要點：


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8798ec21-0e8a-4907-b392-a5abe0d86590" />


* SPMD 是**程式模型**：每個 thread 做同一個程式，處理不同資料，執行時可以走不同的控制流程
* SIMD：單一指令流，每條指令指定多筆資料（`[VLD, VLD, VADD, VST], VLEN`）；SIMT：多條純量指令流（thread），由硬體動態分組成 warp（`[LD, LD, ADD, ST], NumThreads`）

---

### Branch Divergence（分支分歧）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/928b0608-49a1-4836-8452-ec7bc284d4ab" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5746a5fb-2a02-4147-89e3-4d8b138f9205" />

* 在 warp-based SIMD 中，每個 thread 都可以有條件分支，**不同 thread 可能走不同的控制流程路徑**（例：控制流程圖 A、B、C、D、E、F、G，同一個 warp 的 4 個 thread 在 B 之後分別走到 C、D、F）
* GPU 用 SIMD pipeline 來節省控制邏輯的面積，把純量 thread 分組成 warp；**當同一個 warp 內的 thread 分支到不同路徑，就發生 branch divergence**
* 本質上跟**條件式 / predicated / masked execution** 相同，可以回想上一週的 Vector Mask 與 Masked Vector Operations：兩條路徑要依序執行，每次只讓屬於該路徑的 thread 啟用

#### SIMD Utilization（SIMD 使用率）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/86856f82-26df-44c6-89ff-76600fa13998" />


* 定義：**執行有用運算（也就是屬於 active thread）的 SIMD lane 所占的比例**
* 分歧會讓某些 lane 在某一段時間閒置，使用率因此下降

#### 考題範例（ETH, 2022 年 8 月）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2e102d4e-65e2-4f4a-8a37-fa7e8ad3fb04" />


投影片附了一題 GPU 與 SIMD 的期末考題：

* 一個 warp 有 32 個 thread，GPU 有 32 條 SIMD lane
* 迴圈 `for (i = 0; i < 1024; i++)`，每個 thread 負責一次迭代；迴圈內有 `A[i] = B[i] * C[i]`、一個依條件執行的 `if` 區塊（內含 instruction 3 到 k+2），以及最後的 `C[i] = C[i] - 1`
* 第 (a) 小題：需要幾個 warp？每個 thread 做一次迭代，所以 `1024 / 32 = 32` 個 warp
* 後面的小題要問在不同條件下的 SIMD 使用率，投影片只放題目沒有解答，這份筆記不代解

---

### Dynamic Warp Formation / Merging（動態 warp 形成與合併）

#### 動機與想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e9415d73-2e29-4cd7-a774-79209ea23f1a" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d20b4fd6-7835-4efd-85e8-549d4eefae4f" />


* **每個 thread 彼此獨立**，所以如果有很多 thread，就能找到「目前在同一個 PC」的 thread，並動態把它們組成一個新的 warp
* 這樣能**減少分歧、提升 SIMD 使用率**
* 想法：分歧之後，**動態合併正在執行同一條指令（同一個 PC）的 thread**，用正在等待的 warp 形成新的 warp；只要走向每條路徑的 thread 夠多，就能形成滿的新 warp
* 參考：Fung et al., *Dynamic Warp Formation and Scheduling for Efficient GPU Control Flow*, MICRO 2007

#### 範例（Tor Aamodt 的投影片）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1688203f-29a8-4cfe-ad66-b8b4e03e62b0" />


* 兩個 warp x 與 y，各 4 個 thread，執行一張有分歧的控制流程圖（A 之後分到 B；B 之後分到 C、D、F；再合到 E、G）
* 圖中用 `x/1110`、`y/0011` 這類標記表示 warp x 與 y 在該 basic block 中各 thread 的啟用遮罩
* 執行時間線（每格代表一個 warp 在某個 basic block 的執行）：
  * Baseline：`A A B B C C D D E E F F G G A A`（16 格）
  * Dynamic Warp Formation：`A A B B C D E E F G G A A`（13 格）
* 節省的來源：在 basic block C、D、F 等位置，原本 x 與 y 各自只有部分 thread 啟用，動態形成「由 warp x 與 y 的 thread 混合而成的新 warp」之後，兩次執行可以併成一次

#### 硬體限制
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9c751447-9756-4b27-b616-b030ea79c2e8" />


* 問題：**能把任何一個 thread 彈性地搬到任何一條 lane 嗎？**
* 從投影片的圖來看：每條 lane 旁邊的暫存器儲存的是特定 thread ID 的暫存器（例如 lane 0 對應 thread 0、4、8...，lane 1 對應 1、5、9...）。投影片以問題形式提出，這個結構暗示 thread 與 lane 的對應是受限的，這就是「硬體限制了 warp 分組的彈性」

---

### Large Warps 與 Two-Level Warp Scheduling

* 論文：Narasiman, Lee, Shebanow, Miftakhutdinov, Mutlu, Patt, *Improving GPU Performance via Large Warps and Two-Level Warp Scheduling*, MICRO 2011

#### GPU 資源使用率不足的兩大原因
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e551d62e-cdc1-4f18-9a1f-0fe4910cdb7a" />


1. Branch divergence
2. **長延遲運算**（例如記憶體存取）

#### Two-Level Warp Scheduling（兩層式 warp 排程）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ae622605-3d10-4a2c-b5c4-4c47599cbebc" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e50b46c7-eb03-4423-9e96-b404f0aef0fc" />


* 問題：用 round-robin 排程 16 個 warp 時，所有 warp 差不多同時發出記憶體請求（Req Warp 0 到 Warp 15），結果是**所有 warp 一起計算、一起等記憶體、再一起計算**，等待期間沒有可做的事
* 解法：**把 warp 分成較小的群組（fetch group）排程**。投影片範例是 2 個 fetch group，每組 8 個 warp，採用兩層 round-robin：
  * 組 0 在計算時，組 1 的請求已經在記憶體系統中處理
  * 兩組的計算與等待時間錯開，**節省 cycle（Saved Cycles）**
* 結論：排程較小的 warp 群組，可以減少長延遲運算造成的停頓

#### Large Warps（大型 warp）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/988e85e5-0bf2-4e4c-a2a6-357d65c14bca" />


* 想法：**用更大的 warp 減少 branch divergence**，並在 decode 階段依遮罩把大 warp 動態拆成多個 sub-warp
* 範例：一個大 warp 的遮罩依各 thread 是否啟用，被拆成 sub-warp 0、1、2，每個 sub-warp 的遮罩都盡量是全 1，也就是更滿的 SIMD 執行

---

### NVIDIA GPU 實例與演進

#### 對照用語

| NVIDIA 說法 | 一般說法 |
|---|---|
| Stream processor | SIMD functional unit（lane） |
| Streaming Multiprocessor（SM） | Core |
| SIMT execution | 以 thread 程式模型在 SIMD 硬體上執行 |

#### GeForce GTX 285（2009 年代）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7b164d1e-fae1-4d3b-b2e2-eb89958ee851" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/25b04cb4-972a-45c6-9cc6-279b4c6a9476" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5fccf75e-d4d9-4f28-8d1f-24e07e5d2b6d" />


* 240 個 stream processor = **30 個 core x 每個 core 8 個 SIMD functional unit**
* 每個 core：
  * **64 KB** 儲存 thread context（暫存器）
  * **每 32 個 thread 為一組共用指令流（一個 warp）**，執行同一條指令
  * 最多 **32 個 warp** 以 FGMT 方式交錯執行
  * 最多可存放 **1024 個 thread context**
* 整片 GPU：30 個 core 共 **30,720 個 thread**（`30 x 1024`）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6b0b6ae4-7f24-45d5-b957-e98717abecab" />



#### Tesla V100（2017）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/48697c74-19b0-4855-9529-689f834776ca" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b21855fd-ed27-428b-82e3-5d849c033503" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/16c3b9ee-8089-40e5-8988-bac1f05b6380" />


* 5120 個 stream processor = **80 個 core x 64 個 SIMD functional unit**
* 新增 **Tensor Core**（為機器學習設計）
* 每個 core 的效能：15.7 TFLOPS 單精度、7.8 TFLOPS 雙精度、**125 TFLOPS 深度學習（Tensor cores）**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0be16a17-35d7-4fe5-8408-5f8644cf348f" />


**Tensor Core 微架構（Volta，研究論文提出的模型：Raihan, Goli, Aamodt, ISPASS 2019）**

* 每個 warp 使用 **2 個 tensor core**
* 每個 tensor core 含 **2 個 octet**：每個 tensor core 有 16 個 SIMD unit（每個 octet 8 個）
* **每個 tensor core 每 cycle 做一次 4x4 矩陣乘加（matrix-multiply and accumulate）**
* 與傳統 SIMD 的差異：**暫存器內容不是各 thread 私有，而是在 warp 內共享**

**補充：Edge TPU（Systolic Array for ML）**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d7e99383-ae4c-4cdc-99dc-ef35983093b5" />


* 投影片拿它跟 GPU 的 tensor core 做對照：Edge TPU 是 **64x64 的 PE array，2 TFLOP/s，4 MB 晶片內 buffer**，資料從 DRAM 經 buffer 進入 PE array，輸入 activation 與參數相乘得到輸出 activation
* 相關背景可回顧 17b 的 Systolic Array 筆記

#### A100（2020）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b89a6c5b-5ec3-42ed-bf4b-d34420e0caeb" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7b145c9f-43c3-4cc5-a6b9-41b6e1828f46" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7913dfdb-82ad-4a2e-a0d1-d4bfb548aef3" />


* 6912 個 stream processor = **108 個 core x 64**（完整晶片最多 128 個 core），40 MB L2 cache
* Tensor core 新增：**支援 sparsity（稀疏）**、新的浮點格式 **TF32**
* 每個 core 效能：19.5 TFLOPS 單精度、9.7 TFLOPS 雙精度、**312 TFLOPS 深度學習**

#### H100（2022）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7fd960e8-6d34-40bd-b6c2-7ec8c0caec88" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ca4aa0d9-9491-4baf-a3a9-4eadff3cca57" />


* 完整 GH100 有 **144 個 core**，60 MB L2 cache
* 效能（投影片標註為初步估計）：48 TFLOPS 單精度、24 TFLOPS 雙精度、**800 TFLOPS（FP16, Tensor Cores）**
* Tensor core 支援 FP8 等多種精度（投影片圖示：可分配 1 個 bit 給 range 或 precision，並支援多種累加器與輸出型態）

#### Blackwell B200（最新）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8cb1876e-c2a8-4631-a0b7-79d78c262f01" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b65e7f99-c2d2-4c43-9d1b-8b01da860d1c" />


* **160 個 SM**
* **8 TB/s HBM3e，最高 192 GB**
* 180 / 90 TFLOPS（FP32 / FP64）
* 投影片 p.38 的照片是 **GB200**，圖說寫著「兩顆 GPU、一顆 CPU、一張板子」（Image: NVIDIA）

#### 演進趨勢
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/54fd75b3-52d2-4b51-a5e2-944062a2e1ac" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8bf80c52-a5f1-4787-b043-75983212d93f" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8dc83cbf-430f-42e6-8b56-755fdf5384a4" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5fb7c7bc-4d89-42cd-a47e-ef6b0e3f7a9f" />


* 演進圖（GTX 285 2009 到 H100 2022）：**功能單元（stream processors）數量與 GFLOPS 都隨世代快速成長**，近年的 P100、V100、A100、H100 成長尤其明顯
* 搭配 Lecture 19 的資訊：電晶體數從 Volta 的 210 億成長到 Blackwell 的 2080 億，AI 模型大小十年成長約 70,000 倍，NVLink 讓更多 GPU 互連成單一大系統

---

### Food for Thought
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/92ea1d3a-3b54-4489-a315-7442f750b2f6" />


投影片留下的比較題：

* **GPU vs Systolic Arrays（vs FPGA）**：哪一個更適合機器學習？哪一個更適合影像/視覺處理？各自利用哪種並行性？取捨為何？
* 呼應這堂課的 Tensor Core 與 Edge TPU 對照，沒有給標準答案

---

### 計算系統的三個關鍵元件
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3adf3e43-c473-4062-8cec-d6f9ff341b10" />


* 依 von Neumann 等人 1946 年的論文：**Computation（運算）、Communication（通訊）、Storage / Memory（儲存）**
* 對應回「電腦是什麼」：處理（控制 + datapath）、記憶體（程式與資料）、I/O
* 這堂課接下來的主角是 **Memory**

---

### 現代晶片與系統有很大比例是記憶體
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/97cf9083-9555-4ef0-88a1-5f644046af02" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/50dfd5ea-992b-4e23-a8c5-22164b749ff8" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6ae5ea21-5e23-471a-b6b8-5d9640c7eff3" />


投影片用一系列 die 照片說明：晶片面積與系統中，記憶體占了很大比例。

| 例子 | 重點 |
|---|---|
| AMD Barcelona（2006） | 四個 core，每個 core 旁有 L2 cache，另有共享 L3 cache、DRAM controller 與 DRAM 介面 |
| Apple M1（2021） | 4 個高效能 Firestorm core + 12 MB L2、4 個高效率 core + 4 MB L2、8-core GPU、System Level Cache、16-core Neural Engine |
| Apple M1 Ultra 系統（2022） | 系統由 Storage、DRAM、大量 SRAM 組成 |
| Intel Pentium Pro（1995） | 多晶片模組：處理器晶片旁邊另有一顆 Level 2 cache 晶片 |
| Intel Pentium 4（2000） | die 上有大片 L2 cache |
| AMD Ryzen 5000（2020） | 8 核心 / 16 執行緒；L1 每核 32 KB、L2 每核 512 KB、L3 共享 32 MB |
| AMD 3D V-Cache（2021） | 在 8 核心 Zen 3 上再堆疊一顆 64 MB 的 L3 cache die，透過 **TSV（Through Silicon Vias）** 連接，L3 從 32 MB 增為 96 MB |
| IBM POWER10（2020） | 15 到 16 個核心、每核 8 個執行緒；L2 每核 2 MB、L3 共享 120 MB |
| NVIDIA Ampere（2020） | 128 個 SM；每個 SM 有 192 KB 的 L1 cache / scratchpad（可當 L1 與（或）scratchpad）；L2 共享 40 MB |
| Cerebras WSE（2019） | 40 萬個核心、18 GB 晶片內記憶體、9 PB/s 記憶體頻寬（對照最大 GPU TITAN V：211 億電晶體、815 mm2） |
| Cerebras WSE-2（2021） | 85 萬個核心、40 GB 晶片內記憶體、20 PB/s 記憶體頻寬（對照 Ampere GA100：542 億電晶體、826 mm2） |

**結論（p.25）**：系統的大部分資源都花在**儲存與搬移資料**上，但系統**仍然被記憶體卡住**。


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/882c325c-a8d5-4324-8094-7931ce522d32" />


---

### 記憶體對效能至關重要

#### 這門課裡已經一再看到記憶體的影響
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0ef629da-9062-4cbf-8c23-df9bcb73820f" />


* Pipeline 中與 load 相關的 stall（即使假設神奇的「1 cycle」記憶體）
* OoO 處理器中的 load/store 處理、OoO 對記憶體延遲的容忍
* VLIW 因長延遲記憶體運算而 stall、編譯器的 memory bank disambiguation
* SIMD 處理器需要很多 memory bank
* GPU 的暫存器檔案與高頻寬記憶體系統、現代 systolic array 的高頻寬記憶體
* 用 fine-grained multithreading 容忍記憶體延遲

#### 根本原因：運算被資料卡住（Computing is Bottlenecked by Data）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6111c917-6cb1-4718-9a07-b9870a4b5cd8" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a2cd0938-ebea-441e-931f-57c90355eabd" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0120b461-b6fb-46a3-9db1-2c31726cbc5c" />


* 重要的工作負載都是資料密集：ML/AI、基因體學、資料分析、資料庫、圖形分析等
* 它們需要快速且有效率地處理大量資料；資料量成長快，**產生的資料比我們處理得過來的還多**，而且我們想對更多資料做更複雜的分析
* 投影片圖：神經網路的記憶體需求（以 GB 計）在短短幾年內**增加約 4 個數量級**；總訓練運算量在 2 年內增加約 **1800 倍**

#### 應用面向
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fb4dda09-d937-4a09-8400-23a80433cdc6" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/607ff884-0dca-4b05-adbd-901145c0d7cd" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/75af14f1-88e1-4d0d-967b-1199e3f7c5e3" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ef691b62-ba5c-40aa-8e60-60f5cd7eeb36" />


* 受記憶體瓶頸影響的工作負載：In-memory databases、Graph/Tree processing、In-memory data analytics、Datacenter workloads
* Google 消費性裝置工作負載：Chrome、TensorFlow Mobile、VP9 影片播放與擷取，同樣是記憶體瓶頸
* **基因體學**：定序成本下降使基因體數量激增（The Economist 圖：2014 年 229,000、2015 年 422,000、2016 年 952,000、2017 年 1,620,000 個基因體被定序）；流程為 定序（產生數十億條短 read）、讀取對位（read mapping / alignment，對照參考基因體）、變異偵測、科學發現，其中 **read alignment 受記憶體瓶頸限制**

#### 效能面向
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7106ee43-1409-40e0-86e4-7da4bf10b024" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/943becc7-eec3-45c8-aea5-1406bf259104" />

* Richard Sites，**"It's the Memory, Stupid!"**（Microprocessor Report, 1996）：Alpha 團隊在 1988 年預估 25 年內每年約 32% 的效能成長，其中 10 倍來自時脈、10 倍來自多重指令發射、10 倍來自多處理器；他預期**未來十年記憶體子系統將成為微處理器唯一重要的設計議題**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1ee67839-7c28-4b0d-8d7e-e6d7ecf7f397" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/82bab387-53d6-4432-b7c3-3daa4db3bb02" />


* Runahead Execution（Mutlu et al., HPCA 2003；2021 年獲 HPCA Test of Time Award）：投影片圖顯示在 128 個 entry 的指令視窗下，執行時間中有很大一段是被 **L2 miss** 造成的 full-window stall


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/50ca6611-ff8a-44ee-8234-e955c1e55737" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e345ea4c-e6ed-4abd-91cc-a20c2aca89ff" />


* **Google 資料中心工作負載（Kanev et al., ISCA 2015）**：pipeline slot 的大部分落在 back-end bound，圖說指出**有一半的 cycle 花在等 cache**

---

### 記憶體對能耗至關重要

#### 資料搬移 vs 運算的能耗
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/074cce7a-0900-4581-a466-2a32d26cbed5" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8b2b452a-abe4-4915-bcef-e9c7cd17755f" />


* 投影片（Dally, HiPEAC 2015）標示：64-bit 雙精度運算約 20 pJ；256-bit 晶片內匯流排傳輸約 26 pJ 到 256 pJ；256-bit 存取 8 kB SRAM 約 50 pJ；高效率晶片外連結約 500 pJ；**DRAM 讀寫約 16 nJ**
* 結論：**一次記憶體存取消耗的能量，約是一次複雜加法的 100 到 1000 倍**（"Communication Dominates Arithmetic"）

#### 32-bit 運算能耗表（Han et al., EIE, ISCA 2016）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dc8b6f74-0d01-4db8-a65f-23d8b73a60c1" />


| 32-bit 運算 | 能耗（pJ） | 相對於整數加法 |
|---|---|---|
| ADD（整數） | 0.1 | 1 |
| ADD（浮點） | 0.9 | 9 |
| Register File | 1 | 10 |
| MULT（整數） | 3.1 | 31 |
| MULT（浮點） | 3.7 | 37 |
| SRAM Cache | 5 | 50 |
| DRAM | 640 | **6400** |

* 結論：**一次（DRAM）記憶體存取約消耗整數加法 6400 倍的能量**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/576554d9-41c4-4398-97f2-b9f5ec385089" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6015a5ed-81f4-4ec4-83fa-7d2df3d7d00c" />


#### 實際系統中的數字
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a29f71ad-f952-4a4a-8f33-8e16bfe89a66" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/613c7adc-4c33-49ba-a354-c81239d36924" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f9327d14-39f2-4769-85c7-8f58a1051a72" />


* Google 消費性裝置工作負載（Boroumand et al., ASPLOS 2018）：**62.7%** 的系統總能耗花在資料搬移
* Google 邊緣裝置神經網路模型（Boroumand et al., PACT 2021）：在大型 ML 模型中，**超過 90%** 的系統總能耗花在記憶體
* 因此有 **Processing in Memory（PIM）**：把運算搬到資料旁邊，達到更快、更省能（投影片引用 ETH 的新聞報導）

---

### 記憶體對可靠性、安全、安全性至關重要

#### 可靠性
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/54e03181-1c52-41bf-9cac-394f3cd992f8" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b00e5231-1423-4797-b979-1d22d6dcb885" />


* 資料來自 Facebook 全球所有伺服器（Meza et al., DSN 2015）：**隨著晶片密度（Gb）增加，伺服器的相對故障率上升**（圖上標註 "As memory capacity increases, system reliability reduces"）
* 該研究分析並建模了 Facebook 全伺服器群中發現的記憶體錯誤

#### 理解這些問題所需的測試設備
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4436543e-322b-4e76-8c1e-56d23f8c0088" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/577d4a3a-621d-47e4-be43-881dd57dd8f5" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4cb86715-9386-4abe-9d63-a23775504db7" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c16eb5b7-27ae-4095-bda1-059427c2461f" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/aa384a8c-fd54-4484-8cb1-12815b8696a9" />


* 用 **FPGA 為基礎的 DRAM 測試平台**：FPGA 板子加上溫度控制器與加熱器
  * SoftMC（Hassan et al., HPCA 2017，開源，已擴充支援 DDR4）
  * **DRAM Bender**（Olgun et al., TCAD 2023）：可精細控制 **DRAM 指令、時序參數（±1.5 ns）、溫度（±0.5°C）與電壓（±1 mV）**
  * 測試對象涵蓋 DDR3、DDR4、HBM2 晶片
* 以此完成的研究：Data retention（Liu et al., ISCA 2013）、Error mitigation for retention failures（Khan et al., SIGMETRICS 2014）、**RowHammer**（Kim et al., ISCA 2014）、Adaptive-Latency DRAM（Lee et al., HPCA 2015）、AVATAR（Qureshi et al., DSN 2015）

#### RowHammer 與安全
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/de316195-5e23-4b1a-8064-e6f2b1dd9267" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1bcaf746-7219-44e8-847f-08a37fe1b526" />


* 發現：**在大多數 DRAM 晶片上，可以可預測地誘發錯誤**（不用存取受害資料本身就能翻轉位元，論文標題 *Flipping Bits in Memory Without Accessing Them*）
* 一個**簡單的硬體失效機制，可以造成廣泛的系統安全漏洞**
* 實際攻擊：Google Project Zero 的研究者利用 RowHammer 漏洞取得 kernel 權限（Seaborn, 2015），即「**可以接管一個原本安全的系統**」

#### 小結：記憶體對運算至關重要的面向
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/488d46cc-3ab9-4c24-8624-5d5aecd71853" />


效能、能耗、可靠性、安全與安全性、成本、外型尺寸（form factor）、服務品質與可預測性（QoS）、永續性。

---

### 記憶體基礎

#### 程式設計師的視角
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/769da5fb-2661-4489-9332-3388a90e707b" />


* 記憶體對程式設計師而言只有兩個動作：**Store 與 Load**

#### 抽象：虛擬記憶體 vs 實體記憶體
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6772abb8-8af7-45d6-b476-1ffa0202ff26" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/005df5e4-4fc1-45b5-adbe-23c6afd54200" />


* 程式設計師看到的是**虛擬記憶體**，可以假設記憶體是「無限大」
* 現實中實體記憶體小得多；**系統（系統軟體 + 硬體合作）負責把虛擬位址對應到實體位址**，並對程式設計師透明地管理實體記憶體
* 優點：程式設計師不需要知道實體記憶體大小或親自管理，小記憶體看起來像大記憶體
* 缺點：系統軟體與架構更複雜，需要虛擬與實體位址空間之間的間接對應與映射
* 這是典型的**程式設計師 / (微)架構設計者取捨**
* 要自動管理小的實體記憶體，需要更大一層的儲存（backing store，即磁碟）；這堂課先忽略虛擬到實體的映射，只看實體記憶體系統

#### 理想記憶體（Ideal Memory）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/200e70c4-22a4-4e36-a352-b4081e7877f0" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f04b6189-e3f8-4741-ad4e-4aec22aa985a" />


* **零存取時間（延遲）、無限容量、零成本、無限頻寬（支援多個存取平行進行）、零能耗**
* 整體的「理想主義」：指令供應（零延遲、無限容量、零成本、完美控制流）、pipeline（無 stall、完美資料流、零週期互連、足夠功能單元、零延遲運算）、資料供應（零延遲、無限容量、無限頻寬、零成本）
* 現實與理想的落差，正是後面記憶體階層設計要處理的問題

---

### 記憶體陣列（Memory Arrays）

#### 怎麼儲存資料
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a8b5b197-4687-456d-bde6-1e9bf608b74c" />


| 技術 | 特性 |
|---|---|
| Flip-Flop / Latch | 很快，很貴（一個 bit 要幾十個電晶體） |
| SRAM（Static RAM） | 相對快，貴（一個 bit 要 6 個以上電晶體） |
| DRAM（Dynamic RAM） | 較慢；讀取與電荷洩漏會破壞內容，所以需要 refresh；因為有電容需要特殊製程；便宜（一個 bit 只要 1 個電晶體加 1 個電容） |
| 其他（Flash、硬碟、磁帶） | 慢很多，需要特殊製程，非揮發性，非常便宜 |

#### 陣列組織
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/de4114d6-690a-407a-89d0-bbc43ce323f9" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/96f48ac7-9977-4e23-af34-4ab29aba560e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/267b3f28-5636-4680-acd3-f91a38de56f0" />


* 目標：有效率地儲存大量資料；組成有記憶體陣列（存資料）、位址選擇邏輯（選一列）、讀出電路
* **N 個位址 bit、M 個資料 bit 的陣列：2^N 列（depth，字數）x M 行（width，字寬）**，陣列大小 = `2^N x M`
* 每個唯一的 N-bit 位址，可讀寫一個 M-bit 的值；所有值都能存取，但一次只能存取 M 個 bit（這個限制讓組織更緊湊）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ff292834-78fe-42d9-b7e4-107523f29006" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9c015663-8917-4e43-9880-10d996b40295" />


* 例：2 位址 bit、3 資料 bit 的陣列 = 4 列 x 3 行（位址 10 的資料是 `100`）；`1024-word x 32-bit` 陣列有 10 個位址 bit、32 個資料 bit

#### Wordline 與 Bitline
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5b80f2da-c4ca-4a7f-86fc-4e139d67e688" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5469d390-47ff-4b6c-8203-081ac7c7e892" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4e791f20-3d6c-43b5-92fd-4ae112a334cd" />


* 同一行（column）的儲存節點接到同一條 **bitline**
* **位址解碼器**（例如 2:4 decoder）只啟用**一條 wordline**，該列的內容就出現在輸出端
* 存取由 **access transistor（當作開關）** 連接位元儲存與 bitline，由 wordline 控制；DRAM 與 SRAM 的 cell 結構不同（DRAM 為一個電晶體加電容，SRAM 較複雜）

#### 建立更大的記憶體
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/54aea26a-81d6-4baf-89be-313b1af5ff85" />


* 問題：**大 = 慢**
* 想法：**把記憶體切成較小的陣列，再把這些陣列連到輸入/輸出匯流排**，也就是大記憶體是階層式的陣列結構
* DRAM 的階層：**Channel → Rank → Bank → Subarray → Mat**

#### 通用原則：Interleaving（Banking）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dda70b1a-9b26-409a-b828-157c5686774b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/237ce44b-2644-42ad-892f-eb919b063d86" />


* 問題：單一整塊大陣列存取慢，也無法同時處理多個存取
* 目標：降低存取延遲，並讓多個存取可以平行進行
* 想法：把整塊大陣列切成**多個可以獨立存取的 bank**（可在同一 cycle 或連續 cycle 存取）；每個 bank 比整個記憶體小，存取不同 bank 可以重疊
* **關鍵問題：如何把資料對應到不同 bank？（即如何跨 bank 交錯排列資料）**
* 回顧 Lecture 18 的 memory banking：各 bank 共用位址與資料匯流排，每 cycle 可開始並完成一次 bank 存取，只要 N 個存取都落在不同 bank 就能同時進行 N 個

#### 廣義記憶體結構
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3104de32-02b9-4f04-a9d1-8cd2abe629cd" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/07e8de34-e918-44a3-8723-a81701f9b08b" />


* 結構：Memory Controller 透過 channel 連接多個 rank，每個 rank 有多個 bank，bank 內再分 row 與 column，一次取出一條 cache line
* 延伸研究：Subarray-level parallelism（Kim et al., ISCA 2012）、Decoupled DMA（Lee et al., PACT 2015）

#### 前沿：3D 堆疊記憶體與邏輯
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/cdbe1413-4a65-4261-bfcb-513b5f17a0be" />


* 例：**Hybrid Memory Cube**：多層記憶體堆疊在一層邏輯電路上；另有其他「真正 3D」技術開發中

---

### DRAM 子系統：由上往下看
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d323cb3c-7c7e-4065-82c0-ab5f78a2cbec" />


階層（由大到小）：**Channel → DIMM → Rank → Chip → Bank → Row / Column**

#### Channel 與 DIMM
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c62e27be-dc10-44a1-85f1-c85cf3967717" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b5fb9438-f295-4641-952e-60ab1108949d" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2f5fcc50-c76c-4397-94b4-312c9e2c4747" />


* 處理器透過多條 **memory channel** 連到記憶體；每條 channel 上接有 **DIMM（Dual in-line memory module，雙列直插記憶體模組）**

#### Rank
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/104e771e-aa62-41df-b77e-1dbef013521f" />


* DIMM 的**正面與背面**各是一個 rank：**Rank 0（正面）、Rank 1（背面）**
* **一個 rank = 8 顆晶片的集合**
* Channel 上的訊號：位址/命令（Addr/Cmd）、**晶片選擇（CS <0:1>）** 用來挑選要存取哪一個 rank、64-bit 資料匯流排（Data <0:63>）

#### Rank 內的晶片
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/60e19aec-0330-4759-88fe-2be12dc466ba" />


* 一個 rank 的 8 顆晶片，**每顆晶片提供 8 個 bit**：Chip 0 提供 <0:7>、Chip 1 提供 <8:15>，一路到 Chip 7 提供 <56:63>，**合起來組成 64-bit 的資料 <0:63>**

#### 晶片內的 Bank
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/372343e1-f217-4a33-9dff-559f56273e0e" />


* 每顆晶片內有 **8 個 bank**（投影片圖），每個 bank 輸出 8 個 bit <0:7>，再經過多工器輸出到晶片的 <0:7>

#### Bank 內部
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3da578e7-b479-427f-8668-ae643c74ce5f" />


* 一個 bank 是一個二維陣列：投影片範例為 **32k 列（row 0 到 row 32k-1）**，**每列 2 kB**，每個 column 是 **1 B（8 bit）**
* 存取時，整列會先被讀進 **Row Buffer**，再從 row buffer 中依 column 選出 1 B 輸出

---

### 重點整理

* **Part A**：GPU 的 SIMT 讓 thread 可以走不同路徑，但同一個 warp 內的分歧會降低 SIMD 使用率；改善方式有 **動態 warp 形成/合併**（把同一個 PC 的 thread 重新組成滿的 warp）、**Large warps**、**Two-level warp scheduling**（避免所有 warp 同時卡在記憶體）。GPU 世代演進從 GTX 285 的 30 個 core、30,720 個 thread，到 V100 的 80 個 core 與 tensor core，再到 A100、H100、B200
* **Part B**：記憶體是整個系統的瓶頸，因為運算被資料卡住。記憶體同時決定**效能**（"It's the Memory, Stupid!"）、**能耗**（DRAM 存取約是整數加法的 6400 倍；大型 ML 模型超過 90% 的能耗在記憶體）、**可靠性**與**安全**（RowHammer）
* 記憶體本質是用「位址解碼器 + wordline/bitline 的陣列」組成；大記憶體因為慢，所以用 **階層式陣列 + banking/interleaving** 組織；DRAM 的實體階層是 **Channel、DIMM、Rank（8 顆晶片組成 64-bit）、Chip（8 個 bank）、Bank（列 x 行加 row buffer）**

---

[回目錄](#toc)

---
<a id="m12d30"></a>

## 2026 年 12 月 30 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L21](https://www.youtube.com/watch?v=f4O6vcXCZx8&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=25)


## 關鍵知識/詞彙：
### 複習：DRAM 子系統的階層（簡述）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c554ff94-6440-498f-b7b3-64dc410fc20b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2adc3a01-7daa-485f-8d5e-a5e9f42e6ad5" />


* 階層：**Channel → DIMM → Rank → Chip → Bank → Row / Column**
* 一個 DIMM 的正面與背面各是一個 rank；**一個 rank 由 8 顆晶片組成，每顆晶片提供 8 bit，合起來是 64-bit 資料匯流排**；`CS <0:1>` 選擇要存取哪個 rank
* 每顆晶片內有 8 個 bank；一個 bank 是 2D 陣列（投影片範例：32k 列、每列 2 kB、column 寬度 1 B），存取時整列先讀進 **row buffer**

---

### DRAM Bank 的操作（深入）

#### Row Buffer 的三種狀況
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/486cc058-868a-4acd-982e-905ff8a315d7" />


用位址序列說明：先存取 (Row 0, Column 0)、(Row 0, Column 1)、(Row 0, Column 85)，再存取 (Row 1, Column 0)：

| 狀況 | 說明 |
|---|---|
| Row buffer **Empty** | 第一次存取，row buffer 還沒有資料，要先把該列讀進 row buffer |
| Row buffer **Hit** | 後續存取同一列（Row 0）的其他 column，資料已經在 row buffer，直接用 column mux 選出 |
| Row buffer **Conflict** | 要存取不同列（Row 1），必須先處理 row buffer 目前那一列，再載入新的一列 |

* 這個「bank」的畫法只是**抽象**；內部其實是由許多 cell（電晶體與電容）與使其可被存取的其他結構組成

#### Bank 內部有 Sub-Bank（Subarray）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/06c5d4d0-552e-4233-9fe8-9b86bd4c184b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fa51953a-383d-44dc-b7ed-e4b8311ccb2d" />


* 投影片（Kim et al., ISCA 2012）：一個 32k 列的 bank，實作上被切成多個 subarray（圖中標示 Subarray 1 到 Subarray 64，每個 512 列），每個 subarray 有自己的 **local row-buffer**，再接到一個 **global row-buffer**
* 另一種視角（Seshadri et al., 2020）：邏輯抽象 vs 實體視角，實體上由許多 **MAT** 組成，搭配 global row decoder、wordline driver、column selection lines 與 global sense amplifiers

#### DRAM 設計的目標
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/61a99f6c-65a3-4ca6-822b-5406a5b0396f" />


成本、延遲、頻寬、並行性、功耗、能耗、可靠性、安全……（需要同時兼顧，彼此常常衝突）

---

### DRAM 電路層級：從 Cell 到 Chip
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b13a28fa-89bc-4616-af96-b510196956ae" />


#### Sense Amplifier（感測放大器）

* 結構：**兩個交叉耦合的反向器**，有一個 enable 訊號


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ed6e18f4-d44b-408c-bdb0-11f826db2f3c" />


* 有**兩個穩定狀態**：Logical "1"（上端為 VDD、下端為 0）與 Logical "0"（上端為 0、下端為 VDD）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9c6b61e3-cb3c-4da3-a2eb-fe3f2086bd36" />


* 運作：當兩端電壓有些微差異（例如上端電壓大於下端 `VT > VB`），它會把差異放大並**再生**成穩定的 0 或 1


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7a87643f-3a3d-4147-84d3-2f1bf76470f1" />


#### DRAM Cell
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/74295e72-3f11-4336-8fe2-ec2bd29f4c4f" />


* Cell 就是一個**電容**：空的狀態是 Logical "0"，充滿電的狀態是 Logical "1"
* 兩個問題：
  1. 電容很小，**無法直接驅動電路**
  2. **讀取會破壞狀態**（destructive read）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e7337731-232f-44d8-911e-6872aedd3a9b" />


* 因此要把電容接到 sense amplifier：連上之後，bitline 電壓變成約 ½VDD 加上一個很小的差值 δ，由 sense amplifier 放大成完整的 0 或 VDD，並同時把資料寫回 cell（恢復狀態）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/668035cd-6386-4fae-ba3a-c9930cbc2e2a" />


#### 從 Subarray 到 Chip
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/48e979c5-e223-4440-befd-b461f98d085e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6b21a993-a439-4c01-a994-93824b5c914b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/23fcf2e1-de3a-41f7-9db8-d0e4b0661e8a" />


| 層級 | 組成 |
|---|---|
| Subarray | Cell array + row decoder + **一排 sense amplifier（即 row buffer，投影片標示為 8 Kb）** |
| Bank | 多個 subarray，加上 **Bank I/O（投影片標示 64b）** |
| Chip | 多個 bank，透過**共用的內部匯流排**連到晶片的 I/O；對外的 memory channel 是 8 bit |

#### DRAM 操作的三個步驟
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0e6e6129-dd58-43b2-a3fd-20cfccd41142" />


1. **ACTIVATE Row**：啟用一列，把整列讀進 sense amplifier（row buffer）
2. **READ / WRITE Column**：在 row buffer 中選出 column 讀寫
3. **PRECHARGE**：把 bitline 預充電，準備下一次存取

---

### 範例：傳送一個 64B Cache Block
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d700fe7f-7c76-40ff-8ffc-42b96826c27d" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/af975f4b-6e46-4746-aaaa-937e07bc5860" />


* 一個 64B 的 cache block 對應到實體位址空間裡一段連續的位址，映射到某條 channel、某個 DIMM 的某個 rank
* 每次存取（例如 Row 0、Col 0）時，**rank 內的 8 顆晶片各提供 1 B，合起來每次 I/O 傳 8B**，透過 64-bit 資料匯流排送出
* 接著讀 Col 1，再傳 8B，如此重複
* 結論（投影片）：**一個 64B cache block 需要 8 個 I/O cycle 傳完，過程中依序讀取 8 個 column**

---

### 記憶體技術：SRAM 與 DRAM

#### DRAM（Dynamic RAM）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/42c871c8-7eb8-423f-8563-b08bb3197372" />


* 以**電容的充放電狀態**表示 1 或 0；一個 cell 是 **1 個電容 + 1 個 access transistor**
* 電容會透過 RC 路徑漏電，所以 cell 會隨時間失去電荷，**需要 refresh**
* 讀取是**破壞性**的，也要靠 sense amplifier 再生
* **Refresh**：DRAM controller 必須在允許的 refresh 時間內（數十毫秒）週期性地讀取每一列，把電荷恢復

#### SRAM（Static RAM）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b265182b-c0d7-4de2-b344-6c07e59ca53e" />


* 以**兩個交叉耦合的反向器**儲存一個 bit：回授路徑讓值在通電期間一直保持
* **4 個電晶體做儲存 + 2 個電晶體做存取 = 6T cell**

#### 記憶體 bank 的讀取流程（SRAM 與 DRAM 共通的前三步）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/05cebfe0-e983-4bac-be2c-e0163f9d03a9" />


1. 解碼 row address，驅動 word-line
2. 被選到的 bit 驅動 bit-line（**整列一起被讀出**）
3. 放大整列資料（SRAM 用差動感測；DRAM 用 flip-flop 式 sense amp 放大並再生）
4. 解碼 column address，選出該列的一部分送到輸出
5. 對 bit-line 做 precharge，為下一次存取做準備


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2bea35f5-debd-49fe-bd06-88cb11b21f5d" />


* SRAM 的延遲分析：**存取延遲主要由步驟 2、3 決定；cycle time 由步驟 2、3、5 決定**；步驟 2 的時間與 `2^m` 成正比，步驟 3 與 5 與 `2^n` 成正比；陣列取 `n ≈ m` 可使整體延遲最小


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6755bcc2-e54b-4285-9a5a-3c274b07aedb" />


* DRAM 位址分成 RAS（列位址）與 CAS（行位址）兩段

#### DRAM vs SRAM
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/33684044-ac0a-445d-b188-3e5b5d0d6197" />


| | DRAM | SRAM |
|---|---|---|
| 存取速度 | 較慢（有電容） | 較快（沒有電容） |
| 密度 | 較高（1T1C） | 較低（6T cell） |
| 成本 | 較低 | 較高 |
| Refresh | 需要（耗電、影響效能、需要額外電路） | 不需要 |
| 製程 | 需要把電容與邏輯做在一起 | 與邏輯製程相容（沒有電容） |

---

### 新興記憶體技術（簡述）

#### Phase Change Memory（PCM）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f47a6195-0415-4061-a279-9451387e7f3a" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bf0b4aaf-6d92-44e3-88e4-5820d08deb25" />


* 相變材料（硫族玻璃，chalcogenide glass）有兩種狀態：**非晶態**（光反射率低、電阻高）與**結晶態**（光反射率高、電阻低）
* PCM 是**電阻式記憶體**：高電阻代表 0、低電阻代表 1
* 主記憶體組織方式：**純 PCM 主記憶體**（需重新設計系統以容忍 PCM 缺點）或 **PCM + DRAM 混合**（要決定資料在兩者間如何分配與搬移）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4ba33964-4bfb-43b0-a50d-084b6e113821" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2ef850ce-2ba3-45f3-ac40-239f2e640b28" />


* 相關論文：Lee, Ipek, Mutlu, Burger, *Architecting Phase Change Memory as a Scalable DRAM Alternative*, ISCA 2009


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f4a1b736-8318-40fb-a88c-dbf26ae66505" />


* 實例：**Intel Optane Persistent Memory（2019）**，基於 3D XPoint 技術的非揮發主記憶體

#### DRAM vs PCM
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dd479322-77ad-47b9-8294-830ef8f3052e" />


| | DRAM | PCM |
|---|---|---|
| 存取速度 | 較快 | 較慢（加熱與冷卻的相變操作） |
| 密度與成本 | 密度較低（電容較難微縮），成本較高 | 密度較高（相變材料較容易微縮），成本較低 |
| Refresh | 需要 | 不需要 |
| 製程 | 成熟 | 較不成熟 |
| 揮發性 | 揮發（斷電資料消失） | **非揮發** |
| 寫入耐久度 | 沒有問題 | 有問題（一個 cell 寫了 N 次後就不能用） |
| 存取能耗 | 較低 | 較高 |

#### 電荷式 vs 電阻式記憶體
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b2ec2e5f-3579-4aa3-b83c-de9632a3afde" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b2b8c423-0fb2-403e-9179-f07a5f45ee5b" />


* **電荷式（DRAM、Flash）**：寫入是捕捉電荷 Q，讀取是偵測電壓 V
* **電阻式（PCM、STT-MRAM、memristor）**：寫入是用電流脈衝，讀取是偵測電阻 R
* 三種有潛力的電阻式技術：**PCM**（電流改變材料相態，電阻由相態決定）、**STT-MRAM**（電流改變磁極性，電阻由極性決定）、**Memristor / RRAM / ReRAM**（電流改變原子結構，電阻由原子間距決定）

#### Flash 與 SSD、PIM
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b673da83-e619-40ae-b0e9-11d1740a36a7" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5aa87b9e-482e-4790-8b10-8ed87470e8ca" />


* 投影片指出 Flash 曾經是至少二十年「令人懷疑」的新興技術；附上 SSD 控制器架構圖（host interface、compression、scrambler、ECC engine、DRAM manager 與 buffers、多條 channel 連接 Flash 晶片）
* 其餘（SSD 課程、PIM 教學影片與論文）只是補充連結，沒有技術內容

---

### 記憶體階層（Memory Hierarchy）

#### 現代系統中的記憶體階層
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b7aff643-b81d-4a7d-8e48-bb224d67c7e3" />


* 延續 20b 的 die 照片：AMD Barcelona（2006）、Apple M1（2021）與 M1 Ultra 系統（2022）、Intel Pentium Pro（1995，另一顆 L2 cache 晶片）、Pentium 4（2000）、AMD Ryzen 5000（8 核 / 16 執行緒，L1 每核 32 KB、L2 每核 512 KB、L3 共享 32 MB）、IBM POWER10（L2 每核 2 MB、L3 共享 120 MB）、NVIDIA Ampere（128 個 SM，每個 SM 192 KB L1 / scratchpad，L2 共享 40 MB）

#### 問題：理想記憶體的需求彼此對立
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6a789ca7-6423-495f-b919-f98be487d794" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/57b2c9bd-73f4-4dbf-983c-b832865a611f" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5ba1f476-d6c0-4fb4-8c89-a0205fad315f" />


* 理想記憶體：零延遲、無限容量、零成本、無限頻寬、零能耗
* **Bigger is slower**：越大，找到位置的時間越長
* **Faster is more expensive**：記憶體技術（SRAM、DRAM、SSD、硬碟、磁帶）越快越貴
* **Higher bandwidth is more expensive**：需要更多 bank、埠、channel、更高頻率或更快的技術

#### 各種記憶體裝置的比較（投影片表格，約 2023 年的取樣值，會隨時間改變）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f442cfa5-8d4a-4621-ad63-71e6741f2544" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4c22c879-6951-48f6-84d7-d930f13bcc2c" />

| 裝置 | 容量 | 延遲 | 每 MB 成本 | 每次存取能耗 | 每 byte 存取能耗 |
|---|---|---|---|---|---|
| SRAM（小容量） | 小於 1 KB | 低於 1 ns | 投影片未標 | 兩列 SRAM 合併標示：約 5 pJ | 兩列 SRAM 合併標示：約 1.25 pJ |
| SRAM | KB 到 MB | 約 1 ns | 小於 0.3 美元 | （同上，合併標示） | （同上，合併標示） |
| DRAM | GB | 約 50 ns | 小於 0.006 美元 | 約 40 到 140 pJ | 約 10 到 35 pJ |
| PCM-DIMM（Intel Optane DC DIMM） | GB | 約 300 ns | 小於 0.004 美元 | 約 80 到 540 pJ | 約 20 到 135 pJ |
| PCM-SSD（Intel Optane SSD） | GB 到 TB | 約 6 到 10 µs | 小於 0.002 美元 | 約 120 µJ | 約 30 nJ |
| Flash | GB 到 TB | 約 50 到 100 µs | 小於 0.00008 美元 | 約 250 µJ | 約 61 nJ |
| 硬碟 | TB | 約 10 ms | 小於 0.00003 美元 | 約 60 mJ | 約 15 µJ |

* 投影片提醒：能耗數值僅供參考，因為各研究的假設不同
* 還有尚未成熟的其他技術：FeRAM、MRAM、RRAM、STT-MRAM、memristor 等
* 對照（2011 年版本）：SRAM 小於 10 美元/MB、DRAM 小於 1 美元/MB、硬碟小於 1 美元/GB——價格隨時間改變，但「越大越慢、越快越貴」的趨勢不變


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/12922ccf-cf50-4354-ad74-ef0dc557878f" />


#### 為什麼需要記憶體階層
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/abc81874-9b39-4791-b52d-0bc1faf25cbe" />


* 我們同時想要**又快又大**，但單一層級的記憶體做不到
* 想法：**多層儲存，離處理器越遠越大、越慢**，並確保處理器需要的資料大多放在較快的層級


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/97722b67-36ac-4424-b540-35f66ae1fcb9" />


* 示意：**把你用到的東西搬到快而小的上層；所有東西都備份在大而慢的下層**。只要程式有好的參考局部性（locality of reference），記憶體看起來就會**像最快的那層一樣快、像最大的那層一樣大**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d5807053-3b88-456c-ab3f-4d56f5813684" />


* 階層：CPU（暫存器 RF）→ Cache → 主記憶體（DRAM）→ 硬碟；取捨涵蓋延遲、成本、容量、頻寬


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3293e89f-ceeb-42f4-94a5-7efd13452bc5" />


* 範例數字（Kim & Mutlu, 2014）：L1 cache 數十 KB、約 1 ns；L2 數百 KB、小於 5 ns；L3 數 MB、約 10 ns；主記憶體數 GB、約 100 ns

---

### 局部性（Locality）與快取基礎

#### 兩種局部性
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d5680e28-30ac-4ee8-ad77-2339e216f8ac" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/65bc4648-cbfc-4643-8bc4-968c531d1cc9" />


* **Temporal locality（時間局部性）**：剛做過的事，很可能很快再做一次
* **Spatial locality（空間局部性）**：做過某件事，很可能接著做在空間上相近或相關的事
* 程式中的表現：典型程式由迴圈組成
  * 時間：同一個記憶體位置在短時間內被重複參照
  * 空間：附近的記憶體位置在短時間內被參照，最明顯的例子是**指令記憶體參照（大多是循序、串流式）**與**陣列/向量的參照（常是串流式或固定間距）**

#### Caching 的兩個基本想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9efd1b6f-fa7c-48b0-a10c-3ca91a525d70" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/27ca19ca-3aeb-4605-804a-803caa0c6192" />


| 想法 | 做法 | 歷史對應 |
|---|---|---|
| 利用時間局部性 | 把最近存取過的資料放在**自動管理的快速記憶體（cache）** 中，預期同一位置很快會再被存取 | Wilkes（1965）：以一個快速的小記憶體作為較慢大記憶體的「slave」，使實務上的有效存取時間更接近快速記憶體的時間 |
| 利用空間局部性 | 把記憶體邏輯上切成**等大小的區塊（block）**，存取時把**整個區塊**抓進 cache，預期附近位置很快會被存取 | IBM 360/85：16 KB cache、64 byte block（Liptay, 1968） |


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6e0058d6-9710-4846-8879-b96c04ab99fa" />


* **書架比喻**：手上的書、桌上、書架、家中的箱子、倉庫的箱子。最近用過的書（例如正在修的課的書）傾向放在桌上，直到桌子放滿；書架上相鄰的書常在同一時間需要（前提是書架整理得好）

#### 在 Pipeline 中的 Cache
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4abd652f-4a60-4de4-9c43-ecd7cf8cacfe" />


* cache 需要與 pipeline 緊密整合，**理想上 1 個 cycle 就能存取**，這樣與 load 相依的運算才不會 stall
* 但高頻率 pipeline 下**無法把 cache 做大**，而我們又想要「大 cache + pipeline 設計」
* 解法：**Cache 階層**（Level 1 cache → Level 2 cache → 主記憶體）

#### 手動管理 vs 自動管理
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/560a8e33-374e-4c0c-b90d-4585a007d07a" />


| | 手動管理 | 自動管理 |
|---|---|---|
| 誰負責資料搬移 | 程式設計師 | 硬體，對程式設計師透明 |
| 優缺點 | 對大型程式太痛苦（1950 年代的 core 與 drum 記憶體就是如此） | 程式設計師輕鬆：不用知道 cache 多大、怎麼運作，也能寫出**正確**的程式（但想寫出**快**的程式就另當別論） |
| 現今仍使用的地方 | 嵌入式處理器的 scratchpad SRAM、GPU 的 shared memory、ML 加速器 | 一般 CPU 的 cache |

#### GPU 與 Cerebras 的 Scratchpad
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f7557787-d2c7-455c-9ecf-ad6c9962697e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2ec507c0-9cfc-47ac-b7e5-7b3f4d34949f" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4d711ad2-fab1-47f8-bc34-04e812d6d4a1" />


* GPU 的 L1 cache 與 scratchpad 可以彈性分配：Ampere（2020）有 128 個 SM、每個 SM 192 KB 可當 L1 和（或）scratchpad、L2 共享 40 MB；Hopper（2022）有 144 個 SM、每個 SM 256 KB、L2 共享 60 MB
* **Cerebras WSE**：400,000 核心、18 GB 晶片內記憶體、9 PB/s 記憶體頻寬；WSE-2：850,000 核心、40 GB、20 PB/s
* WSE 的記憶體是**高度平行、分散式的 scratchpad SRAM**，用 2D mesh 連接各 tile：每個 tile 有 48 KB scratchpad（全晶片共 18 GB，圖中標示 4539 個 tile、84 個 die），**16-byte 讀與 8-byte 寫皆為單 cycle 延遲，沒有共享記憶體**

#### 歷史脈絡
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/735ed161-3475-43fe-90ed-7054090e2b47" />


* 主記憶體的演進：**磁鼓記憶體**（1950 到 1960 年代）、**磁芯記憶體**（1960 到 1970 年代）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/71d95919-b4dd-4446-a80e-b181d9188f96" />


* Wilkes 1965 對 slave memory 的定義：自動把來自較慢主記憶體的字累積起來，並讓它們可供之後使用，而不必再次付出主記憶體存取的代價——這就是**自動管理**的精神


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d9f0f4fd-338b-42ea-8ddc-4522c18bb540" />


* 其他早期 cache 論文：Atlas 電腦的動態儲存配置與自動使用 backing store（Fotheringham, CACM 1961）；Bloom, Cohen, Porter（1962）的設計已經有 **Tag Store 與 Data Store** 的結構

---

### 現代記憶體階層與延遲分析

#### 現代記憶體階層
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/68a0a399-5e0a-4ea7-9c14-c9fdedf3e963" />


| 層級 | 大小與延遲（投影片） | 管理方式 |
|---|---|---|
| Register File | 32 個字、sub-ns | **手動 / 編譯器**（register spilling） |
| L1 cache | 數十 KB、約 ns | 自動，硬體 cache 管理 |
| L2 cache | 數百 KB 到數 MB、數 ns | 自動，硬體 cache 管理 |
| L3 cache | 數 MB 以上、更多 ns | 自動，硬體 cache 管理 |
| 主記憶體（DRAM） | 數 GB、約 100 ns | 自動，demand paging |
| Swap Disk | 約 100 GB 到數 TB、數十 µs 到 ms | 自動，demand paging |

#### Hierarchical Latency Analysis（階層式延遲分析）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/283fa4b1-6258-498d-a701-d332edd9ae84" />


* 階層第 `i` 層有**固有存取時間 `ti`**，以及比它更長的**感知存取時間 `Ti`**
* 除了最外層，查找某個位址時：
  * 有 `hi`（hit rate）的機會命中，存取時間為 `ti`
  * 有 `mi`（miss rate）的機會未命中，存取時間為 `ti + Ti+1`
  * `hi + mi = 1`
* 所以：

```
Ti = hi * ti + mi * (ti + Ti+1)
Ti = ti + mi * Ti+1
```

* 注意：`hi` 與 `mi` 是指「**在第 i-1 層 miss 之後**」的那些參照在第 i 層的命中率與未命中率

#### 階層設計的考量
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/38740390-db20-44ae-866e-19126dd98249" />


* 遞迴式 `Ti = ti + mi * Ti+1`；目標是在允許的成本內達到想要的 `T1`；理想是 `Ti` 接近 `ti`
* **降低 `mi`**：增加容量 `Ci` 可降低 `mi`，但小心 `ti` 也會增加；也可以用更聰明的 cache 管理（替換策略：預測你不需要什麼；prefetching：預測你將需要什麼）
* **降低 `Ti+1`**：用更快的外層記憶體（要小心成本），或插入中間層級作為折衷

#### 範例：Intel Pentium 4（90nm，3.6 GHz）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/cdb8a753-560c-4c6b-8eed-f218eae25e2e" />


* L1 D-cache：`C1 = 16 KB`，`t1` 為整數 4 cycle、浮點 9 cycle
* L2 D-cache：`C2 = 1024 KB`，`t2 = 18 cycle`
* 主記憶體：`t3` 約 50 ns，也就是約 180 cycle


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/da60b278-90af-44cb-b520-fb06673b7221" />


| 情境 | `T2` | `T1` |
|---|---|---|
| `m1 = 0.1`、`m2 = 0.1` | 36 | 7.6 |
| `m1 = 0.01`、`m2 = 0.01` | 19.8 | 4.2 |
| `m1 = 0.05`、`m2 = 0.01` | 19.8 | 5.00（以公式算約 4.99） |
| `m1 = 0.01`、`m2 = 0.50` | 108 | 5.08 |

驗算其中一列：`m1 = m2 = 0.1`，`T2 = 18 + 0.1 x 180 = 36`，`T1 = 4 + 0.1 x 36 = 7.6`。

* 觀察：**最佳情況的延遲不是 1 個 cycle**；**最壞情況的存取延遲會到 500 個 cycle 以上**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/cdda270f-e6a4-41a6-962c-519e880e7cf8" />


---

### 重點整理

* **DRAM 內部**：cell 是電容，讀取具破壞性，要靠 sense amplifier（兩個交叉耦合反向器）放大再生；bank 由多個 subarray 組成，每個 subarray 有自己的 row buffer；存取分 ACTIVATE、READ/WRITE、PRECHARGE 三步；row buffer 有 hit、empty、conflict 三種情況
* **64B cache block** 在 8 顆晶片、64-bit 匯流排上需要 8 個 I/O cycle 傳完
* **SRAM vs DRAM**：SRAM 快、6T、不需 refresh、貴；DRAM 慢、1T1C、需 refresh、便宜；**PCM** 等電阻式記憶體是非揮發、密度高，但較慢、耗能較高、有寫入耐久度問題
* **為什麼需要記憶體階層**：理想記憶體的需求彼此對立（越大越慢、越快越貴），單一層級做不到「又快又大」，所以用多層儲存，靠**時間與空間局部性**讓資料大多落在快的層級
* **自動管理（cache）vs 手動管理（scratchpad）**：一般 CPU 用 cache；GPU、嵌入式、ML 加速器（如 Cerebras）常用可程式管理的 scratchpad
* **延遲公式**：`Ti = ti + mi * Ti+1`，從 Pentium 4 的例子可以看到 miss rate 對平均延遲的影響極大（`m2` 從 0.01 變成 0.5，`T2` 從 19.8 暴增到 108 個 cycle）

---

[回目錄](#toc)

---
