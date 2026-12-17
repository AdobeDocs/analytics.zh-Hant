---
title: 目前的 Adobe Analytics 發行說明
description: 檢視目前的 Adobe Analytics 發行說明
feature: Release Notes
exl-id: 97d16d5c-a8b3-48f3-8acb-96033cc691dc
TQID: 'https://experienceleague.adobe.com/yw30Yij2NBaeuWFqxD4-VH1Hysf8dxOpxHUwsFCYEw8'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: a421fb65-2c82-457a-921c-28c46b697a39
    internal-label: Analytics basics
subfeature_v2:
  - id: d89ba969-e026-48bf-927e-e9df2f1e34f3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 63fd2c99dcb3dd4abc07c1a49ce7cae813c5d929
workflow-type: tm+mt
source-wordcount: '2173'
ht-degree: 23%
---
# 最新Adobe Analytics發行說明（2026年10月至12月）

**上次更新日期**：2026年12月16日

以下發行說明涵蓋2026年10月發行期間。 Adobe Analytics 版本發行採用[持續傳遞模式](releases.md)，透過擴充性更高的分階段方式進行功能部署。 因此，這些發行說明每月會更新多次。 請定期進行檢查。

## 新功能或增強功能 {#features}

| 功能與說明 | [開始推出](releases.md) | [全面發佈](releases.md) |
| ----------- | ---------- | ---- |
| **Adobe Analytics MCP伺服器的唯讀許可權**<br/>&#x200B;管理員現在可以授與使用者對Adobe Analytics MCP伺服器的唯讀存取權。 新的[!UICONTROL MCP唯讀存取]許可權專案可讓使用者存取所有唯讀工具，而不允許他們建立專案、區段或計算量度。<p>現有的[!UICONTROL MCP存取]許可權專案已重新命名為[!UICONTROL MCP完整存取]。 具有此許可權的使用者可繼續存取所有工具，包括建立、變更或刪除元件的工具。</p><p>如需詳細資訊，請參閱Adobe Analytics MCP伺服器檔案中的[設定許可權](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)。</p> | | 2026年10月6日 |
| **歷程畫布：比較百分比**<br/>&#x200B;將歷程與先前時段進行比較時，您現在可以啟用新的[!UICONTROL 比較百分比]選項，以顯示每個節點、箭頭和流失的百分比變化。 在比較率（例如節點之間的保留率或流失率）時，這項功能相當實用，因為即使歷程中的人數在日期範圍之間不同，比較仍會保持準確。<p>如需詳細資訊，請參閱[設定歷程畫布視覺效果](/help/analyze/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)中的「比較百分比」。</p> | | 2026年10月19日 |
| **視覺效果中簡潔的圖例標籤**<br/>&#x200B;您現在可以縮短視覺效果圖例標籤，讓您一眼就能分辨出來。 [!UICONTROL 簡明標籤]設定會聰明地專注於資訊，藉由移除每個標籤共用的量度、區段、維度專案或日期範圍名稱，來區分不同的標籤。<p>如果沒有簡潔的標籤，每個圖例標籤都會重複共用名稱，這可能會導致標籤變長，差異只會在暫留時顯示。</p><p>簡潔的標籤預設為關閉，且可用於區域、長條圖、下拉式方塊、環圈圖、長條圖、水準長條圖、折線圖和文氏圖表視覺效果，包括棧疊版本。</p><p>如需詳細資訊，請參閱[簡明的標籤](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels)。</p> | | 2026年10月29日 |
| **自動產生元件和專案的說明** <br/>您現在可以自動產生維度、量度、計算量度、區段和日期範圍的說明。 這可協助Workspace使用者瞭解要使用哪些元件，尤其是在具有大型元件庫的組織中。 <p>您可以產生單一元件的說明，或同時產生許多元件的說明。 如需詳細資訊，請參閱[自動產生說明](/help/analyze/analysis-workspace/components/add-component-descriptions.md#automatically-generate-descriptions)。</p><p>您也可以在您[儲存專案](/help/analyze/analysis-workspace/build-workspace-project/save-projects.md)或從[專案資訊和設定](/help/analyze/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings)產生Workspace專案的說明。</p> | 2026年10月29日 | 2026年11月18日 |
| **Data Warehouse報告中的分類資料改善**<br/> Data Warehouse報告中的分類資料現在更準確。 有了這些改善功能，您可能會在Data Warehouse報表中注意到下列差異：<ul><li>**您先前看到分類值的空白值**：從分類設定中刪除分類值時，Data Warehouse現在會正確顯示空白。 過去，已刪除的分類值可能會持續出現在之後的報表中。</li><li>**更完整的分類值**：某些情況下，Data Warehouse先前只顯示數個不同分類值中的一個。 Data Warehouse現在會顯示每個值。</li><li>**在Analysis Workspace中，分類值的呈現方式可能不同（不常見）**： Data Warehouse可以顯示所有關聯的分類值，而Analysis Workspace只會呈現單一值。 因此，Data Warehouse和Analysis Workspace之間的分類值偶爾可能會有所不同。</li></ul><p>如需詳細資訊，請參閱[Data Warehouse中的分類維度](/help/export/data-warehouse/component-support.md#classifications)。</p> | 2026年10月14日 | 2027年1月 |
| **已改善Data Warehouse區段中的空間處理**<br/>&#x200B;為了更符合Analysis Workspace，Data Warehouse現在會在區段值中保留空間。 這包括值開頭、中間或結尾的空格。<p>之前，Data Warehouse會依照下列方式處理空格：</p><ul><li>區段值開頭和結尾的空格已移除。</li><li>系統會將字詞之間的空格視為「contains」運運算元的分隔符號，因此每個字詞都會被評估為個別的值。</li><li>僅包含空格的值會因「contains」運運算元而被忽略。</li></ul><p>由於此變更，部分使用區段的Data Warehouse報表可能會傳回不同的結果。 如果您的區段使用包含空格的值，請檢查這些報表是否傳回您預期的結果。</p><p>如需詳細資訊，請參閱區段值[&#128279;](/help/components/segmentation/seg-reference/seg-operators.md#spaces)中的空格。</p> | | 2027年1月4日 |
| **Adobe Brand Visibility整合**<br/>&#x200B;將Adobe Brand Visibility與您組織的Adobe Analytics資料連結，以便測量AI驅動的探索如何轉化為實際的網站參與度和業務成果。<p>(文件連結待補充。)</p> | | TBD <br/> （原計畫於2026年10月） |
| **CX Enterprise Coworker：在同事聊天中分析Adobe Analytics資料** <br/>Adobe CX Enterprise Coworker聊天現在可執行進階資料分析，而以前只能在Analysis Workspace中執行進階資料分析。 Co-worker Chat會存取您Adobe Analytics報表套裝中的資料，讓您探索該資料並獲得自然語言提示的答案。<p>如需詳細資訊，請參閱Adobe CX Enterprise Coworker檔案中的[使用同事聊天分析資料](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/data-insights/analytics-overview)。</p> | 2026年10月2日 | 2026年10月29日<p>（原計畫於2026年9月25日推出）</p> |
| **CX Enterprise Coworker： Adobe Analytics資料的根本原因分析**<br/>&#x200B;同事聊天現在可以調查量度在您的Adobe Analytics報表套裝中變更的原因，而非僅報告其變更。 詢問已知量度在已知期間內的變更（例如「週二為什麼收入激增？」），同事聊天會揭示促成變更的維度和區段。<p>如需詳細資訊，請參閱Adobe CX Enterprise Coworker檔案中的[業務績效概觀](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/data-insights/business-performance/business-performance)。</p> | 2026年10月13日 | 2026年10月29日 |
| **CX Enterprise Coworker：在Analysis Workspace中開啟視覺效果**<br/>&#x200B;當同事聊天從您的Adobe Analytics資料建立視覺效果時，您現在可以在新的Analysis Workspace專案中開啟它，以進行更深入的分析並取得更精細的控制。 <p>如需詳細資訊，請參閱Adobe CX Enterprise Coworker檔案中的[在Analysis Workspace中開啟視覺效果](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/data-insights/analytics-chat#open-a-visualization-in-analysis-workspace)。</p> | 2026年10月13日 | 2026年10月29日 |
| **CX Enterprise Coworker：將專案移轉至Customer Journey Analytics**<br/>&#x200B;您現在可以使用同事將Adobe Analytics專案及其相關元件移轉至Customer Journey Analytics。 同事會驗證專案中的維度和量度已對應至您的Customer Journey Analytics資料檢視，協助您對應未對應的任何檢視，然後在Customer Journey Analytics中重新建立專案。 具有[!UICONTROL 元件移轉]許可權的使用者可以與同事移轉專案，即使他們不是管理員。 <p>以前您只能在Adobe Analytics使用者介面中或使用Adobe Analytics 2.0 API移轉專案。</p><p>如需詳細資訊，請參閱Adobe Analytics檔案中的[與同事將Adobe CX Enterprise Coworker專案移轉至Customer Journey Analytics](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/data-insights/intelligent-implementation-and-administration/migrate-projects-aa-cja)。</p> | 2026年10月26日 | 2026年10月29日 |

### Adobe Analytics 中的修正

<!--This is currently through Dec 11 @3:24pm-->

**Activity Map**： AN-510096、AN-503091、AN-496222、AN-493863、AN-494351
**Analysis Workspace**： AN-512027、AN-506723、AN-509075、AN-509084、AN-506166、AN-503554、AN-504059、AN-504714、AN-503131、AN-503120、AN-497754、AN-496202、AN-496176、AN-499785、AN-492837、AN-493675、AN-514215、AN-514246、AN-514354、AN-468343、AN-454991、AN-468242、AN-467910 510057
**分類**： AN-512607、AN-506741、AN-508162、AN-507906、AN-507909、AN-508517、AN-506222、AN-500535、AN-504169、AN-504585、AN-503092、AN-502917、AN-501788、AN-501783、AN-503575、AN-503860、AN-503165、AN-500962、AN-498807、AN-496198、AN-495622、AN-495205、AN-495819 AN-495341、AN-499745、AN-496967、AN-490948、AN-493498、AN-498821、AN-498768、AN-498556、AN-510527、AN-509709、AN-506799、AN-512661、AN-498926、AN-496836、AN-467069、AN-466014、AN-493538、AN-406222、AN-349920、AN-510479、AN-514768、AN-504243、AN-512641、AN-514649、AN-496741 406130
**資料摘要和Data Warehouse**： AN-518742、AN-512188、AN-509486、AN-506156、AN-507875、AN-508572、AN-503189、AN-504152、AN-504273、AN-494765、AN-511676、AN-514109、AN-510039、AN-517925、AN-514104、AN-514133、AN-435001、AN-438439、AN-441914、AN-512233、AN-504171、AN-502897、AN-503551
**移轉**： AN-504339、AN-505417
**匯出**： AN-505906、AN-502102、AN-497063
**Report Builder**： AN-507040、AN-503623、AN-498671、AN-496203、AN-495591、AN-499565、AN-499494、AN-502100、AN-513348、AN-452887、AN-441864、AN-377504
**報告**： AN-497784、AN-502251、AN-498998、AN-493268、AN-494748、AN-451383、AN-519210
**報表套裝**： AN-512625、AN-506697、AN-495181、AN-499750、AN-510645、AN-502121、AN-466966
**排程報告**： AN-512029、AN-498635、AN-494373、AN-493900
**分段**： AN-501768、AN-504667、AN-510436、AN-510285、AN-513289、AN-458284、AN-463078
**其他**： AN-511521、AN-508173、AN-508526、AN-510535、AN-504260、AN-502125、AN-501895、AN-504002、AN-498558、AN-497014、AN-495628、AN-499726、AN-499399、AN-510733

### 給 Adobe Analytics 管理員的重要通知 {#admin}

| 通知 | 新增或更新日期 | 說明 |
| --- | --- | --- |
| **資料摘要中的DMA資料即將變更** | 2026年12月15日 | Nielsen已更新其指定市場區域(DMA)資料（與資料摘要相關）的授權條款。 自&#x200B;**2027年3月31日起**，資料摘要中的`geo_dma`和`m_geo_dma`欄僅會針對直接與Nielsen有授權合約的組織填入。 對於所有其他組織，這些欄會保留在資料摘要中，以便現有摘要設定可繼續運作，但它們在新傳送的檔案中包含空白字串(`""`)。<p>此變更不會影響Analysis Workspace、Data Warehouse或排程報表中的DMA資料。 在2027年3月31日之前傳送的資料摘要檔案不會變更。</p><p>如果您的組織仰賴資料摘要中的DMA資料，請在2027年3月31日前開始Nielsen授權程式，以免中斷。</p><p>如需詳細資訊，包括如何在取得Nielsen授權後，為貴組織啟用DMA資料，請參閱資料摘要中的[DMA資料](/help/export/analytics-data-feed/c-df-contents/dma-data.md)。</p> |

### 生命週期結束 (EOL) 重要通知 {#eol}

| EOL 產品或功能 | 新增或更新日期 | 說明 |
| --- | --- | --- |
| **舊版 Report Builder** | 2025 年 6 月 18 日 | 舊版Report Builder增益集已於2026年6月淘汰。 所有使用者皆應開始將其舊版工作簿升級至[新版 Report Builder](/help/analyze/report-builder/rb-overview.md)。 Adobe Analytics 和 Customer Journey Analytics 客戶皆可使用全新 Report Builder。 全新 Report Builder [功能幾乎與舊版相同](/help/analyze/report-builder/convert-workbooks.md#unsupported)，並額外提供更多便利功能和 UI 增強設計。 為了使升級過程更順暢，全新 Report Builder 包含一個簡易的工作簿轉換功能。 全新 Report Builder 僅可透過 Microsoft Store 以增益集的形式使用。 許多組織在為使用者提供增益集之前，須先完成內部核准流程。 請預留時間完成這項流程，並立即開始與您的組織合作，以確保有足夠的時間在 EOL 日期前完成工作簿升級。 |
| **Adobe Analytics API (版本 1.4)** | 2024 年 7 月 17 日 | 下列Analytics Legacy API服務將在&#x200B;**2026年8月31日**&#x200B;結束生命週期並關閉，且使用這些服務建立的任何整合功能都無法再運作：<ul><li>Adobe Analytics API (版本 1.4)</li><li>Adobe Analytics WSSE 驗證</li></ul><p>使用 Adobe Analytics API (版本 1.4) 的整合必須移轉到 [Adobe Analytics 2.0 API](https://developer.adobe.com/analytics-apis/docs/2.0/)，而 WSSE 整合必須移轉到 [Adobe Developer Console](https://developer.adobe.com/console) 中的 OAuth 型驗證通訊協定。</p><p>請參閱「[Adobe Analytics 1.4 API EOL 常見問題](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol/?lang=zh-Hant)」，以了解常見問題的解答和進一步指引。</p> |

## AppMeasurement

如需 AppMeasurement 發行的最新消息，請參閱 [AppMeasurement 發行說明](https://github.com/adobe/appmeasurement/releases)。

## 延遲的功能

| 功能與說明 | [開始推出](releases.md) | [全面發佈](releases.md) |
| -----------|-----------|-----------|
| **串流媒體服務：支援排程資料**<br/>您現在可以上傳過去串流媒體直播內容的排程資料，讓您追蹤觀看人數更輕鬆也更準確。<p>以下是支援排程資料上傳的即時內容範例：</p><ul><li>FAST (免費廣告支援的電視) 平台</li><li>本地串流</li><li>現場體育賽事</li></ul><p>透過上傳排程資料，您可以追蹤上傳檔案中指定時間內播出的各個節目之觀看人數資料。 您甚至可以收集特定主題或節目區段的觀看人數資料。</p><p>無論您以何種方式實施串流媒體收集，均可使用這些功能。</p><p>過去在分析直播內容時，無法準確地將特定工作階段與特定節目相關聯，亦無法將特定工作階段與個別主題或節目區段相關聯。</p><p>如需詳細資訊，請參閱[上傳排程資料以追蹤即時內容](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/media-use-cases/track-schedule-data)。</p> | 2025 年 10 月 29 日 | 待定<p>（原計畫於2025年10月29日推出）</p> |


>[!MORELIKETHIS]
>
>* [2026年舊版發行說明](/help/release-notes/2026.md)
>* [Customer Journey Analytics 發行說明](https://experienceleague.adobe.com/docs/analytics-platform/using/releases/latest.html?lang=zh-hant)
>* [串流媒體服務發行說明](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/release-notes/release-notes)
>* [Adobe CX Enterprise 產品](https://business.adobe.com/tw/products/adobe-experience-cloud-products.html)的最新發行更新

