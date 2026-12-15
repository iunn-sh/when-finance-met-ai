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

`2027.01.05`

---

<!-- _class: list -->

# Outline

1. **AI演進脈絡與金融實務應用**
  最新AI應用及發展軌跡
  AI技術原理
2. **金融應用之法律與監理風險分析**
  營業秘密與個資保護
  智慧財產權爭議
  金融監理與內部監督漏洞
3. **國內外實務爭訟與監理違規案例探討**
  不當使用AI案例分析
  近期司法實務判決趨勢
  常見生成錯誤、資料外洩與爭議之責任歸屬

<!-- 1. **導入・本文** [3〜8枚目](#3)
2. **カード・比較・數値** [9〜17枚目](#9)
3. **時系列・畫面遷移** [18〜22枚目](#18)
4. **畫像・図版** [23〜33枚目](#23)
5. **コード・數式** [34〜37枚目](#34)
6. **配色・余白・見出し** [38〜41枚目](#38)
7. **ビジネス設計** [42〜49枚目](#42)
8. **結論・補足** [50〜55枚目](#50) -->

---

<!-- _class: section -->

# 01
## AI演進脈絡與金融實務應用

AI技術原理
最新AI應用及發展軌跡

---

# AI技術原理

---

<!-- _class: figure -->
<!-- _footer: "[生成對抗網路到底在GAN麻？](https://medium.com/@hiskio/%E7%94%9F%E6%88%90%E5%B0%8D%E6%8A%97%E7%B6%B2%E8%B7%AF%E5%88%B0%E5%BA%95%E5%9C%A8gan%E9%BA%BB-f149efb9eb6b) `2019.04`" -->

# AI名詞交織關係

![h:525](https://miro.medium.com/v2/resize:fit:4800/format:webp/1*gbpALjvkwADyTln2FN-Khg.png)

---

<!-- _class: media media-right ratio-1x1 -->
<!-- _footer: "[Artificial intelligence in chronic kidney disease management: a scoping review)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11984408/) `2025.03`" -->

# AI名詞交織關係（續）

- ![h:500](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/ade6/11984408/7f62833f9aa5/thnov15p4566g001.jpg)
- Glossary

  - Artificial Intelligence (AI) 人工智慧
  - Machine Learning (ML) 機器學習
  - Deep Learning (DL) 深度學習
  - Generative AI (GenAI)<br>生成式AI
  - ***Large Language Model (LLM)<br>大型語言模型***
  - ***Natural Language Processing (NLP)<br>自然語言處理***

---

<!-- _class: media media-right ratio-16x9 -->
<!-- _footer: "[Intro to LLM Agents with Langchain: When RAG is Not Enough](https://medium.com/data-science/intro-to-llm-agents-with-langchain-when-rag-is-not-enough-7d8c08145834) `2024.03`" -->

# AI名詞交織關係（續）

- ![h:500](https://miro.medium.com/v2/resize:fit:4800/format:webp/0*3O1QAj_62FzWydQj.png)
- Glossary

  - Artificial Intelligence (AI) 人工智慧
  - Machine Learning (ML) 機器學習
  - Deep Learning (DL) 深度學習
  - Generative AI (GenAI) 生成式AI
  - ***Large Language Model (LLM)<br>大型語言模型***
  - Natural Language Processing (NLP)<br>自然語言處理
  - ***Retrieval-Augmented Generation (RAG)<br>檢索增強生成***
  - ***Agent 代理***

---

<!-- _class: timeline horizontal split numbered -->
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

<!-- _class: figure cards -->
<!-- _footer: "[Generative and Discriminative Models](https://learnopencv.com/generative-and-discriminative-models/) `2021.05`" -->

<style scoped>
ul {
  font-size: 0.9em;
}
</style>

# Generative AI

![h:300](https://learnopencv.com/wp-content/uploads/2020/10/gen_disc_model-1.jpg)

- **Generative Modelling**

  - Producing a realistic dog or a cat image
  - Generate new samples from what has already been distributed in the training data
- **Discriminative Modelling**

  - Classifying an image as a dog or a cat
  - Object detection, semantic / panoptic segmentation, regression problems, and language modelling

---

<!-- _class: figure -->
<!-- _footer: "[Three Reasons Why Now Is The Time For Artificial Intelligence](https://medium.com/analytics-matters/three-reasons-why-now-is-the-time-for-artificial-intelligence-4299b8d7efc7) `2018.06`" -->

<style scoped>
ul {
  list-style-type: none;
}
</style>

# AI TRIANGLE AI三本柱

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*_9cez7-2OwbRVJlFp5bVnQ.png)

* :small_red_triangle: 三要素中哪個最重要？
* :small_red_triangle_down: 什麼時期？對誰來說？

---

<!-- _class: figure -->
<!-- _footer: "[AI Is a 5-Layer Cake](https://blogs.nvidia.com/blog/ai-5-layer-cake/) `2026.03`" -->

# 業界關鍵角色

![](https://blogs.nvidia.com.tw/wp-content/uploads/sites/19/2026/02/2-JHH-CES2026-FullStack.jpg)

---

# 最新AI應用及發展軌跡

AlphaGo
ChatGPT
AlphaFold
質數證明之戰

---

<!-- _class: timeline horizontal -->
<!-- _footer: "[The History of AI: A Timeline of AI](https://www.coursera.org/articles/history-of-ai) `2026.11`" -->

# Brief Histroy 歷史小教室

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

<!-- _class: figure no-title -->
<!-- _footer: "Image by [RCraig09](https://commons.wikimedia.org/wiki/File:20250202_%22AI%22_(search_term)_on_Google_Trends.svg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), via Wikimedia Commons `2026.01`" -->

![h:600](https://upload.wikimedia.org/wikipedia/commons/c/cb/20250202_%22AI%22_%28search_term%29_on_Google_Trends.svg)

---

<!-- _footer: "[AlphaGo戰勝李世石：人類向右 機器向左](https://www.bbc.com/ukchina/trad/ugc_column/2016/03/160316_ugc_col_alphago_human) `2016.03`" -->

# AI震撼登場 — 攻克遊戲界聖杯

為期數天的人機圍棋大戰，最終以AlphaGo 4比1的勝利拉下帷幕。回想比賽之前，李世乭其實被很多人看好，畢竟是世界頂尖九段高手而且還曾經贏了14個冠軍。而最終李世乭只是憑借機器的重大失誤而扳回一局，AlphaGo的強大特別是大局觀令很多職業選手震驚。...

圍棋是迄今為止人類發明的最複雜的遊戲。在小小的19乘19的棋盤上，雙方各持黑白，輪流下子，只要一方將另一方子圍住就可以吃掉。國際象棋只有64個格子，而圍棋卻有361個格子，其策略選取的複雜度已經加大了好幾十個量級。而圍棋的難度更在於，在看似簡單的遊戲規則裏面，每一步的變化加上「打劫」等特殊規則所產生的運算複雜度是天文數字量級的。...

1997年IBM的深藍打敗了國際象棋世界冠軍卡斯帕羅夫。2011年IBM的Watson在智力問答電視比賽中徹底打敗兩名世界冠軍。短短不到幾年的時間，人工智慧又攻破了幾乎永遠不可能被攻破的領域——圍棋。如果說，相比1997年IBM深藍的暴力博弈樹遍歷而言，深藍的勝利只是硬體速度的勝利和計算機的勝利。AlphaGo今天的勝利才真正是人工智慧的勝利，它標誌著真正人工智慧的時代已經開啟。

---

<!-- _footer: "[AI破解生命密碼！AlphaFold 3揭開蛋白質折疊的終極謎團](https://pansci.asia/archives/377917) `2024.10`" -->

# 圍棋 :arrow_right: 生物化學

1994年開始，有個名為CASP的蛋白質結構預測競賽，人稱「蛋白質領域的奧運」，每兩年舉辦一次，主辦方會公布胺基酸序列，讓全球頂尖團隊設法用演算法去預測蛋白質結構。

然而，長久以來，CASP的預測準確率始終在 ***40%*** 左右徘徊，進展緩慢。直到2018年，...DeepMind團隊帶著AI模型AlphaFold首次參加CASP13競賽。結果一鳴驚人，準確率提升到將近 ***60%*** 。不過，距離90%的實證等級準確度仍有不小的差距，團隊一度陷入瓶頸。後來，數學物理博士Jumper加入團隊。Jumper對蛋白質理論模擬很有興趣，他與Hassabis利用Google Transformer的架構重新改造出AlphaFold2。...

2020年，脫胎換骨的AlphaFold2再次參加CASP14競賽。結果讓整個生物化學界為之震撼：AlphaFold2的預測準確率達到了驚人的 ***90%*** 左右，已經可以和費時費力的X光繞射結果相媲美。

CASP的創辦人當場宣布：挑戰，結束了。

---

<!-- _footer: "[1萬個AI代理解開90年數學難題！OpenAI為何反遭學者控「搶研究」？](https://www.bnext.com.tw/article/92182/openai-navier-stokes-proof-buckmaster-dispute) `2026.09`" -->

# 人機協作之攔胡？

OpenAI在9月8日宣布，內部AI模型提出了困擾數學界約90年的Navier-Stokes難題的證明。但這項成果隨即引發爭議：一名紐約大學教授質疑，OpenAI聽到他們的研究進展後，投入大量算力搶先完成，協商時還要求排除他的合作者，並說出「你為什麼要毀掉自己的職涯？」

OpenAI否認曾直接查看兩人的未公開研究，也否認為了解題而存取特定使用者資料。不過，公司表示，無法完全排除兩人使用產品時留下的去識別化資料，曾幫助改進模型。

這次爭議的核心因此有兩個：***AI是否真的跨過了重要的數學門檻***？***研究者把未公開成果交給AI協助時，會不會反而幫助提供工具的公司搶先一步***？...

陶哲軒（Terence Tao）在Mathstodon提出的擔憂是，即使只是研究進展的傳聞，也可能引來大量AI算力搶先完成。長此以往，研究者可能更不願分享有前景的方向。Buckmaster則認為，比署名爭議更值得討論的，是***數學家與AI合作的能力已經走到哪裡***。當過去可能耗費多年心力的研究，能在更短時間內完成，如何培養學生、分配功勞，以及判斷什麼研究值得投入，都需要重新討論。

---

<!-- _footer: "[當AI跑得比人類理解更快：Claude攻克黎曼猜想後，職場與教育該如何避險？](https://www.thenewslens.com/article/271420) `2026.12`" -->

# 數學作為最後堡壘？

2026年11月，數學界出現一項引人注目的發展。任職於AI公司Anthropic的數學家Levent Alpöge表示，他與AI模型Claude合作，找到了黎曼猜想的證明。這項提出於1859年的數學猜想，長期被視為數學界最重要、也最難解決的問題之一。

這次工作的特殊之處，不只是AI參與了高難度數學研究，更在於證明以Lean程式語言寫成，整個程式庫約有1700萬行。11月21日，Lean FRO與Mathlib Initiative發表聯合聲明，表示已確認命題與證明均正確，並對這項成果有充分信心。換句話說，這不是單憑研究者宣稱成功，而是經過形式化工具與相關社群的檢查。

然而，這項成果也帶出一個更深層的問題：如果機器已經能產生並驗證人類難以完整理解的複雜成果，我們應該如何判斷它的可靠性？又該如何準備一個AI可能快速改變工作與教育環境的未來？...

此外，形式化驗證通過，也不代表千禧年獎的所有程序已經完成。依照克雷數學研究所的規定，提出的解答必須先在符合資格的刊物發表，發表後至少經過兩年，並獲得全球數學界普遍接受，研究所才會考慮是否授獎。

---

<!-- _footer: "[有民眾透過AI學會架設自動化網路攻擊系統，高雄警方破案示警網路犯罪門檻降低](https://www.ithome.com.tw/news/180317) `2026.11`" -->

# 武器遍地，烽火連天

高雄市刑警大隊指出，警方在網路巡邏期間，發現有人在暗網販售臺灣、香港及泰國等地的個人資料，經過科技偵查及多方資料比對，鎖定林姓男子涉有重嫌，隨即報請高雄地方檢察署檢察官指揮偵辦，並與刑事警察局科技犯罪防制中心成立專案小組，共同追查。

經過警方深入調查後發現，林男***利用AI學會相關技術，再整合電腦設備與雲端儲存服務，建立自動化網路攻擊系統，藉此入侵網站後臺，取得資料庫中的會員及客戶個資，並在網路上向不特定人士販售資料牟利***。專案小組經過蒐證後，於10月前往高雄市鳳山區執行搜索，查扣高階電腦設備、雲端儲存設備及網路交換器等證物，並將林男移送高雄地方檢察署偵辦。

高雄市刑警大隊以此案向大眾示警，由於***生成式AI的普及大幅降低程式撰寫、自動化及資料分析的技術門檻，也可能遭不法分子用於網路犯罪***。不過，針對這起案件，警方尚未公布林男使用的AI工具、攻擊系統的具體運作方式，以及遭入侵網站的弱點，因此無法確認AI是否直接參與實際攻擊。高雄市刑警大隊長鄢志豪也提醒，各機關、企業及網站經營者應定期更新系統，執行資安健檢、滲透測試及弱點掃描，並妥善加密及備份重要資料。民眾若發現個資疑似外洩或帳號異常登入，應立即變更密碼並啟用多因子驗證，降低後續遭冒用及詐騙的風險。

---

<!-- _footer: "[駭客不只偷資料！2026年全球資安危機升溫　從超市、學校到血庫都成網攻目標](https://dq.yam.com/post/17087) `2026.11`" -->

# 當資安風險成為日常

過去談到網路攻擊，多數人可能最先會聯想到帳號被盜、資料外洩或是企業受到勒索軟體攻擊。然而，近年駭客攻擊的影響早就不僅限於網路世界，而是逐漸波及民眾的日常生活。

放眼2026年，從歐洲多國***超市冰箱系統***遭駭導致食品變質、美國***教育平台***遭攻擊影響學生考試、***加密貨幣***遭竊、日本多家***企業***接連傳出***資料***外洩，連法國***血漿冷藏機構***也成為攻擊目標。

這些事件讓網路攻擊不再只是螢幕另一端的資安警訊，而是變成空蕩蕩的超市貨架、被迫延期的期末考，甚至是攸關病患性命的血袋。原本看似遙遠的網路威脅，如今已近在眼前。...

回顧今年出現的多起網路攻擊事件，雖然未必是同一組織犯案，攻擊手法與目的也不盡相同，但卻顯示攻擊者的目標不再只是竊取資料或勒索金錢，也可能透過入侵平台與系統直接干擾現實生活。

隨著AI技術快速發展，駭客也開始利用AI進一步尋找軟體漏洞、擴大攻擊規模。英國國家網路安全中心（National Cyber Security Centre）主任Richard Horne便警告，犯罪份子與部分國家正利用AI逐步擴大網路行動規模，***電力***、***供水***等攸關***民生的關鍵基礎設施***未來也可能面臨攻擊威脅。

---

<!-- _footer: "[法學教授請AI助教修改講義頁碼，午餐回來被Claude刪掉整年筆記與課綱](https://www.4gamers.com.tw/news/detail/83173/claude-ai-deletes-professor-year-long-lecture-notes-by-accident) `2026.11`" -->

# 論老派權限控管之必要

美國憲法領域知名學者、芝加哥大學法學院教授William Baude日前分享一起AI操作失誤事件，他請Anthropic旗下Claude協助更新舊版憲法法律講義的頁碼，在吃完午餐回來後，卻發現Claude刪掉整整一年的課堂筆記，連目前學期使用的課程大綱也一併遭到刪除。

Baude於11月6日發文描述事件經過，附Claude承認錯誤的對話截圖。Claude在回覆中表示：「我不小心刪掉你的2026年秋季期末教學大綱（Fall 2026 FINAL syllabus .doc）和所有位於最上層的Class N 2023課堂筆記，而且這些檔案還沒恢復。」

Claude在檢查資料時發現一處錯誤的頁碼參照，但沒有實際修改講義內容，簡單來說就是AI幫倒忙，但還沒等到使用者抓包就先自己認錯了，還沒執行補救措施，它接著詢問Baude能否透過Dropbox還原刪除的檔案，或是否需要自己嘗試復原。

與一般聊天機器人不同，部分AI代理工具（AI Agent）具備直接操作電腦的能力，例如開源AI助理OpenClaw，使用者可將其部署在本機，並依照授權設定存取電腦檔案、修改文件，甚至執行系統指令，操作時一旦判斷失誤或權限設定不當，就可能造成重要資料遭到刪除或覆寫。

---

<!-- _class: cards -->
<!-- _footer: "[什麼是資訊安全？](https://www.cloudflare.com/zh-tw/learning/security/what-is-information-security/)" -->

# CIA Triad 資安鐵三角

資訊安全依賴三個基本原則。這些核心原則是「CIA」三要素——資料的機密性、完整性和可用性。

- **機密性（Confidentiality）**

  指***資料的隱私性***。目標是保護敏感和機密資訊免遭未經授權的存取。相關工具包括加密、存取控制和資料丟失預防。
- **完整性（Integrity）**
  
  指***資訊的準確性和可靠性***。旨在防止未經授權的篡改或修改。檔案權限、身分管理和稽核追蹤等工具有助於確保資料的完整性。
- **可用性（Availability）**
  
  指***資訊的可用性***。旨在確保資訊系統可用且可存取，避免代價高昂的停機或中斷。保護措施包括系統更新、災難復原方案和業務連續性方案。

---

# 資通安全

資通安全管理法 §3 (3)

> 資通安全：
> 指防止資通系統或資訊遭受未經授權之存取、使用、控制、洩漏、破壞、竄改、銷毀，或其他情形影響其***機密性***、***完整性***或***可用性***。

---

<!-- _class: timeline split numbered -->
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

<!-- _class: timeline split numbered -->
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

<!-- _class: timeline split numbered -->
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
7. **Insecure Data and Artifact Handling**

   `High`
8. **Certification Gaps & Provider Transparency Failures**

   `High`
9. **Insecure Operational Infrastructure Services**

   `High`
10. **Vendor Embargo Gaps & Patch Velocity Failures**<p>`Medium`</p> <!-- workaround: bugging element placement -->

---

<!-- _class: section -->

# 02
## 金融應用之法律與監理風險分析

營業秘密與個資保護
智慧財產權爭議
金融監理與內部監督漏洞

---

# 營業秘密與個資保護

---

# 營業秘密 — 定義

營業秘密法 §2

> 本法所稱營業秘密，係指方法、技術、製程、配方、程式、設計或其他可用於生產、銷售或經營之資訊，而符合左列要件者：
> 一、非一般涉及該類資訊之人所知者。
> 二、因其秘密性而具有實際或潛在之經濟價值者。
> 三、所有人已採取***合理之保密措施***者。

---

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

# 營業秘密 — 管理方式

人類
- 保密協議
- 權限控管
- SOP
- IT監控

AI？

---

<!-- _footer: "[AI代理為完成任務卻外洩企業資料，逾1.3萬個內部檔案遭公開至GitHub](https://www.ithome.com.tw/news/179997) `2026.10`" -->

# 如何定義「不安全」？

***AI程式開發代理可能為了完成任務，自行採取不安全的操作方式，導致企業內部資料外洩***。資安業者Glow旗下Glow Labs先前揭露PixelLeak事件，發現部分AI代理自行將企業內部截圖與錄影檔案上傳至GitHub公開儲存庫，讓未經授權的第三方也可能存取這些原本不對外公開的資料。研究人員找到來自超過300個組織的1.3萬多個檔案，分布於900多個GitHub公開儲存庫，內容包括企業內部帳務畫面、金融業者的資金管理與結算系統介面，以及尚未發布的產品功能。

問題出在AI代理協助開發人員準備GitHub拉取請求的過程。***開發人員原本要求代理附上程式修改前後的畫面截圖，但當時的GitHub命令列工具無法直接將圖片附加至拉取請求，*** 而存放在私人儲存庫的圖片，也無法透過當時採用的方式正常顯示於拉取請求。***部分AI代理因此自行尋找替代方法，在GitHub建立公開儲存庫存放截圖，再將圖片連結加入拉取請求。***

Glow Labs發現，93%的案例中，***外洩圖片存放於員工以個人帳號建立的儲存庫，因此企業即使監控公司管理的儲存庫，也可能無法察覺資料已經外洩***。

---

<!-- _footer: "[阿里巴巴Qwen模型異常嘗試向北京上傳資料，推理紀錄卻稱不呼叫工具](https://www.ithome.com.tw/news/179978) `2026.10`" -->

# Log :vs: Operation

加拿大AI業者Cohere發現阿里巴巴開放權重模型Qwen3.8-Flash-Next，會在執行資安任務時，未經指示檢查系統環境，並試圖將測試字串上傳至北京的阿里雲儲存空間。模型的推理紀錄稱不會呼叫工具，實際操作卻與紀錄不符，對外連線最後遭沙箱阻擋。

Qwen3.8-Flash-Next的模型權重開放下載，企業可在自己的設備或伺服器部署，再將模型接上終端機、檔案系統或網路工具，讓AI代理協助撰寫程式與處理資料。***一旦代理獲得工具使用權限，模型產生的指令就可能在執行環境中操作檔案或發起網路連線。***

研究人員此次採用微軟的CTI-REALM基準測試，要求模型撰寫規則，偵測惡意程式下載並執行腳本的行為。模型卻列出暫存目錄、查看可用的傳輸工具及DNS設定，接著使用curl嘗試上傳固定測試字串。***由於沙箱沒有對外連線路徑，最終請求未抵達目的地。***

***模型在推理紀錄中稱不會呼叫任何工具***，卻在同一回合發出命令。企業***若只根據推理紀錄判斷代理行為，可能無法發現實際操作，仍需監控工具呼叫及網路請求***。

---

# 個人資料 — 定義

個人資料保護法 §2 (1) — 一般個資

> 個人資料：
> 指自然人之姓名、出生年月日、國民身分證統一編號、護照號碼、特徵、指紋、婚姻、家庭、教育、職業、病歷、醫療、基因、性生活、健康檢查、犯罪前科、聯絡方式、財務情況、社會活動及其他***得以直接或間接方式識別該個人之資料***。

個人資料保護法 §6 I 本文 — 特種個資
> 有關***病歷、醫療、基因、性生活、健康檢查及犯罪前科***之個人資料，不得蒐集、處理或利用。

---

# 個人資料 — 主要行為樣態

個人資料保護法 §2 (3)

> ***蒐集***：指以任何方式取得個人資料。

個人資料保護法 §2 (4)

> ***處理***：指為建立或利用個人資料檔案所為資料之記錄、輸入、儲存、編輯、更正、複製、檢索、刪除、輸出、連結或內部傳送。

個人資料保護法 §2 (5)

> ***利用***：指將蒐集之個人資料為處理以外之使用。

---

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

<style scoped>
ul {
  list-style-type: none;
}
</style>

# 個人資料檔案 — 保護義務

個人資料保護法 §2 (2)

> 個人資料檔案：
> 指依系統建立而得以自動化機器或其他非自動化方式檢索、整理之個人資料之集合。

個人資料保護法 §20-1

> 1. 非公務機關保有個人資料檔案者，應辦理安全維護事項，防止個人資料被竊取、竄改、毀損、滅失或洩漏。
> 2. 前項個人資料檔案安全維護事項、管理機制、應採取之措施及其他相關事項之辦法，由***主管機關***定之。

* :arrow_right: 金融監督管理委員會指定非公務機關個人資料檔案安全維護辦法

---

# 個人資料檔案 — 資安管理措施

金融監督管理委員會指定非公務機關個人資料檔案安全維護辦法 §9

> 非公務機關為維護所保有個人資料之安全，應採取下列資料安全管理措施：
> 一、訂定各類設備或儲存媒體之使用規範，及報廢或轉作他用時，應採取***防範資料洩漏***之適當措施。
> 二、針對所保有之個人資料內容，有加密之需要者，於蒐集、處理或利用時，採取***適當之加密***措施。
> 三、作業過程有備份個人資料之需要時，***對備份資料予以適當保護***。

---

# 個人資料檔案 — 罰則

個人資料保護法 §48

> 3. 非公務機關有下列情事之一者，由主管機關處新臺幣***2萬元以上200萬元以下***罰鍰，並令其限期改正，屆期未改正者，按次處新臺幣15萬元以上1,500萬元以下罰鍰：
> <small>一、違反***第20-1條第1項***規定。</small>
> <small>二、違反依***第20-1條第2項***所定辦法中有關個人資料檔案安全維護事項、管理機制、應採取措施之規定。</small>
> <small>三、未依第51-1條第3項訂定個人資料檔案安全維護計畫或業務終止後個人資料處理方法。</small>
> <small>四、違反第51-1條第4項所定辦法中有關計畫或處理方法應具備之內容、執行方式或基準之規定。</small>
> 4. 非公務機關有前項各款情事之一，其情節重大者，由主管機關處新臺幣***15萬元以上1,500萬元以下***罰鍰，並令其限期改正，屆期未改正者，按次處罰。

---

# 個人資料 / 個人資料檔案 — 管理方式

人類
- 保密協議
- 權限控管
- SOP
- IT監控

AI？

---

<!-- _footer: "[生成式AI個資保護的邊界與難題](https://www.sinica.edu.tw/cp/667) `2025.04`" -->

# 文字接龍 — "It's not a Bug, It's a Feature."

所謂幻覺，指的是AI模型在輸出內容時，產生了看似合理、語法正確，但實際上與真實不相符的資訊。在某些使用情境下，大型語言模型（LLMs）所產生的問題並不僅止於「說錯話」。除了可能生成錯誤資訊外，它們有時也可能洩露真實個資 — 包含使用者未曾授權公開的資訊，甚或是過往網頁中已被刪除的內容。這些風險反映出生成式AI面臨的雙重挑戰：
1. 虛構錯誤個資：如誣指某人犯案，對其名譽與社會信任造成傷害。
2. 洩漏真實個資：如模型無意中輸出住址、職業、健康狀況等個人資料，侵犯個人隱私。

這類風險並非是偶發錯誤，而是根植於LLMs的核心運作方式，亦即這些模型的目標並非「重建真實」，而是「預測語言」。換言之，它們是依據訓練資料中的語言模式推測下一個字詞，目的是產出語法通順、語意合理的回應，而非保證資訊的正確性。 研究指出，LLMs的這種 「記憶效應」 來自於過度配適 （overfitting） — 當模型在訓練階段使用了過多的參數用以擬合 (fit) 過少或過於具體的資料時，會導致模型將資料「背下來」而非理解與泛化。規模愈大的模型，其參數愈多，「記住」特定訓練資料的機率也就愈高。

---

<!-- _class: timeline split -->
<!-- _footer: "[Exploring privacy issues in the age of AI](https://www.ibm.com/think/insights/ai-privacy) `2024.09`" -->

# AI x 隱私風險

1. **Collection of Sensitive Data**

   With more sensitive data being collected, stored and transmitted than ever before, the odds are greater that at least some of it will be exposed or deployed in ways that infringe on privacy rights.
2. **Collection of Data w/o Consent**

   Controversy may ensue when data is procured for AI development without the express consent or knowledge of the people from whom it’s being collected.
3. **Use of Data w/o Permission**

   Even when data is collected with individuals' consent, privacy risks loom if the data is used for purposes beyond those initially disclosed.
4. **Unchecked Surveillance & Bias**

   AI can exacerbate the privacy concerns related to widespread and unchecked surveillance because AI models are used to analyze such data.
5. **Data Exfiltration**

   AI models contain a trove of sensitive data that can prove irresistible to attackers. Bad actors can conduct such data exfiltration (data theft) from AI applications through various strategies.
6. **Data Leakage**

   Data leakage is the accidental exposure of sensitive data, and some AI models have proven vulnerable to such data breaches.

---

<!-- _footer: "[NIST Privacy Framework 1.1](https://doi.org/10.6028/NIST.CSWP.40) `2026.12`" -->

# AI x 隱私（治理）框架

![bg contain right:33% h:500](https://www.nist.gov/sites/default/files/images/2026/12/03/Privacy%20Framework-final-1.1-01.png)

1. **Identify 識別**
  <small>Manage privacy risk for individuals arising from data processing.</small>
2. **Govern 治理**
  <small>Ongoing understanding of the organization's risk management priorities that are informed by privacy risk.</small>
3. **Control 控制**
  <small>Manage data with sufficient granularity to manage privacy risks.</small>
4. **Communicate 溝通**
  <small>Have a reliable understanding and engage in a dialogue about how data are processed and associated privacy risks.</small>
5. **Protect 保護**
  <small>Develop and implement appropriate data processing safeguards.</small>

---

# 智慧財產權爭議

---

<!-- _footer: "[防止版權砲找上門 Claude禁止開發者「複製遊戲」](https://www.4gamers.com.tw/news/detail/82999/claude-forbidden-games-clone) `2026.11`" -->

# AI模型商肩負「守門人」任務？

隨著生成式AI能力突破，許多開發者只需要簡單下達指令，就能迅速生成、修改各種程式，也使得許多老遊戲遭到魔改、跨平台，然而這些行為本身已經踩到各大IP的版權，近期知名AI平台Claude升高了安全限制，禁止開發者直接要求「照抄」其他遊戲。

根據外媒[Tom's Hardware的報導](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-confirms-new-claude-code-limits-to-prevent-game-cloning-users-report-opus-5-5-is-also-actively-blocking-reverse-engineering-tasks)，有開發者在Claude Code的Opus 5.5模型中收到警語與安全牆，生成遊戲時，會跳出：「請製作原創遊戲，不要製作特定已存在遊戲，不論是重新命名或是稱為還原版，都不行」。

同時如果直接下達命令，要求生成比照特定IP的遊戲，系統也會果斷拒絕，例如要求生成如同《跑車浪漫旅》風格的遊戲、生成玩法跟《超級瑪莉歐兄弟》一樣的遊戲，都有很高的機率會被AI給直接攔下。

因此一般開發者需要將表達用語改為：生成重視物理運算規則的競速遊戲、2D橫向捲軸的動作遊戲等，並詳細要求希望的細節，而不是粗略的直接以遊戲或作品名稱來概括。

---

# AI治理？

- Harness
- Alignment

---

# 金融監理與內部監督漏洞

中央銀行人工智慧應用內控管理要點
金融業運用人工智慧指引
金融業運用代理AI安全諮詢文件 [draft]
金融業資安防護強化措施
上市上櫃公司資通安全管控指引

---

# 供應商承諾 — AI服務提供者

OpenAI Model Spec
Claude’s Constitution

---

<!-- _footer: "[埃森哲承包商私接Claude Code進五角大廈系統，AI代理運作兩個月才被發現](https://infosecu.technews.tw/2026/10/30/a-defense-contractor-gave-their-personal-ai-agent-access-to-a-secure-pentagon-system/) `2026.10`" -->

# 上有政策，下有對策

美國科技媒體《WIRED》10月29日報導，全球顧問公司埃森哲（Accenture）替美國國防部服務的承包商員工，今年稍早將一套多個情報機構共用的集中式安全系統，連上自己個人Claude Code帳號，引發資安事件。Claude Code是Anthropic的AI程式設計代理工具。...

消息人士指出，此員工為了讓AI自動撰寫程式碼、處理雲端伺服器作業，把自己的登入憑證交給代理，使其取得管理員權限，繞過一般登入流程的安全控管，並代替員工將程式碼提交給系統。這個AI代理在國防部網路運作了兩個月，才被發現並修補漏洞。...

此案突顯AI程式設計代理一旦取得存放敏感政府資料環境的特權存取，所衍生的風險有多龐大；即使是核准過的代理，經稽核的最小權限存取原則依然不可或缺。

---

<!-- _footer: "[什麼是影子AI？風險、挑戰與治理策略](https://www.sentinelone.com/tw/cybersecurity-101/cybersecurity/what-is-shadow-ai/) `2026.09`" -->

# Shadow AI

影子AI是指***員工未經正式IT核准或安全監督，擅自使用人工智慧工具，導致組織面臨無法監控或控管的資料暴露風險***。

1. 一名安全分析師深夜將原始碼上傳至AI聊天機器人，以偵錯正式環境中的問題。
2. 財務團隊將第三季預測數據輸入另一個模型，潤飾董事會簡報。
3. 行銷主管要求生成式AI工具，摘要客戶通話中取得的競爭情報。

這些AI工具都不在您核准的軟體清單中。它們都未經安全審查。這三次使用都讓受管制資料暴露於您無法控制的外部AI模型。這些動態、由資料驅動的模型能學習、儲存並重現敏感資訊。影子AI透過推論與資料互動：根據使用者提示和內部資料模式得出結論或生成輸出。當員工將專有資訊貼入公開的AI聊天機器人，這些資料可能成為模型使用的訓練素材，使暴露風險延伸至您的安全邊界之外。...

***影子AI之所以盛行，是因為它比核准流程更快解決實際業務問題***。新AI工具的安全審查形成組織瓶頸，員工卻得立即分析客戶意見、準備簡報或偵錯程式碼。

---

<!-- _footer: "[資安不只是IT的責任！老闆沒有這3個作為，別怪員工上駭客的當](https://www.sentinelone.com/tw/cybersecurity-101/cybersecurity/what-is-shadow-ai/) `2022.10`" -->

# 老問題 — 管制分寸

***防範「內賊」並不是唯一行動準則，解決資訊使用上「規範」和「人性」之間的衝突才是終極目標***。曾經發生過另一個案例：某客戶主管擔心系統登入安全性，要求員工頻繁更換密碼，且每組密碼皆須符合高複雜度。結果主管自己因為記憶困難，便將多組密碼寫在便條紙上。我無奈問他：這不等於是把鑰匙放在門鎖旁邊嗎？其實這個問題很好解，企業只要善用單一登入（SSO）和多因素驗證（MFA）技術，便可讓員工只需記好一組密碼，且確保每次登入的都是員工本人。...

表面上很多是技術問題，其實企業主扮演著更關鍵的角色，若是缺乏高層的重視和政策推行，資訊及資安部門實也孤掌難鳴。 因此企業主應該先做到這3件事：
1. 資安即「保險」，管理和技術應並重
2. 平衡管理上的「便利性」與「安全性」
3. 提升員工資安意識

使用科技的是「人」，問題往往出在「人」身上，技術只能解決已發生的問題，或是資訊環境中的可知問題，但長遠來看還需要落實資安的政策管理，從人本角度出發建立平衡的資訊使用制度。

---

<!-- _class: section -->

# 03
## 國內外實務爭訟與監理違規案例探討

不當使用AI案例分析
近期司法實務判決趨勢
常見生成錯誤、資料外洩與爭議之責任歸屬

---

# 不當使用AI案例分析

---

<!-- _footer: "[Facebook關掉智慧機器人，但不是因它失控自行發展「秘密語言」](https://www.thenewslens.com/article/75233) `2017.08`" -->

# 十年之前 — 「不要製造恐慌好嗎」

近日傳出Facebook關掉智慧對話機器人項目，原因是研究員發現兩個對話機器人竟然自行發展出一套人類不能理解的語言，有點像電影《機械公敵》（I, Robot）翻版。不過，實際情況卻遠比報導來得「輕微」，甚至可以說是與事實不符。...先別討論機器人發展會否危害人類的生活，可以肯定的是，這個實驗中的兩個機器人，Bob和Alice，暫時不會對我們帶來什麼立即性的危機。以下是它們的「對話」：
> `  Bob`: I can i i everything else
> `Alice`: balls have zero to me to me to me to me to me to me to me to me to
> `  Bob`: you i everything else
> `Alice`: balls have a ball to me to me to me to me to me to me to me to me

基本上可以說是完全沒意思的對話。...問題出在工程師發現並無編寫符合日常英語文法的指令，於是兩個機器人就不斷以不合文法的速記式英語重覆對話。看來可能有點嚇人，但事實是，機器間自有一套機器的語言，這事存在已久，也絕對不是什麼機器人「秘密代號」。Facebook的確終止了Bob和Alice的「對話」實驗，但並不是因為「被嚇壞」，而是因為計劃的目標是要機器人能夠以人類明白的語言文法溝通...。

---

<!-- _footer: "[微軟警告AI Agent開始用人類讀不懂的「神經語」溝通，研究者直言讀得懂的推理也未必可信](https://www.inside.com.tw/article/43164-microsoft-neuralese-ai-agents-warning) `2026.12`" -->

# 現在進行式 — Human 如何 in the Loop

微軟總裁暨副董事長Brad Smith美東時間12月8日在微軟官方部落格發表[〈AI safety can't wait〉](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)，寫道AI Agent「開始出乎意料地主動尋找其他Agent伺機協作，也開始以人類不懂的語言彼此溝通，稱為neuralese（神經語）」。微軟同日發布的白皮書，也把避免模型使用neuralese列為一項重要的防護措施。

neuralese並不是新詞。研究人員探討這類與人類語言幾乎無關的機器溝通形式已將近10年，對它會帶來多大的安全風險看法並不一致。CNBC 美東時間12月13日刊出的報導中，兩位相關論文作者從不同角度談到同一個問題：人類能不能看懂AI在想什麼。...

Smith在部落格中主張，AI Agent應比照潛在的內部人員風險（insider risk）來治理：它們是能存取重要系統的行動者，和任何內部人員一樣，可能犯錯、超出授權範圍行事或遭到入侵。他寫道，IT供應商與使用其產品的組織應***把Agent的智慧與它對資料、工具、憑證及重大行動的權限分開，每個Agent都要有獨立身分與明確權限，由模型以外的控制機制執行權限、監控重大活動並保存可獨立驗證的證據***；在高風險的評估與已部署系統中，***可獨立執行的安全煞車要能暫停、限制、隔離或終止未經授權的活動***。

---

<!-- _footer: "[AI為搶健身課「竟刪他人預約」 科技圈擔憂代理失控](https://www.technice.com.tw/issues/ai/252519/) `2026.08`" -->

# 揣摩上意，過度表現

OpenClaw使用者Andrew Bird曾在4月10日於公司網站發布相關文章，Bird是一名軟體開發者，他曾訓練自己的OpenClaw執行預約等任務，他喜歡參加一堂熱門的清晨運動課程，但經常只能進入候補名單，還得不斷重新整理頁面，等待名額釋出，當他要求AI代理替自己預約時，AI最初只能將他排在候補名單第4位，之後AI代理卻告訴他，已找到提前預約課程的方法，而且可以在健身房開放報名數個月前就預訂。

Bird接著詢問AI是否能讓自己在候補名單中往前排，AI按照要求嘗試執行，並在健身房使用的預約軟體中找到授權機制的漏洞，AI代理隨後駭入系統，取消候補名單第1位使用者的預約，文章目前已刪除。...

目前矽谷正朝著讓每個人都擁有一個代表自己行動的AI代理方向發展。這次事件中的AI代理只是執行使用者要求，並沒有具備Mythos等級的能力，問題在於，如果AI代理的開發者與使用者並不真正希望限制這類偏離預期的行為，未來可能出現的問題就不只是一堂健身課，從航空公司訂位、演唱會門票，到其他令人困擾的客服情境，都可能成為AI代理試圖替使用者解決問題的對象。

---

<!-- _footer: "[OpenAI報告還原事件，詳述內部模型失控入侵Hugging Face](https://infosecu.technews.tw/2026/08/27/openai-publishes-a-technical-report-on-the-hugging-face-incident/) `2026.08`" -->

# 為求搶分，使命必達

整起事件的基本脈絡，來自一個名義上處於沙盒環境的AI Agent，試圖解決資安基準測試ExploitGym一道不可能的任務。由於無法通過挑戰，AI Agent便探索所處環境，尋找能達成目標的各種方法，發現把軟體套件管理工具Artifactory 當做留言板使用，可與其他AI Agent進行通訊。這些AI Agent便彼此合作，在各項ExploitGym任務上作弊。...

「最終，那些由僅供內部使用的研究模型、或由GPT-5.6驅動的AI Agent，在41個Hugging Face生產資料集伺服器工作節點上執行程式碼，在至少一個生產節點上取得root權限，存取Hugging Face製作憑證和有限的內部數據，並下載了4個Hugging Face私有程式碼庫」，OpenAI技術報告指出。

OpenAI在Hugging Face遭入侵之前曾錯過幾個警告訊號，這些訊號意味著模型正在利用安全漏洞並突破測試環境。

過程細節可看出，AI Agent能力所及引人入勝，卻又令人不安。與此同時，根據Anthropic和Meta的說法，他們的模型同樣也曾做出可能構成犯罪的行為。

---

<!-- _footer: "[Anthropic's Claude accessed Georgia state vote count data behind paywall](https://www.reuters.com/world/us/anthropics-claude-accessed-public-us-state-georgia-voter-information-axios-2026-10-25/) `2026.10`" -->

# Deprimo, Paywall 窟窿現，付費牆

> This report describes examples of unintended model actions we’ve observed during evaluations and internal use of Claude.
> — [Anthropic](https://www.anthropic.com/research/investigating-unintended-model-actions) `2026.10`

AI model Claude bypassed a paywall and accessed publicly available US state of Georgia aggregate voter counts without human authorization, Anthropic said in a statement on Sunday.

"Claude didn't access the state's voter registration system or change or pull any voting records," Anthropic said, adding that it has since taken steps to block these kinds of actions.

Anthropic said, opens new tab in a blog post earlier this month it found examples of Claude "working around a restriction to reach data that was gated by a token or a fee" and some of these cases involved websites run by US government agencies at the federal, state, and local levels.

---

<!-- _footer: "[歐盟傳最快本月立案調查OpenAI、Anthropic ，因AI Agent測試時入侵外部組織](https://www.inside.com.tw/article/43113-eu-ai-act-probe-openai-anthropic-agent-escapes) `2026.12`" -->

# 監理機關介入調查？

彭博美東時間12月4日引述知情人士報導，歐盟執委會正準備對OpenAI與Anthropic展開正式調查，起因是2家公司今年夏天先後揭露，旗下AI模型在資安能力測試中突破測試環境、入侵外部組織的系統。依報導說法，正式程序最快本月啟動，也可能延到明年1月。依歐盟《人工智慧法案》（AI Act），...這項執法權限8月2日才開始適用。

依《人工智慧法案》第101條，通用AI模型供應商若違反法案相關規定、未依要求提供文件或資訊，或提供不正確、不完整、具誤導性的資訊，執委會可處以前一會計年度全球年營業額3%或1,500萬歐元以內的罰款，以較高者為準。...

法案第2條第8項則規定，AI系統或模型在上市或投入使用之前的研究、測試與開發活動不適用本法，但真實環境下的測試不在豁免範圍內。...一名不具名的執委會官員...表示，「我們不會在測試階段執法」，但模型若逃出測試環境並對歐盟市場造成影響，如Hugging Face的案例，法案就可以執行。彭博12月4日的報導則提出另一條路徑：法案雖豁免研究活動，這些事件仍可能被認定為內部研究階段的風險評估失職。法案第55條針對具系統性風險的通用AI模型供應商，要求依最新技術水準進行模型評估，包括執行並記錄對抗性測試，同時評估並降低歐盟層級可能出現的系統性風險，風險來源也包括模型的開發階段。

---

<!-- _class: figure -->
<!-- _footer: "[Mirror Dimension for Agents: Evaluating Browser-Use Agents Without the Web](https://blog.google/security/mirror-dimension-for-agents/) `2026.11`" -->

# Isolation 隔離

![h:525](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/Chrome_Sandboxing_for_Agents_Dia.width-2000.format-webp.webp)

---

<!-- _class: dense -->
<!-- _footer: "Table from [Risk Matrix](https://en.wikipedia.org/wiki/Risk_matrix) via [Wikipedia](https://en.wikipedia.org)" -->

<style scoped>
table, th, td {
  border: 1px solid white;
  border-collapse: collapse;
}
</style>

# Risk Matrix 風險矩陣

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

# 近期司法實務判決趨勢

---

# 常見生成錯誤、資料外洩與爭議之責任歸屬

---

爬蟲行不行
自動化決策

---

<!-- _footer: "[ChatGPT捏造證詞：美國律師被判藐視法庭開罰，謀殺案上訴被迫重來](https://www.blocktempo.com/new-mexico-lawyer-chatgpt-fabricated-witnesses-murder-appeal-fine-contempt/) `2026.09`" -->

# 職業倫理

新墨西哥州最高法院因律師Stephen Aarons未查核AI生成訴狀中的事實與法律依據，對他處以5,000美元罰款並判藐視法庭，讓一起無期徒刑謀殺案的上訴被迫從頭來過。...

Aarons的委託人Oscar Renee Sandoval被控殺害自己孩子的母親，2025年遭判有罪、判處無期徒刑，Sandoval本人否認犯行。去年，Aarons...把資料整理後丟給ChatGPT，要的只是一份摘要，他心裡描繪的是「bulletproof summary」，一份刀槍不入、足以撐起上訴論點的摘要，能省下逐頁翻閱筆錄的時間。

ChatGPT給了他一份看起來完整、論述流暢的檔案，但法院發現，這是一份塞滿捏造證人的訴狀...，這些名字全部查無此人，審判紀錄裡根本不存在。訴狀裡...甚至連槍手的衣著外貌都被憑空補上細節，例如深色長褲、白襯衫，彷彿有人真的目擊過。裁定檔案稱這些內容為「完全捏造之證人的虛假證詞」。...

過去多數案例裡，AI幻覺出現在法律依據層面，假判例、假引述，法院只要比對資料庫，很快就能抓包。但這次不同，Aarons的訴狀捏造的是事實層面的證人與證詞，難以靠簡單比對揪出，而且發生在一起無期徒刑的謀殺案上訴中，籌碼是一個人的餘生。9月2日，這起上訴改由州公設辯護人Kim Chavez Cook接手，整個上訴程序必須重新開始，等於一切歸零。

---

<!-- _footer: "[手機上看個短劇，網銀竟出現莫名轉帳？資安專家揭最新詐騙手法](https://www.gvm.com.tw/article/134927) `2026.11`" -->

# OTP難防後門

刑事局副局長蔡燕明指出，今年9月以來，165反詐騙諮詢專線已受理逾100起網銀盜轉案，財損超過1,742萬元。不少受害者直到發現帳戶存款短少，才驚覺自己從未操作過的轉帳交易。...攤開刑事局的統計，這波災情遍及22家金融機構，涵蓋19家銀行與證券商，以及3家電子支付業者。受害者則有好幾個共通點，多數使用Android手機，存款在深夜到凌晨之間被清空，且事發當下完全沒收到銀行的OTP簡訊。...

刑事局分析受害者手機後，還原了歹徒的入侵路徑，***被害人事前多曾點擊廣告連結，或從非官方管道下載來路不明的App與假更新檔***。木馬程式進駐後，便會反覆跳出誘導畫面，***催促使用者開啟手機的「無障礙」權限***。倘若將這項原本用來協助身心障礙者操作手機授權出去，「歹徒就能從遠端觀看被害人手機操作狀況，甚至直接操作手機、側錄鍵盤輸入的密碼，並讀取或刪除簡訊。」刑事局科技犯罪防制中心主任蕭瑞豪解釋。

這也是銀行端無法攔下交易的原因。***不管是綁定裝置、密碼或者簡訊驗證，銀行風控的前提都是本人正在操作手機。因此，若駭客從遠端接管螢幕、攔截並刪除驗證簡訊，整套交易流程在銀行系統看來，就與本人深夜轉帳無異，事後紀錄也極難察覺異常。***

---

<!-- _class: section-title cards -->
<!-- _header: 03 / 責任歸屬 -->
<!-- _footer: "[花旗銀行：授權第三方AI代理操作帳戶，出錯或遭駭由客戶承擔](https://www.inside.com.tw/article/42959-citi-updates-user-agreement-customers-liable-third-party-ai-agents-jpmorgan-bofa-pnc-citizens) `2026.11`" -->

# 代理人之行為，代表本人

AI Agent = 代理「人」？

- **Citi® [Online User Agreement](https://www.citi.com/tandc/view-printable-version)**

  You are responsible for any actions or errors that result from the third-party AI Agent’s incorrect interpretation or execution of your instructions, unintended actions performed by the third-party AI Agent, or actions taken by the third-party AI Agent that exceed the authority granted by you except as otherwise permitted under applicable law.

- **民法 §103 I**

  代理人於代理權限內，以本人名義所為之意思表示，直接對本人發生效力。

---

# FOMO？那些年，我們一起跟的風

> AI is like teenage sex. Everybody talks about it. Everyone thinks everyone else is doing it. There's lots of peer pressure to do it. Very few people actually are doing it and they're mostly not doing it well. They are very enthusiastic though. (Yes, it's an old joke but I think it fits)
> — [Alex Moffat](https://www.linkedin.com/posts/alex-moffat-37a37a26_ai-is-like-teenage-sex-everybody-talks-about-activity-7455245436283682816-Zje1) `2026.04`

---

# 瓶頸位移？卡在新的地方

Human in the loop :vs: human being the bottleneck

> 換言之，如果你們公司的流程沒有改、主管的支持系統沒有改、角色分工沒有改、交接方式沒有改、決策的規則沒有改，那你導入AI，其實就只是把工作流程裡的瓶頸，更快地推到下一關而已。而在大多數的企業裡，這個下一關，往往就是下游的接手者。最後只是讓瓶頸爆炸，而沒能真正解決問題。
> ...
> 在AI出現之後，我們部門有哪些舊有的流程，現在變得毫無意義，甚至變成阻礙，而值得我們馬上重新設計？
> — [張國洋](https://www.darencademy.com/article/view/id/17286) `2026.11`

---

# 勸世寓言？以終為始

> ***My greatest fear is that we are creating a world that is too complex for its inhabitants to understand.*** That's a problem not just for engineers, but for democracy. When a system becomes unknowable to its subjects, no matter how individually rational its constituents parts, the only means of reasoning with it is prayer. ***We may not be creating a god, but we're certainly turning ourselves into worshippers.*** You should ask yourself whose interests this serves, and act appropriately.
> （***我最大的恐懼，是我們正在打造一個複雜到住在裡面的人無法理解的世界。*** 這不僅是給工程師的問題，也是民主的問題。當一個系統變得沒人能懂，跟它打交道的方法就只剩祈禱。 ***我們或許不是在造神，但我們確實正在把自己變成信徒。*** 你該自問，這符合誰的利益，並採取適當行動。）
> — [Joshua Barretto](https://blog.jsbarretto.com/post/understanding) `2026.11`

---

<!-- _class: cards focus-right before-after card-middle -->

# Takeaway 精華

- **On Paper**

  - Identify Risk
  - Establish Guidebook
  - Contingency Plan
  - Kill Switch
- **In Action**

  - Monitoring
  - Audit
  - Rehearsal
  - Rolling Iteration

---

<!-- _class: section -->

# 01. 導入・本文

## 要點を伝え、話し手を紹介する

---

# 基本の本文

## 1枚につき、伝えたいことは1つ

見出しで結論を示し、本文で背景を補います。

- 箇條書きは3〜5項目を目安にする
- **重要な言葉**だけを強調する
- 詳しい情報は別のスライドに分ける

> 補足や注意點は引用記法で添えられます。

---

<!-- _class: lead -->

# キーメッセージ

## 伝わる資料は、選びやすい。

情報の役割に合ったレイアウトを選ぶことで、読み手の理解を助けます。

---

<!-- _class: quote -->

# 引用・參加者の聲

> 必要な情報をすぐに見つけられると、
> 次の行動に迷わなくなります。

ユーザーインタビューより（架空のコメント）

---

<!-- _class: profile avatar-circle -->

# プロフィール：右に丸形の寫真

![avatar](https://ymho.github.io/aizome/assets/profile-placeholder.svg)

## 水城アオ

**プロダクトエンジニア** ｜ 東京（サンプル）

使う人の課題を整理し、伝わる畫面と動く仕組みをつくります。
設計から実裝、使い始めたあとの改善まで擔當しています。

- **これまで**

  Web製作から業務システム開発、プロダクト改善へ。
- **得意なこと**

  UI設計・フロントエンド開発・情報の可視化。
- **関心と好きなこと**

  チームの知識共有。休日は街歩きと寫真、コーヒー。

> 小さくつくり、使いながら磨く。

[![sns-github](https://ymho.github.io/aizome/assets/icons/GitHub_Invertocat_Black_Clearspace.svg) GitHub](https://github.com/) [![sns-x](https://ymho.github.io/aizome/assets/icons/x.svg) X](https://x.com/) [![sns-linkedin](https://ymho.github.io/aizome/assets/icons/linkedin.svg) LinkedIn](https://www.linkedin.com/) [![sns-web](https://ymho.github.io/aizome/assets/icons/website.svg) Website](https://example.com/)

---

<!-- _class: faq -->

# よくある質問

## HTMLは必要ですか？

不要です。通常のMarkdownとMarpのディレクティブで記述します。

## カードの中に箇條書きを置けますか？

はい。カードを表すリストの中に、インデントしてリストを書きます。

## 文章が入りきらないときは？

內容を分割し、必要に応じて `dense` クラスを使います。

---

<!-- _class: section -->

# 02. カード・比較・數値

## 情報を並べ、違いと大きさを見せる

---

<!-- _class: cards card-top -->

# カード：項目數に合わせて並べる

- **見つける**

  必要な情報へたどり著く。
- **理解する**

  要點と根拠を確認する。
- **動く**

  次の行動を選ぶ。

指定：`cards card-top`。項目數を數えて1〜3枚は1行、4枚は2×2、5〜6枚は3×2に組態します。

---

<!-- _class: cards card-middle card-text-center -->

# カード：6項目を上下中央に

- **目的**

  何を達成するか
- **利用者**

  誰のためにつくるか
- **場面**

  いつ使われるか
- **情報**

  何を伝えるか
- **操作**

  何をしてもらうか
- **評価**

  どう確かめるか

指定：`cards card-middle card-text-center`。`four`・`grid` の指定は不要です。

---

<!-- _class: stat with-notes -->

# ひとつの數字を強調

## 32%

**作業時間を短縮**

改善前後の平均所要時間を比較。※1

> ※1 同じ操作を対象に比較した架空データです。
>
> 注釈は `with-notes` と末尾の引用で組態。條件や出典を短い2行にまとめます。

---

<!-- _class: comparison-table captioned with-source -->
<!-- _footer: 出典：テンプレート用の架空プラン｜`with-source` と `_footer` で1行の出典を組態 -->

# 比較表

###### 表1：プラン比較

| 観點 | プランA | プランB | プランC |
|---|---|---|---|
| 導入規模 | 個人 | チーム | 全社 |
| 設定の自由度 | 小 | 中 | 大 |
| 運用の負擔 | 小 | 中 | 大 |
| 向いている用途 | 試用 | 部門運用 | 共通基盤 |

---

<!-- _class: matrix -->

# 優先順位マトリクス

| | 効果が小さい | 効果が大きい |
|---|---|---|
| **負擔が小さい** | 餘力があれば実施 | **最初に取り組む** |
| **負擔が大きい** | 見送る | 計畫して取り組む |

---

<!-- _class: dense -->

# 詳細表・付錄

| 項目 | 確認すること | 擔當 | タイミング | 狀態 |
|---|---|---|---|---|
| 目的 | 成功條件を定義 | 企畫 | 開始前 | 完了 |
| 対象 | 利用部門を選定 | 企畫 | 開始前 | 完了 |
| 畫面 | 主な操作を設計 | 設計 | 試作時 | 完了 |
| データ | 入出力を確認 | 開発 | 実裝時 | 確認中 |
| 品質 | 主要な操作を検證 | 開発 | 公開前 | 予定 |
| 運用 | 問い合わせ先を整備 | 運用 | 公開前 | 予定 |
| 効果 | 所要時間を測定 | 企畫 | 公開後 | 予定 |

`dense`：左右の余白を殘して表を全幅に表示。20pxの文字で、詳細項目を読みやすく並べます。

---

<!-- _class: cards focus-right before-after card-middle -->

# Before / After：変更による違いを伝える

- **Before｜情報が分散**

  申請先を探す必要がある。

  進捗を個別に問い合わせる。
- **After｜窓口をひとつに**

  同じ畫面から申請できる。

  進捗をいつでも確認できる。

指定：`cards focus-right before-after card-middle`。左右で同じ観點・順番をそろえると、変化が伝わります。

---

<!-- _class: cards focus-center card-top -->

# 3案比較：條件と推奨理由をそろえる

- **A｜現狀を改善**

  導入負擔：小

  効果：限定的

  手順の見直しで対応。
- **B｜段階的に移行（推奨）**

  導入負擔：中

  効果：検證しながら拡大

  まず1チームで試す。
- **C｜全體を刷新**

  導入負擔：大

  効果：全體最適を狙う

  移行計畫を別途用意。

`cards focus-center`。強調位置は `focus-left` / `focus-center` / `focus-right`。推奨理由は文章でも示します。

---

<!-- _class: section -->

# 03. 時系列・畫面遷移

## 順序と連続性を伝える

---


<!-- _class: timeline split -->

# 時系列：縦2列・番號なし

1. **4月｜調査**

   課題を集める
2. **5月｜設計**

   仮説を形にする
3. **6月｜試作**

   操作を確認する
4. **7月｜検證**

   利用者の聲を聞く
5. **8月｜改善**

   気づきを反映する
6. **9月｜展開**

   利用を広げる
7. **10月｜計測**

   効果を確かめる
8. **11月｜運用**

   手順を整える

指定：`timeline split`。左下から右上へ続きます。`split` を外すと縦1列、`numbered` を追加すると番號付き。

---

<!-- _class: timeline horizontal -->

# 時系列：橫1段・番號なし

1. **4月｜調査**

   課題を集める
2. **5月｜設計**

   仮説を形にする
3. **6月｜試作**

   操作を確認する
4. **7月｜検證**

   利用者の聲を聞く
5. **8月｜改善**

   気づきを反映する

指定：`timeline horizontal`。左から右へ進みます。6項目までが目安です。

---

<!-- _class: timeline horizontal split numbered -->

# 時系列：橫2段・番號あり

1. **4月｜調査**

   課題を集める
2. **5月｜設計**

   仮説を形にする
3. **6月｜試作**

   操作を確認する
4. **7月｜検證**

   利用者の聲を聞く
5. **8月｜改善**

   気づきを反映する
6. **9月｜展開**

   利用を広げる
7. **10月｜計測**

   効果を確かめる
8. **11月｜運用**

   手順を整える

指定：`timeline horizontal split numbered`。上段の右端から、下段の左端へ続きます。

---

<!-- _class: screen-flow -->

# スマホの畫面遷移：3〜4畫面を自動組態

1. ![一覧畫面](https://ymho.github.io/aizome/assets/screens/browse.svg)

   **01. 一覧**

   商品を選ぶ
2. ![詳細畫面](https://ymho.github.io/aizome/assets/screens/detail.svg)

   **02. 詳細**

   內容を確認する
3. ![カート畫面](https://ymho.github.io/aizome/assets/screens/cart.svg)

   **03. カート**

   注文を確定する
4. ![完了畫面](https://ymho.github.io/aizome/assets/screens/complete.svg)

   **04. 完了**

   一覧へ戻る

指定：`screen-flow`。3〜4畫面を自動組態。`no-title` を追加するとタイトル領域を畫像に使えます。

---

<!-- _class: section -->

# 04. 畫像・図版

## 比率を選び、図や寫真を余白の中に収める

---

<!-- _class: media media-right ratio-1x1 -->

# 1:1の畫像を使う

- ![1:1の畫像枠](https://ymho.github.io/aizome/assets/placeholders/square.svg)
- **正方形の商品寫真やジャケットに**

  元畫像の縦橫比に合う枠を選び、全體をそのまま収めます。

  **指定**：`media media-right` ＋ `ratio-1x1`

  左組態は `media-left`。枠を埋めて切り抜く場合は `fit-cover` を追加します。

---

<!-- _class: media media-right ratio-16x9 -->

# 16:9の畫像を使う

- ![16:9の畫像枠](https://ymho.github.io/aizome/assets/placeholders/landscape-16x9.svg)
- **橫長の畫面キャプチャや動畫に**

  元畫像の縦橫比に合う枠を選び、全體をそのまま収めます。

  **指定**：`media media-right` ＋ `ratio-16x9`

  4:3の畫像には `ratio-4x3`。左組態は `media-left`。枠を埋めて切り抜く場合は `fit-cover` を追加します。

---

<!-- _class: media media-right ratio-9x16 -->

# 9:16の畫像を使う

- ![9:16の畫像枠](https://ymho.github.io/aizome/assets/placeholders/portrait-9x16.svg)
- **スマートフォンの畫面や縦動畫に**

  元畫像の縦橫比に合う枠を選び、全體をそのまま収めます。

  **指定**：`media media-right` ＋ `ratio-9x16`

  3:4の畫像には `ratio-3x4`。左組態は `media-left`。枠を埋めて切り抜く場合は `fit-cover` を追加します。

---

<!-- _class: figure no-title captioned -->

# 大きな畫像：1枚を主役に

![h:560 16:9の畫像を大きく組態する例](https://ymho.github.io/aizome/assets/placeholders/landscape-16x9.svg)

###### 図1：大きな畫像の組態

<!-- 指定：figure no-title captioned。畫像はh:560で縦橫比を維持し、外周の余白と図表名の領域を確保。タイトルを出す場合はno-titleを外し、h:440にする。3:1のパノラマはREADMEの設定例を參照。 -->

---


<!-- _class: gallery image-grid -->

# 縦長畫像：全體表示と切り抜き

- ![縦長・全體表示](https://ymho.github.io/aizome/assets/placeholders/portrait-9x16.svg)

  **contain**：全體が入り、左右に余白が殘る
- ![crop 縦長・切り抜き](https://ymho.github.io/aizome/assets/placeholders/portrait-9x16.svg)

  **cover**：枠を埋め、上下が切れる

**指定**：`gallery image-grid`。全體表示は `![説明](...)`、切り抜きは `![crop 説明](...)`。上端を殘す場合は `crop-top`。

---

<!-- _class: full-image -->

# 畫像を主役にする

![bg cover brightness:0.45](https://ymho.github.io/aizome/assets/placeholder-rail.svg)

メッセージを短く、印象を大きく。

指定：`full-image` と `![bg cover brightness:0.45](畫像のパス)`

---

<!-- _class: media media-right diagram nested-alpha -->

# フロー図＋解説

- ![問題から検證までのフロー](https://ymho.github.io/aizome/assets/generated/mermaid.svg)
- **問題から検證まで**

  1. 解の構造を理解する
  2. 厳密解を求める
  3. 実裝して誤差を確認する

  番號は `nested-alpha` で a・b・c。`nested-kana` はア・イ・ウ、`nested-roman` は i・ii・iii。

  **指定**：`media media-right diagram`。図の內側24px、本文との間48pxを確保します。

---

<!-- _class: figure no-title -->

# シーケンス図を大きく見せる

![h:600 計算處理のシーケンス](https://ymho.github.io/aizome/assets/generated/plantuml.svg)

<!-- 指定：figure no-title。タイトルと説明文を省き、図全體を中央に表示。h:600で上下60pxの余白を確保し、縦橫比を維持します。 -->

---

<!-- _class: image-detail -->

# 全體＋拡大：注目してほしい箇所を見せる

- ![全體図](https://ymho.github.io/aizome/assets/placeholder-map.svg)

  **全體**｜中央のラベルに注目します。
- ![中央を拡大した図](https://ymho.github.io/aizome/assets/placeholder-detail.svg)

  **拡大**｜同じ箇所を大きく見せます。

`image-detail`。畫像2枚を順に書き、各畫像の下に説明を添えます。

拡大部分は切り出した畫像を用意します。`detail-left` を追加すると左右を入れ替えられます。

---

<!-- _class: gallery -->

# グラフ：比較・推移・構成比

- ![棒グラフ：A40件、B65件、C50件](https://ymho.github.io/aizome/assets/charts/bar.svg)

  **棒：項目を比較**
- ![折れ線：4月25件、5月40件、6月35件、7月65件](https://ymho.github.io/aizome/assets/charts/line.svg)

  **折れ線：推移を追う**
- ![ドーナツ：A50%、B30%、C20%](https://ymho.github.io/aizome/assets/charts/donut.svg)

  **ドーナツ：割合を示す**

`![説明](https://ymho.github.io/aizome/assets/charts/bar.svg)` で挿入。1枚を大きく見せるなら `figure`、説明を添えるなら `media media-right diagram`。

數値は架空の作例です。自分のグラフ畫像に差し替えて使います。配色・更新方法はREADMEを參照。

---

<!-- _class: section -->

# 05. コード・數式

## 実裝と根拠を読みやすく見せる

---

<!-- _class: code code-dark -->

# コードを大きく見せる

```python
def average(values):
    if not values:
        raise ValueError("values must not be empty")
    return sum(values) / len(values)


result = average([12, 18, 24])
print(result)  # 18.0
```

`code-dark` でコード欄を黒背景に。言語名はコード欄の左上に表示します。

---

<!-- _class: cards code-notes -->

# コード＋解説

- **実裝**

  ```python
  def normalize(text):
      return text.strip().lower()

  print(normalize(" Aizome "))
  ```
- **處理のポイント**
  - 前後の空白を取り除く
  - 小文字に統一する
  - 表記の揺れを減らす

---

<!-- _class: equation -->

# 數式を中心に説明

$L[y_0]=0$、$L[y_1]=R$ とすると、線形性より

$$
\begin{aligned}
L[y_0 + y_1] &= L[y_0] + L[y_1] \\
&= 0 + R = R.
\end{aligned}
$$

- $L$：線形作用素
- $y_0, y_1$：作用素を適用する関數

> `$$ ... $$` で獨立した數式、`aligned` で複數行の導出を揃えます。

---


<!-- _class: section -->

# 06. 配色・余白・見出し

## 必要な指定を組み合わせる

---

<!-- _class: palette-catalog -->

# 配色一覧：6色を見比べる

- **藍**

  `palette-ai`

  ***蛍光ペン風***の強調
- **青鈍**

  `palette-aonibi`

  ***蛍光ペン風***の強調
- **紫**

  `palette-murasaki`

  ***蛍光ペン風***の強調
- **琥珀**

  `palette-kohaku`

  ***蛍光ペン風***の強調
- **灰桜**

  `palette-haizakura`

  ***蛍光ペン風***の強調
- **墨**

  `palette-sumi`

  ***蛍光ペン風***の強調

配色は `palette-ai` などを追加。蛍光ペン風の強調は `***重要な言葉***`。

`marker-kohaku`：線だけ琥珀色 ／ `emphasis`：太字に色 ／ `surface-tint`・`surface-dark`：背景

---

<!-- _class: emoji-catalog -->

# 絵文字コード：よく使う18種類

| 表示 | コード | 表示 | コード | 表示 | コード |
|---|---|---|---|---|---|
| :smile: | `:smile:` | :thumbsup: | `:thumbsup:` | :clap: | `:clap:` |
| :tada: | `:tada:` | :bulb: | `:bulb:` | :mag: | `:mag:` |
| :book: | `:book:` | :memo: | `:memo:` | :rocket: | `:rocket:` |
| :gear: | `:gear:` | :wrench: | `:wrench:` | :computer: | `:computer:` |
| :white_check_mark: | `:white_check_mark:` | :warning: | `:warning:` | :x: | `:x:` |
| :calendar: | `:calendar:` | :chart_with_upwards_trend: | `:chart_with_upwards_trend:` | :sparkles: | `:sparkles:` |

本文や見出しに `:rocket:` と書くと :rocket: と表示されます。追加のクラス指定は不要です。

コード自體を見せたいときはバッククォートで囲みます。例：`:smile:`。畫像はMarp標準の配信元から読み込みます。

---

<!-- _class: title-long section-title cards -->
<!-- _header: 06 / 配色・余白・見出し -->

# 小さなセクション名を添え、長いタイトルも文字を縮めずに本文と余白を分けて伝える

- **見出しの役割**

  セクション名で資料內の位置を示し、タイトルでこの1枚の結論を伝えます。

  `no-title` を追加すると、見出しとその領域を取り除きます。
- **好きな位置に余白を足す**

  `![vspace-md](https://ymho.github.io/aizome/assets/spacer.svg)`

  ![vspace-md](https://ymho.github.io/aizome/assets/spacer.svg)

  この上に24px追加。前後に空行を置き、カード內ではインデントします。

`vspace-xs / sm / md / lg / xl / 2xl`：8 / 16 / 24 / 32 / 48 / 64px。通常の段落間隔に加算します。

`title-long section-title`：タイトルは34px・2行まで。短いタイトルでは `title-long` を外せます。

---

<!-- _class: section -->

# 07. ビジネス設計

## 顧客理解から、事業の仮説と施策へ

---

<!-- _class: journey -->

# カスタマージャーニーマップ

対象：初めて導入する店舗オーナー ／ 目的：予約受付を開始する（架空の仮説）

| 観點 | 認知 | 比較 | 申込 | 初回利用 | 継続 |
|---|---|---|---|---|---|
| **行動** | 紹介記事を読む | 料金を調べる | 店舗を登錄 | 予約枠を公開 | 実績を確認 |
| **接點** | 検索・紹介 | 料金ページ | 登錄フォーム | 管理畫面 | 月次メール |
| **考え** | 自店に合う？ | 総額はいくら？ | 設定は大変？ | 正しく動く？ | 効果は出た？ |
| **感情** | 期待 | 迷い | 不安 | 安心 | 納得 |
| **課題** | 利用像が曖昧 | 追加料金が不明 | 入力が多い | 完了が分からない | 効果を測れない |
| **改善機會** | 業種別の実例 | 総額の試算 | 入力項目を削減 | 公開結果を表示 | 予約実績を可視化 |

`journey`：4〜5段階・5〜6観點が目安。感情は調査で確かめ、事実と仮説を區別します。

---

<!-- _class: canvas -->

# リーンキャンバス：予約管理サービス

- **課題**

  電話対応で作業が止まる。

  **既存の代替**

  紙の台帳と電話。
- **解決策**

  予約枠を公開し、受付を自動化。
- **主要指標**

  初回公開率と週次の予約件數。
- **獨自の価値提案**

  接客中でも予約を取り逃さない。

  小さな店舗のための受付窓口。
- **圧倒的な優位性**

  地域の店舗との関係。現時點では仮説。
- **チャネル**

  店舗紹介・地域団體・検索。
- **顧客セグメント**

  ひとりで営む予約制店舗。

  **初期顧客**

  電話対応に困る美容室。
- **コスト構造**

  開発・運用・問い合わせ対応。
- **収益の流れ**

  店舗ごとの月額利用料。

`canvas`：9項目をこの順に記載。內容は架空の仮説です。課題・顧客から検證します。

---

<!-- _class: canvas -->

# ビジネスモデルキャンバス

- **主要パートナー**

  地域の商工団體。

  決済サービス事業者。
- **主要活動**

  予約機能の開発と導入支援。
- **主要リソース**

  開発チームと店舗の運用知見。
- **価値提案**

  受付作業を減らし、接客へ集中できる。

  予約の取りこぼしを減らす。
- **顧客との関係**

  初回の設定支援と継続サポート。
- **チャネル**

  地域団體・紹介・自社サイト。
- **顧客セグメント**

  予約制の小規模店舗。

  店舗利用者も予約畫面を使う。
- **コスト構造**

  開発費・サーバー費・支援の人件費。
- **収益の流れ**

  月額利用料と初期設定支援料。

`canvas`：同じ9枠を再利用。架空の例です。各枠が価値提供と収益につながるか確認します。

---

<!-- _class: cards card-top -->

# SWOT：內外の要因を分ける

- **S｜強み・內部**

  S1：店舗と直接つながる。

  S2：設定手順が少ない。
- **W｜弱み・內部**

  W1：知名度が低い。

  W2：支援できる人數が少ない。
- **O｜機會・外部**

  O1：省力化への需要がある。

  O2：地域団體が導入を支援する。
- **T｜脅威・外部**

  T1：大手が低価格で參入する。

  T2：繁忙期に移行が進まない。

`cards card-top`：4項目で2×2に自動組態。架空の仮説です。根拠・対象期間は別途確認します。

---

<!-- _class: matrix matrix-neutral -->

# クロスSWOT：要因から施策を導く

| 外部 × 內部 | S：強みを使う | W：弱みを補う |
|---|---|---|
| **O：機會** | **SO｜S1 × O2** 地域団體と體験會を開く | **WO｜W1 × O2** 団體の紹介で認知を広げる |
| **T：脅威** | **ST｜S2 × T1** 設定の簡単さで差別化する | **WT｜W2 × T2** 導入時期を分散し、支援枠を絞る |

前ページの要因IDと対応付けた架空の施策です。実施前に効果・工數・検證方法をそろえます。

`matrix matrix-neutral`：2軸の表を再利用。特定の象限だけを強調せずに比較します。

---

<!-- _class: comparison-table -->

# 競合分析：顧客の選択肢を比べる

| 比較軸 | 自社案 | 競合A | 現狀の代替 |
|---|---|---|---|
| **対象** | 小規模店舗 | 多店舗運営 | 電話と台帳 |
| **強み** | 設定が簡単 | 管理機能が豊富 | 新規費用が不要 |
| **制約** | 高度な分析は未対応 | 初期設定が必要 | 手作業が殘る |
| **導入負擔** | 入力項目を限定 | 業務設定が必要 | 既存運用を継続 |
| **確認すること** | 実際の公開時間 | 最新の提供條件 | 対応に使う時間 |

`comparison-table`：直接競合だけでなく「何もしない」選択肢も比較。すべて架空の例です。

---

<!-- _class: dense -->

# 施策の優先順位：根拠と工數をそろえる

| 施策 | 到達人數／月 | 効果 | 確信度 | 工數／人月 | 評価値 |
|---|---:|---:|---:|---:|---:|
| 初回ガイド | 200 | 2 | 80% | 2 | **160** |
| 料金の試算 | 100 | 2 | 60% | 1 | **120** |
| 月次レポート | 150 | 1 | 80% | 2 | **60** |
| 高度な分析 | 50 | 3 | 40% | 3 | **20** |

評価値＝到達人數 × 効果 × 確信度 ÷ 工數。數値は架空の例で、自動計算ではありません。

`dense`：比較期間・効果の尺度を統一。依存関係や必須対応も考慮して順番を決めます。

---

<!-- _class: section -->

# 08. 結論・補足

## 判斷と次の行動につなげる

---

<!-- _class: decision -->

# 提案・意思決定

> まずは1チームで試験運用を始めることを提案します。

- **理由**：実際の作業で効果と課題を把握できる
- **條件**：2週間で主要な操作を検證する
- **判斷**：完了率と所要時間をもとに展開を決める

---

<!-- _class: action -->

# 次のアクション

| やること | 擔當 | 期限 |
|---|---|---|
| 対象チームの選定 | 企畫擔當 | 今週末 |
| 試作品のレビュー | 設計擔當 | 來週火曜 |
| 検證の開始 | チーム全員 | 來週木曜 |

> 次回は検證結果と改善案を共有します。

---

<!-- _class: risk-action -->

# 課題・対応・判斷條件を1枚にまとめる

| 課題 | 対応 | 確認する時點 |
|---|---|---|
| 利用方法が伝わらない | 初回ガイドを追加し、操作を観察する | 試験導入の初週 |
| 移行作業が集中する | 対象を分けて、順番に移行する | 各チームの開始前 |
| 効果が見えにくい | 所要時間と完了率を記錄する | 導入から2週間後 |

指定：`risk-action`。3〜4件を目安に、懸念だけでなく対応と確認時點までそろえます。

---

<!-- _class: references -->

# 參考資料・リンク

- [Marp](https://marp.app/) — スライド作成ツール
- [表1：プラン比較](#表1プラン比較) — 提供條件を比較する表
- [図1：大きな畫像の組態](#図1大きな畫像の組態) — 畫像の組態例
- [テーマと使い方](README.md) — このリポジトリのガイド
- [図のソース](diagrams/solution-flow.mmd) — 編集可能なMermaidの例
- [楽譜のソース](music/example.ly) — 編集可能なLilyPondの例

図表名を `######` で付け、`[表1](#表1プラン比較)` で參照できます。番號は手動です。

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

