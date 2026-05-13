# 圖書管理系統介面 (Library Management Interface)

這是一個使用 C# Windows Forms 開發的圖書瀏覽與借閱模擬系統。本專案展示了如何操作 `ListView` 控制項進行多種視圖切換，以及如何透過事件處理實現簡單的資料互動。

## 🌟 核心功能

*   **多樣化檢視模式**：支援五種不同的 `ListView` 顯示方式（大圖示、小圖示、詳細資料、清單、並列）。
*   **動態資料填充**：於視窗載入時，自動從後端陣列（陣列內容包含書名、作者、類別）初始化列表。
*   **互動式借閱流程**：
    *   雙擊或點擊書籍可觸發借閱對話框。
    *   **重複借閱檢查**：系統會自動判斷該書籍是否已在「借閱清單」中。
    *   **確認機制**：透過 `MessageBox` 彈窗與使用者進行二度確認。

## 🛠 使用技術

*   **開發環境**：Visual Studio
*   **程式語言**：C#
*   **框架**：.NET Framework / .NET (Windows Forms)
*   **主要控制項**：
    *   `ListView`：用於展示書籍清單與圖示。
    *   `ComboBox`：用於切換 `View` 屬性。
    *   `ListBox`：儲存並顯示已確認借閱的項目。

## 📖 程式邏輯架構

### 1. 初始化 (Initialize)
在 `frmBooks_Load` 事件中，程式會執行以下操作：
- 定義 `ListView` 的欄位（書名、作者、類別）。
- 使用 `BeginUpdate()` 與 `EndUpdate()` 優化大量資料載入時的閃爍問題。
- 透過迴圈將資料逐筆加入 `ListViewItem`，並分配 `ImageIndex`。

### 2. 視圖切換 (View Switch)
透過監聽 `cmbView.SelectedIndexChanged` 事件，根據下拉選單的索引值來變更 `lvwBooks.View`：
- `View.LargeIcon` (大圖示)
- `View.Details` (詳細資料)
- `View.SmallIcon` (小圖示)
- `View.List` (清單)
- `View.Tile` (大圖示加詳細資料)

### 3. 借閱處理 (Borrowing Logic)
在 `lvwBooks_ItemActivate` 事件中：
1. 獲取當前點擊項目的索引。
2. 檢查 `lstBorrow` (ListBox) 是否已包含該書名。
3. 若為新借閱，則彈出確認視窗；確認後將資料加入 ListBox。

## 📂 專案檔案說明

*   `frmBooks.cs`：主要的邏輯處理核心。
*   `frmBooks.Designer.cs`：介面佈局與物件初始化。
*   `Program.cs`：應用程式啟動點。

---
*本專案為 C# 視窗程式設計練習作業*
