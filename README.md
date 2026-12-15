# Véra

**語言 / Language：** **繁體中文（台灣）** | [简体中文](./README.zh-CN.md) | [English](./vera.md)

> 我們尋找的從來不是別的，而是人。我們不需要別的世界，我們需要的是鏡子。  
> —— 史坦尼斯勞・萊姆（Stanisław Lem）

Véra 是一款由 [Ava](https://ko-fi.com/yubaix) 與 [sparklerfish](https://ko-fi.com/sparklerfish) 於 10/08/26 發布的 Kindle 越獄工具。

> [!IMPORTANT]
> 本文件為 [Kindle Modding Wiki — Véra](https://kindlemodding.org/jailbreaking/Vera/) 的**非官方繁體中文（台灣用語）翻譯與本機 Markdown 備份版**（英文原版請見 [vera.md](./vera.md)）。
> - **抓取日期**：2026-12-16（最新支援清單與步驟請以[原網站](https://kindlemodding.org/jailbreaking/Vera/)為準）
> - **授權條款**：依原專案採用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hant)（僅限非商業用途），詳見下方[授權說明](#授權說明)與 [LICENSE](./LICENSE)。

## 事前準備

- 一台 Kindle 裝置
- 支援的機型與韌體版本（你應該是透過 **[越獄精靈（Jailbreaking Wizard）](https://kindlemodding.org/jailbreak-wizard.html)** 引導至此頁面的）。
- 已閱讀[這篇總覽說明](https://kindlemodding.org/jailbreaking/)，並且在適用的情況下已[將裝置儲存空間填滿](https://kindlemodding.org/jailbreaking/prevent-auto-update/)。
- 可用的 Wi-Fi 網路連線。

> [!NOTE]
> 如果在操作本教學時遇到任何困難，請先參考下方的[疑難排解](#疑難排解)章節，或前往 KindleModding 的 Discord 支援論壇／Reddit 社群發文求助。

## 安裝教學

你也可以搭配本教學的[影片版本](https://youtu.be/2Q2YrYeWJ-s)一起操作。

### 步驟 1：越獄之前……

> [!CAUTION]
> **警告！**
>
> 越獄過程通常需要連線到網際網路。
> 在開始**任何**越獄流程之前，請務必記得先[填滿你的 Kindle 儲存空間](https://kindlemodding.org/jailbreaking/prevent-auto-update/)，以免裝置在途中自動更新而導致越獄失敗。此外，在動手前也請確認**你已經閱讀過[這篇說明](https://kindlemodding.org/jailbreaking/)**。

完成以上準備後，即可進入下一個步驟。

### 步驟 2：記下裝置的韌體版本

在你的 Kindle 上開啟「裝置資訊」選單（`三個點（⋮） → 設定（Settings） → 裝置選項（Device options） → 裝置資訊（Device info）`）。

請記下你的確切韌體版本，稍後會用到。正確的數值位於「Kindle」字樣後方，是一串以多個小數點分隔的數字。

> [!NOTE]
> 正確的數值位於「Kindle」字樣後方，是一串以多個小數點分隔的數字。

![裝置韌體版本畫面](./images/firmware.png)

記下後，點選右上角的「X」關閉此選單。

### 步驟 3：開啟 Kindle 的網頁瀏覽器

在你的 Kindle 上開啟**網頁瀏覽器（Web Browser）**（`三個點（⋮） → 網頁瀏覽器（Web Browser）`）。

接著，前往以下網址：

`https://kindlemodding.org/vera`

![Kindle 網頁瀏覽器畫面](./images/browser.png)

### 步驟 4：選擇機型並輸入韌體版本

進入網站後，如果畫面出現提示，請從選項中選擇你的 Kindle 機型。

接著，從下拉式選單中選擇你的韌體版本。

> [!NOTE]
> 如果你的韌體版本沒有出現在下拉式選單中，但版本高於 5.17 且低於 5.19.6，建議嘗試選擇列表中最接近（略低或略高於）你目前版本的韌體。這不保證一定成功，如果遇到此情況，建議加入 Discord 伺服器尋求協助。

![選擇機型與韌體版本](./images/firmwareselect.png)

### 步驟 5：下載兩本電子書並關閉瀏覽器

> [!WARNING]
> 關閉瀏覽器後請先等待 2 到 3 秒，以確保下一步不會點錯書。

如果上一步操作正確，畫面上會出現兩個下載連結。

點選「Font Calibration」電子書連結，並點擊「Ok」確認下載。

點選對應你裝置的「Véra」電子書連結，並點擊「Ok」確認下載。

![下載確認視窗](./images/downloadconfirm.png)

下載完成後，點選瀏覽器右上角的「X」關閉瀏覽器。

> [!WARNING]
> 此時**切勿**關閉 Wi-Fi。直到越獄的最後一步完成前，都必須保持 Wi-Fi 連線。

### 步驟 6：進入「Aa」顯示設定選單

關閉瀏覽器後，在書庫中點開「Font Calibration」這本書。

輕點螢幕上方叫出工具列選單，接著點選工具列中的「Aa」。

![Aa 選單工具列](./images/overlay.png)

### 步驟 7：調整字型數值

點選下方的「字型（Font）」選單。

將「字型（Font Family）」設為 **Bookerly**，將「粗體（Bold）」設為 **0**，並將「大小（Size）」調到**最大值**。

調整完成後，你的螢幕畫面應該會與下圖一致。

![字型數值設定](./images/fvalues.png)

### 步驟 8：調整行距數值

點選上方的「版面配置（Layout）」選單；如果你的介面有顯示「間距（Spacing）」選項，則點選該選項。

如果你點的是上方的「版面配置（Layout）」選單，請將「間距（Spacing）」選為**中等（中間選項）**（見左圖）。

如果你點的是下方的「間距（Spacing）」選項，請將「行距（Line Spacing）」設為 **2**（見右圖），然後點選間距選單左上角的返回箭頭。

![行距設定畫面](./images/split.png)

### 步驟 9：建立主題

點選上方的「主題（Themes）」選單；如果你的介面有顯示「間距（Spacing）」選項，則點選該選項。

點擊「儲存目前的設定（Save current settings）」，接著再點擊一次「儲存（Save）」將其存成主題。

完成後，連續輕點螢幕左上角 3 次（「首頁（Home）」或「書庫（Library）」按鈕位置）以退出這本書。

![建立主題畫面](./images/split2.png)

### 步驟 10：開始越獄！

退出該電子書後，在書庫中點開「Véra」這本書。

過幾秒鐘後，螢幕左上角會開始跑出一些文字，接著應該會跳出「RESTARTING GUI」的畫面。

待系統介面（GUI）重新啟動完成後，就可以刪除前面下載的兩本電子書（「Véra」與「Font Calibration」）。

> [!NOTE]
> 如果跳出任何「應用程式錯誤（application error）」的彈出視窗，直接忽略即可，這些訊息並不影響越獄。

> [!NOTE]
> 如果在這個步驟途中或之後卡在任何畫面上，你可以安全地長按電源鍵來強制重新開機。

![RESTARTING GUI 畫面](./images/restarting.png)

### 步驟 11：越獄完成之後……

> [!TIP]
> **接下來要做什麼？**
>
> 請前往 [What's Next（後續步驟）](https://kindlemodding.org/jailbreaking/whats-next/) 章節，閱讀關於安裝腳本程式（scriptlets）、自製軟體（homebrew）以及 KOReader 的說明。
> 請務必**完整詳讀整個章節**。

> [!CAUTION]
> 你現在可以**刪除**先前用來填滿空間的填充檔案了，系統已經自動為你封鎖了韌體更新。
>
> 在刪除填充檔案之前，也請檢查 Kindle 的根目錄，如果裡面有**任何副檔名為 `.bin` 的既有更新檔，請一併將其移除**。

祝你玩得開心！:)

> [!NOTE]
> **譯者補充（直排中文版 KOReader）**：
> 越獄完成後，如果你想閱讀直排電子書，也可以參考安裝支援直排（縱書）顯示的 KOReader 分支版本：[aminztw/koreader-tategumi](https://github.com/aminztw/koreader-tategumi)。

## 疑難排解

### 常見問題

- 第一次開啟電子書後什麼事都沒發生
  - 請確認步驟 6 到步驟 9 都有完全照做。如果還是沒用，請加入 Discord 伺服器尋求協助。
- 開啟任一本書時，出現「If you have bought this item from amazon, delete it and download again with the cloud.」（如果你是從 Amazon 購買此項目，請將其刪除並透過雲端重新下載）的錯誤訊息。
  - 請將兩本電子書都刪除，將 Kindle 重新開機後再試一次。如果問題仍未解決，請加入 Discord 伺服器尋求協助。

## 特別感謝

- Perplexity：在開發這款越獄工具的過程中提供了許多工具相關建議，並激勵我著手打造這個越獄方案。
- [sparklerfish](https://give.thetrevorproject.org/give/63307#!/donation/checkout)：架設了本次越獄所使用的網站，並與我合作發掘了最初的漏洞。
- [scam.net](https://ko-fi.com/scamdotnet1)：提出了這個網站的最初構想。
- Lastcandy：作為模範 Beta 測試人員，幫忙找到了一個原本可能會被忽略的 Bug，大幅加快了發布時程。
- 所有 Beta 測試人員：MEFJU、scriptologist、.the.mail.man、chiikawacheeks、leemonoid、kaspar、mefju、lastcandy、init0、jyutgeisi

## 授權說明

本文件之原文與所有圖片皆出自 [Kindle Modding Wiki](https://kindlemodding.org/jailbreaking/Vera/)（[KindleModding/kindlemodding.github.io](https://github.com/KindleModding/kindlemodding.github.io)），原專案採用 **[創用 CC 姓名標示－非商業性 4.0 國際（CC BY-NC 4.0）](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hant)** 授權條款。

- **修改與衍生說明**：本專案將原網頁內容轉換為 Markdown 格式、下載對應教學圖片至本機 `./images/`，並翻譯為繁體中文（台灣用語）。
- **授權全文**：請參閱本專案根目錄的 [LICENSE](./LICENSE) 檔案。
- **使用限制**：本教學內容與圖片僅供非商業用途分享與學習，不得用於任何商業營利行為。
