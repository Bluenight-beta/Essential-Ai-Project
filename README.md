# Essential AI Project

為 Nothing 使用者做的非官方社群實驗。這裡探索如何把 Nothing 的 AI 體驗，接到日常使用的助理和 Android 工具上。

## 從這裡開始

- **想讓助理讀懂筆記？** [Nothing 的 Essential App](https://nothing.community/d/65479) 已有官方 MCP，可讓相容的助理查詢錄音與逐字稿。比如，會議結束後直接問助理：「我們剛剛答應要做什麼？」
- **想讓助理在手機上動手？** **Dot Ruto Bridge** 探索的是另一條路：由你開啟分享，讓助理讀取、操作 Android 副螢幕，你可以看著它操作，也能隨時停止。它從 Nothing 手機的使用情境出發，但並非 Nothing 專用；其他 Android 裝置的相容性仍待驗證。

這兩條路都用 MCP，但目前是獨立入口，沒有直接整合。這個儲存庫是專案入口，尚未提供程式碼、APK 或正式發行版。

## 自訂 MCP 實驗

- **Dot Ruto Bridge 私人插件**：透過 Secure MCP Tunnel，讓 ChatGPT 呼叫已授權的 Android 副螢幕。已實測讀圖、開啟計算機與點按；這是獨立的自訂 MCP，不是 Essential 的官方連接器，也未公開上架。
- **[Ruto Phone MCP](https://github.com/iamr0s/ruto-phone-mcp)**：早期用來驗證 Android 讀圖與操作的上游專案，與目前的手機端 Bridge 分開。
- **[DroidBridge](https://github.com/zephyr7030/DroidBridge)**：手機端 MCP 與出站隧道的參考專案，不是本專案的官方元件。

## 致謝

Dot Ruto Bridge 基於 [Ruto-GLM](https://github.com/iamr0s/Ruto-GLM)。感謝 iamr0s 與上游貢獻者。本專案與 Nothing 官方無關。
