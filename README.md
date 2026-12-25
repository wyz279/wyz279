# 吳昀蓁 Wu Yun-Chen

## 💻 實作專案

開發時使用 Claude、Gemini 等 AI 工具協助產生程式碼與除錯；規格制定、設計取捨與測試驗收由我負責。

### 龍夢：AI 多角色互動敘事 RPG 
`人工智慧實務專題` · `2026 秋` · `6 人小組`

玩家在 2D 世界中與 NPC 自由對話、推進劇情的敘事 RPG，共 8 個場景、5 種結局。NPC 由共用的 Qwen2.5-7B 基底模型搭配 8 組 LoRA 微調驅動；後端掌控遊戲狀態，模型只能提出候選對話，經審查與規則驗證後才會寫入。

- **專案技術**：Python、FastAPI、SQLite、Qwen2.5-7B LoRA 微調、vLLM、Next.js、Phaser、Docker
- **我負責**（故事規則與 LoRA 訓練）：
  - 制定故事數值規格（好感度、信任度、篡奪值、真相度），實作三階段劇情推進、支線事件、尾聲與五種結局判斷，以及回合保底機制
  - 設計 Narrator 判讀 Prompt 與兩輪語意分類，判斷玩家立場與好感度變化
  - 訓練門梅司文托、維塔、艾倫、維達利亞等角色的 LoRA，補充維達利亞的訓練資料並完成重訓與驗收
  - 製作場景卡、NPC 自我介紹與開場對話等劇情呈現
  - 撰寫故事規則測試、Narrator 探測與模型連線測試腳本
- 🔗 [GitHub](https://github.com/sophia112306/rag-npc-game) ｜ [海報](https://drive.google.com/file/d/1Tv4uGuyUx0RZObs6oOJdl9YtJGp2Vnbf/view?usp=drive_link) ｜ [Demo 影片](https://drive.google.com/file/d/1bCJMwHa9dULVLnE6UKN7_yzMqqFmxG7-/view?usp=drive_link) ｜ [說明文件](https://drive.google.com/file/d/1ri1M3c_NYpGHfRIzBVkl5_k0fV9ThLON/view?usp=drive_link)

### 忘紀 AI 個人化數位手札 
`生成式AI：文字與圖像生成的原理與實務` · `2026 秋` · `個人專案`

像傳訊息一樣隨手記下文字、照片、貼圖與語音，一鍵由 AI 整理成你口吻的圖文手札。資料全部存在瀏覽器，照片不會傳給 AI。

- **技術**：HTML、CSS、JavaScript（純前端）、Groq API、GitHub Pages
- **功能**：六種寫作風格與視覺主題、行事曆與關鍵字搜尋、心情追蹤與 AI 月回顧、PNG 匯出與備份
- **AI 設計**：要求模型輸出 JSON，程式逐條驗證，不合格附上原因最多重試 3 次；照片不送給 AI，只用前後訊息推測照片內容
- 🔗 [線上 Demo](https://wyz279.github.io/wangji/) ｜ [GitHub](https://github.com/wyz279/wangji) ｜ [說明影片](https://youtu.be/svaOwBFAuSI) ｜ [說明文件](https://drive.google.com/file/d/1JS1AQZmhgkP58klGhAFM7AHJRoOcESLM/view?usp=drive_link)

### CampuShare 校園二手交易平台
`資料庫管理` · `2026 春` · `5 人小組`

整合販售（含贈送）、出租、徵購、徵租多種交易模式的政大校園二手平台，含聊天室、面交預約、雙向評價、信用評分與違規檢舉機制。

- **專案技術**：Node.js（Express）、MySQL、JavaScript、JWT
- **我負責**：ERD 與關聯式綱要設計（含正規化）、後端 API 與對應資料庫、部分頁面前後端串接、專案時程規劃
- 🔗 [GitHub](https://github.com/wyz279/campushare) ｜ [Demo 影片](https://youtu.be/S3EPfeq8MV8) ｜ [專案說明](https://drive.google.com/drive/folders/1fqpr-RsxH2phTjxOGIHGQuUU-xwD6TtD?usp=drive_link)

### Let's Beat Google 美食搜尋引擎
`資料結構` · `2025 秋` · `4 人小組`

結合 Gemini 查詢優化與 Google 搜尋結果，爬取網頁及其子連結建立樹狀結構，依關鍵字權重計分並重新排序，打造更精準的美食搜尋。

- **專案技術**：Java、Spring Boot、Google Custom Search API、Gemini API
- **我負責**：建立並管理專案 repo、WBS 進度規劃、排序邏輯實作，並搭配 AI 協作進行除錯與效能優化
- 🔗 [GitHub](https://github.com/wyz279/lets-beat-google) ｜ [書面報告](https://drive.google.com/drive/folders/1jH-MdDPyY8VPa-pZhiaUa4z41Ig37L6K?usp=drive_link)

### Smart Campus 社團資訊系統
`程式設計` · `2025 春` · `4 人小組`

整合校園社團資訊、活動與追蹤功能的桌面應用程式，提供學生與社團幹部兩種使用介面。

- **專案技術**：Java（Swing）、MySQL（JDBC）
- **我負責**：介面與操作流程設計、部分 Java 程式實作
- 🔗 [GitHub](https://github.com/wyz279/smart-campus) ｜ [專案說明](https://drive.google.com/drive/folders/14_u9HCLedjN9OOguODOTstQQHMN7m0Jj?usp=drive_link)

---

## 📋 企劃與分析專案

### 阿公講古 社區語音導覽網站
`資訊管理` · `2025 秋` · `6 人小組`

結合語音導覽與景點故事的社區觀光網站提案，以數位方式保存地方文化。

- **我負責**：使用者需求分析、Business Model、Activity Diagram
- 🔗 [構想計畫及部分實作展示](https://drive.google.com/drive/folders/15vAunu9WweJEXTBTU6g4hiAyf4Rrq85q?usp=drive_link) ｜ [網頁原型（由組員實作）](https://github.com/Adrian-Kao/MIS-Project)

### JELLYCAT 玩偶真偽辨識系統
`系統分析與設計` · `2025 秋` · `6 人小組`

針對商品真偽驗證流程的系統提案，運用系統分析工具定義範疇與使用者流程。

- **我負責**：Project Scope Statement、Activity Diagram
- 🔗 [系統構想計畫](https://drive.google.com/drive/folders/16speqQweTr8CgoiOBsTgwnULkCN52KIh?usp=drive_link)
