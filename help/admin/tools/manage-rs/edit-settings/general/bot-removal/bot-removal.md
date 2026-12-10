---
title: 在 Adobe Analytics 移除機器人
description: 如何在 Adobe Analytics 中移除機器人
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49d506c48f136a15587f0576edf7bd4032034722
workflow-type: tm+mt
source-wordcount: '1083'
ht-degree: 35%
---
# 在 Adobe Analytics 移除機器人

Adobe Analytics提供多個選項，用於從報表中移除機器人流量：

## 使用機器人規則

前往&#x200B;**[!UICONTROL 「Analytics]** > **[!UICONTROL 管理員]** > **[!UICONTROL 報表套裝]** > **[!UICONTROL 編輯設定]** > **[!UICONTROL 一般]** > **[!UICONTROL 機器人規則」]**，即可設定標準與自訂的機器人篩選方式：

| 規則類型 | 說明 |
|--- |--- |
| 標準 IAB 機器人規則 | 選取&#x200B;**[!UICONTROL 「啟用 IAB 機器人篩選規則」]**，系統會使用 [IAB](https://www.iab.com/) (國際廣告局) 的「國際編目程式與機器人清單」來移除機器人流量。 多數客戶至少都會選取此選項。 |
| 自訂機器人規則 | 您可以根據使用者代理、IP 位址或 IP 範圍來定義與新增自訂機器人規則。 |

如需詳細資訊，請參閱[瞭解並設定機器人規則](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md)。

## 使用Edge Network機器人分數 {#edge-bot-score}

如果您透過Adobe Experience Platform Edge Network傳送資料給Adobe Analytics，也可以使用[資料流機器人偵測](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/datastreams/bot-detection)。 資料流機器人偵測會將從`0`到`1`的機器人分數加到每個事件，其中`0`表示該事件不被視為機器人流量。 根據您的資料流設定，分數可以包含小數值，反映Edge Network對事件來自機器人的信賴度。

透過Edge Network傳送的Analytics資料會經過這兩個系統：資料流機器人偵測會新增機器人分數，然後Analytics會套用您報表套裝的[機器人規則](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md)。 Analytics機器人規則不會使用機器人分數，因此分數不會自行從報表中移除任何資料。 由於Analytics機器人規則已移除相符的點選，因此機器人分數對於這些規則未擷取的流量最有用，例如訊號型偵測或資料流機器人偵測規則所標幟的事件。 若要在報表中使用機器人分數：

1. 建立將內容資料變數`a.x.botdetection.score`複製到eVar的[處理規則](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md)。 分數到達此內容資料變數，因為`botDetection.score`不是Analytics自動對應的[XDM欄位之一](/help/implement/aep-edge/xdm-var-mapping.md)。
1. 在eVar的[設定](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md)中，將&#x200B;**[!UICONTROL 過期時間]**&#x200B;設為&#x200B;**[!UICONTROL 點選]**，讓每個分數僅套用至它來自的事件。
1. [建立區段](/help/components/segmentation/segmentation-workflow/seg-build.md)，排除您視為機器人流量的機器人分數值。 將此區段套用至您的Analysis Workspace專案，或在[虛擬報表套裝](/help/components/vrs/vrs-about.md)中使用它，以從所有報表中移除該流量。

>[!TIP]
>
>eVar值為文字，因此區段無法以數字方式比較機器人分數。 請改用文字運運算元，例如&#x200B;**[!UICONTROL 等於]** `1`或&#x200B;**[!UICONTROL 開頭為]** `0.9`。

若要同時報告相符的機器人或規則名稱，請將`a.x.botdetection.name`對應至第二個eVar。

## 使用 Adobe 工具組合

此外，由於機器人會快速變形，Adobe 為此提供數種其他強大功能，只要定期適當地組合使用，有助於加強清除這些危及資料品質的來源。 這些功能包括：訪客ID服務、細分、Data Warehouse、客戶屬性和虛擬報表套裝。 以下為工具運用方式概觀。

### 步驟1：將訪客的ECID傳遞至新宣告的ID {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

開始之前，建議您在[「人員」核心服務](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=zh-hant)中建立新宣告 ID。 將訪客的ECID傳遞至此新宣告的ID，這項操作透過Adobe Experience Platform[&#128279;](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=zh=Hant)中的標籤即可快速輕鬆地完成。 將已宣告 ID 命名為「ECID」。

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

以下為透過資料元素擷取此ID的方式。 請務必在資料元素中正確填入您的IMS組織ID。

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

設定此資料元素後，請依照[這些指示](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=zh=Hant)，使用Adobe Experience Platform中的標籤將已宣告的ID傳遞到ECID工具中。

### 步驟 2：使用分段來識別機器人

您已將訪客的 ECID 傳到宣告的 ID 中了，接下來您可以使用 [Analysis Workspace 的分段功能](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md)來識別疑似機器人的訪客。 機器人經常會有下列行為：單次存取造訪、異常使用者代理、未知的裝置/瀏覽器資訊、無反向連結、新訪客、異常登陸頁面等。運用Workspace下鑽和分段功能的力量，即可識別逃過IAB篩選及報表套裝機器人規則的機器人。 舉例來說，您可以參考以下螢幕擷圖使用區段：

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### 步驟 3：透過「Data Warehouse」匯出所有區段中的 [!DNL ECIDs] {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

您已經透過區段找出機器人了，下一步就是使用Data Warehouse擷取所有與此區段關聯的ECID。 此螢幕擷圖顯示設定 [Data Warehouse](/help/export/data-warehouse/data-warehouse.md) 請求的方法：

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

請記得將[!UICONTROL Experience Cloud訪客ID]設為維度並套用「機器人」區段。

### 步驟4：將此清單傳回Adobe作為客戶屬性

收到 Data Warehouse 報表後，您就取得需要從歷史資料中篩選掉的 ECID 清單了。 複製這些 ECID 並貼到空白的 .CSV 檔案，檔案中只需包含「ECID」和「機器人標幟」兩欄。

* **ECID**：此欄的標題務須符合您為上述新宣告 ID 所設的名稱。
* **機器人標幟**：新增「機器人標幟」為「客戶」屬性結構描述維度。

將這份.CSV檔案匯入為「客戶」屬性，然後依照這篇[部落格](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers)所述，使報表套裝訂閱「客戶」屬性。

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### 步驟5：建立可運用新「客戶」屬性的區段

在系統處理完您的資料集並整合至 Analysis Workspace 後，請建立另一個區段，區段中採用新的「機器人標幟」客戶屬性維度和「[!UICONTROL 排除]」容器：

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### 步驟6：將此區段設為虛擬報表套裝篩選條件

最後，建立[虛擬報告套裝](/help/components/vrs/vrs-about.md)，並使用此區段來篩選掉已識別的機器人：

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

這個新分段的虛擬報表套裝所產生的資料集已完全移除已識別的機器人，會乾淨不少。

### 步驟 7：定期重複步驟 2、3 和 4

提醒自己至少每月識別與篩除新機器人一次，盡可能在定期排程分析之前完成。

>[!MORELIKETHIS]
>
>* [更好的機器人封鎖（第1部分）：基本知識](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839?profile.language=zh-Hant)
>* [更好的機器人封鎖（第2部分）：識別機器人並運用CIDR](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132?profile.language=zh-Hant)
>* [更好的機器人封鎖（第3部分）：點選管理員](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051?profile.language=zh-Hant)

