---
marp: true
theme: default
paginate: true
math: katex
lang: zh-TW
title: A real-time, scalable, fast and highly resource efficient decoder for a quantum computer
author: 林楷祐
style: |
  section { font-family: "Noto Sans CJK TC", "Microsoft JhengHei", sans-serif; font-size: 26px; }
  h1 { color: #1f4e79; }
  h2 { color: #1f4e79; border-bottom: 3px solid #1f4e79; padding-bottom: 6px; }
  table { font-size: 23px; }
  blockquote { background: #fff6e0; border-left: 6px solid #f0a500; padding: 8px 16px; color: #374352; }
  section:has(> h1) { text-align: center; }
  section:has(> h1)::after { display: none; }
  section[data-marpit-advanced-background-split] { padding-right: 20px; }
  section[data-marpit-advanced-background-split] h2 { font-size: 1.45em; }
  section[data-marpit-advanced-background-split] li { margin-bottom: 12px; }
  section:has(table img) { padding-block: 42px; }
  section:has(table img) table { display: table; table-layout: fixed; width: 100%; text-align: center; }
  section:has(table img) th, section:has(table img) td { border: none; background: white; padding: 3px 4px; }
  section:has(table img) th { color: #1f4e79; font-size: 26px; }
  section:has(table img) img { display: block; margin: auto; max-width: none; width: 390px; height: 440px; object-fit: none; zoom: .69; }
  section:has(table img) td:nth-child(1) img { object-position: -117px -74px; }
  section:has(table img) td:nth-child(2) img { object-position: -995px -54px; }
  section:has(table img) td:nth-child(3) img { object-position: -979px -508px; }
---

# A real-time, scalable, fast and highly resource efficient decoder for a quantum computer

Ben Barber et al., Riverlane
*Nature Electronics* (2025)　[arXiv:2309.05558v2](https://arxiv.org/abs/2309.05558v2)

Presenter: 林楷祐

---

## Table of Contents

1. **Quantum Error Correction**
2. **Real-Time Decoding** - Why FPGA or ASIC？
3. **Collision Clustering (or CC)** - Memory Efficiency vs. Performance
4. **Evaluations** - Hardware considerations
5. **Follow-Up: Hardware Selection** - FPGA vs. ASIC vs. GPU
6. **Conclusion**

---

## Why Do We Need a Decoder?

論文模擬一個**邏輯記憶體**實驗。先準備量子態，保存一段時間，再讀出結果。

為了抵抗雜訊，量子錯誤更正（QEC）用多個實體量子位元保護一個邏輯量子位元。

- **資料量子位元**共同儲存量子態。
- **輔助量子位元**反覆檢查資料的奇偶性，每輪產生一組錯誤校驗子（syndrome）。
- **古典解碼器**根據這些檢查結果，判斷錯誤是否讓最後的邏輯量測值翻轉。

---

## How Much Data Does a Surface Code Produce?

在碼距為 $d$ 的**旋轉平面表面碼**中，資料量子位元排成 $d\times d$ 的方格。

$$
n_{\mathrm{data}}=d^2,\qquad n_{\mathrm{anc}}=d^2-1,\qquad n_{\mathrm{total}}=2d^2-1
$$

| 碼距 $d$ | 資料量子位元 ($n_{\mathrm{data}}$) | 每輪要讀取的檢查結果 ($n_{\mathrm{anc}}$) | 實體量子位元總數 ($n_{\mathrm{total}}$) |
|---:|---:|---:|---:|
| $21$ | $441$ | $440$ | $881$ |
| $23$ | $529$ | $528$ | $1{,}057$ |

兩種配置都只保護**一個邏輯量子位元**。當雜訊低於門檻，增加碼距能降低邏輯錯誤率。

碼距從 $21$ 增至 $23$，每輪就多了 $88$ 個檢查結果，<mark>但留給解碼器的時間卻仍一樣。</mark>

---

## From Syndromes to Defects

![bg right:46% 92%](graph.png)

**假設同一項穩定子檢查連續三輪的量測結果為 $0,1,1$，期間發生了幾次變化？**

對同一項檢查，比較相鄰兩輪的讀值。若 XOR 的結果為 $1$，就出現**缺陷**（defect）。

$$
e_t=m_t\oplus m_{t-1}
$$

這個例子得到 $1,0$，只有一個缺陷。

### **解碼圖**

- 頂點代表可能出現缺陷的位置與時間。
- 同一個錯誤引發的兩個缺陷以邊相連。若只引發一個，就連到虛擬邊界。

---

## What Does Real Time Mean?

超導量子處理器產生一輪校驗子可能只需不到 $1\,\mu\mathrm{s}$。解碼速度需要從兩個角度來看。

### **吞吐量（throughput）**

若每輪間隔為 $T_{\mathrm{round}}$，要避免資料持續堆積，平均處理速率至少要跟上輸入速率。

$$
R_{\mathrm{decode}}\geq \frac{1}{T_{\mathrm{round}}}
$$

### **回饋延遲（feedback latency）**

某些非 Clifford 閘得根據解碼結果決定下一步。即使平均吞吐量足夠，這一步仍可能要等。

---

## Why Use an FPGA or an ASIC?

離線解碼可以等實驗結束再算。**需要中途回饋時，解碼器就得接進控制迴路。**

### **資料區域性（Data Locality）**

將頻繁存取的資料保留在晶片內，降低資料搬移與外部記憶體存取成本。

### **平行化（Parallelization）**

將可獨立執行的工作分配給不同硬體單元，使多項運算能夠同時進行。

### **低延遲性（Low-Latency）**

將解碼器整合至量子控制系統，縮短資料傳輸路徑，降低回饋延遲。

<mark>而 **FPGA** 可以重新配置電路，方便試驗。**ASIC** 則能針對固定工作縮小面積、降低功耗。</mark>

---

## How Does Collision Clustering Work?

Collision Clustering（以下簡稱 CC）用 Union-Find 管理 Cluster。起初，每個缺陷各自形成一個 Cluster。

### **成長 (Growth)**

Cluster 有奇數個缺陷，而且還沒碰到開放邊界，就繼續向外擴張。

### **合併 (Merge)**

兩個 Cluster 相遇就合併，再檢查缺陷數的奇偶性與邊界狀態。

### **判斷翻轉 (Logic Correction)**

所有 Cluster 都停止成長後，數一數有幾個奇數 Cluster 碰到指定的邏輯邊界。

令這個數量為 $k$，修正位元為 $c$。

$$
c=k\bmod 2,\qquad m_{\mathrm{corrected}}=m_{\mathrm{raw}}\oplus c
$$

---

## Four Defects, One Correction

| 各自成長 | 兩個缺陷相遇 | 剩下的Cluster碰到邊界 |
|:---:|:---:|:---:|
| ![四個橘色缺陷，左側為邏輯邊界](example.png) | ![下方兩個缺陷相遇](example.png) | ![兩個奇數Cluster各碰到一側邊界](example.png) |
| 左側是指定的邏輯邊界 | $0$ 和 $1$ 合併成偶數Cluster | $2$ 碰到左側，$3$ 碰到右側 |

圖中，只有 $2$ 所在的 Cluster 計入，故 $k=1$。如果原本讀到 $1$，修正後就是 $1\oplus 1=0$。

---

## What Does the Decoder Need to Store?

本文作者模擬先前的 Union-Find 設計時，發現反覆讀寫生成樹記憶體（STM）拖慢了解碼速度。

| CC 要回答的問題 | 硬體記錄什麼？ |
|---|---|
| 缺陷從哪裡開始，已經長多遠？ | 成長堆疊（CGS）記錄位置、半徑和是否繼續成長 |
| 哪些缺陷已經合併？ | 父節點表（Parent Table）記錄各缺陷的父節點 |

更新半徑時，CGS 每筆只需**各讀寫一次**。當 $d=15$ 時，<mark>CC 比 Das et al. 的設計節省約 $80\%$ 記憶體使用量。</mark>

---

## How Do We Detect a Collision?

### **碰撞判定（Collision Detection）**

從兩個 Cluster 各取一個缺陷，分別記為 $u$ 和 $v$，成長半徑為 $r_u$ 和 $r_v$。

當兩個半徑的總和超過缺陷之間的最短距離 $D(u,v)$，CC 就合併這兩個 Cluster。

$$
r_u+r_v>D(u,v)
$$

### **如何計算距離？**

表面碼的解碼圖結構規律，CC 能直接從缺陷座標算出最短距離，不必逐條邊搜尋。

> **CC 用額外的距離計算，換取更少的記憶體存取。**

---

## Where Can We Parallelize?

每次 Cluster 成長後，CC 會讓兩個硬體單元分工。

| 硬體單元 | 負責的工作 |
|---|---|
| **Match** | 比較兩個缺陷的距離與半徑總和，找出相遇的 Cluster |
| **Union** | 合併相遇的 Cluster，更新奇偶性與邊界狀態 |

當 Union 合併缺陷 $0$ 和 $1$ 所屬的 Cluster 時，<mark>**Match 可以同時檢查下一對缺陷**。</mark>

### **瓶頸** 

每次 Cluster 成長後，Match 都需要對 $s$ 個缺陷進行兩兩比較。

$$
\binom{s}{2}=\frac{s(s-1)}{2}
$$

---

## Can the FPGA Keep Up?

![bg right:46% 93%](fpga-time.png)

- **橫軸**是碼距 $d$。
- **縱軸**是平均每輪解碼時間。
- **紅色虛線**為每輪 $1\,\mu\mathrm{s}$ 的目標。

用電路層級雜訊 $p=0.1\%$ 的模擬資料測試，\
當 $d=21$ 時，FPGA 平均每輪只需 $0.81 \mu\mathrm{s}$

---

## Why Use a Larger Code for ASIC?

![bg right:46% 93%](threshold.png)

圖中的每條線代表一個碼距。橫軸是物理雜訊參數 $p$，縱軸是邏輯錯誤率。

- 紅色虛線標出曲線交會處，對應的容錯門檻為 $p_{\mathrm{th}}\approx 0.78\%$。
- 在門檻左側，固定 $p$，碼距越大，邏輯錯誤率越低。

---

## Could the Chip Run in a Cryostat?

![bg right:42% 88%](asic-floorplan.png)

同樣在 $d=23$、$p=0.1\%$ 下，FPGA 平均每輪需要 $1.18\,\mu\mathrm{s}$。換成 ASIC 仍需考慮低溫環境能帶走多少熱。

### **ASIC 設計估算**

| 每輪時間 | 晶片面積 | 總功耗 |
|---:|---:|---:|
| $240\,\mathrm{ns}$ | $0.064\,\mathrm{mm}^2$ | $7.85\,\mathrm{mW}$ |

<mark>**低溫運作仍待驗證**。右圖是晶片平面配置，為論文提供的設計結果。</mark>

---

## Is Faster Always Better?

同樣在 $d=21$ 的表面碼上，Helios 與 CC 採取了不同的平行化方式。

| FPGA 設計 | Helios | Collision Clustering |
|---|---|---|
| 分工方式 | 每個頂點都有處理單元 | 多個Cluster共用電路和記憶體 |
| 雜訊模型 | 簡化模型 | 電路層級模型 |
| 每輪時間 | $11.5\,\mathrm{ns}$ | $810\,\mathrm{ns}$ |
| 邏輯查找表（LUT） | 約 $900{,}000$ 個 | $17{,}237$ 個 |

Helios 能同時處理更多 Cluster，但也需要更多電路來儲存和交換資料。

> 註：兩者採用不同的雜訊模型，無法直接以執行時間計算相同工作量下的速度。

---

## What If the Code or Noise Model Changes?

CC 用距離函數 $D(u,v)$ 表示解碼圖，而不同條件下會導致不同的問題：

### **換雜訊模型**

- 簡化模型只能沿座標軸移動。電路層級模型允許斜向移動，因此原本的距離公式可能高估最短距離。
- 當 $d=23$、$p=0.1\%$，缺陷率從 $0.38\%$ 增至 $1.35\%$，配對工作量也會增加。

### **換錯誤更正碼**

- 若新解碼圖具有適合的幾何結構，便有機會推導出新的距離公式。
- 若找不到簡單公式，則改用距離查找表，但會增加記憶體需求。

---

## Follow-Up: FPGA, ASIC, or GPU?

| 平台 | 如何提高吞吐量？ | 換碼或換模型時怎麼改？ |
|---|---|---|
| **FPGA** | 配置專用電路，讓碰撞偵測與合併同時執行 | 修改硬體設計，重新配置電路即可 |
| **ASIC** | 讓專用電路就近讀寫晶片內的記憶體 | 可調整預留參數，改電路可能需重新製造 |
| **GPU** | 用大量執行緒平行處理多筆獨立實驗 | 修改平行程式，重新安排資料與運算 |

若要反覆試驗新模型，可以先用 GPU 跑一批獨立模擬。

---

## Conclusion

### **解碼器跟得上量子處理器嗎？**

在電路層級雜訊 $p=0.1\%$ 的有限輪實驗中，CC 達到平均每輪低於 $1\,\mu\mathrm{s}$ 的目標。

- **FPGA 實作**　規模為 $881$ 個實體量子位元時，平均每輪 $810\,\mathrm{ns}$。
- **ASIC 設計估算**　規模為 $1{,}057$ 個實體量子位元時，每輪約 $240\,\mathrm{ns}$，功耗約 $8\,\mathrm{mW}$。

CC 利用表面碼的幾何規律減少記憶體存取，並透過平行化提高解碼吞吐量，在有限的硬體資源下達到微秒級的解碼速度。

**不過，持續串流解碼與即時回饋延遲，仍有待進一步驗證。**

---

# Q & A
