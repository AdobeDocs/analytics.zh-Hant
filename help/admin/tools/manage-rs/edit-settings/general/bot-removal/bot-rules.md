---
description: 機器人規則可讓您移除報告套裝中，由已知編目程式和機器人產生的流量。 移除機器人流量可針對使用者在您網站上的活動提供更準確的測量。
title: 了解和設定機器人規則
feature: Bot Removal
role: Admin
exl-id: 1c0009f6-2746-4ef1-8dcb-e2693617e91e
TQID: 'https://experienceleague.adobe.com/ppKgywVKg1ikX433Qoz2yYYBFuwjrQfow0kSE-tfQwA'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '1731'
ht-degree: 42%
---
# 了解和設定機器人規則

機器人規則可讓您移除報告套裝中，由已知編目程式和機器人產生的流量。 移除機器人流量可針對使用者在您網站上的活動提供更準確的測量。

定義機器人規則後，所有連入流量都將與定義的規則做比較。 符合任一規則的流量不會在報告套裝中加以收集，也不會納入流量量度。

移除機器人流量通常會減少流量和轉換量度的數量。 許多客戶發現移除機器人流量會導致轉換率增加，並導致其他可用性量度增加。

機器人流量資料儲存在單獨的存放庫中，以便顯示在機器人和機器人頁面報表中。

>[!NOTE]
>
>Adobe Experience Platform Edge Network提供個別的[機器人偵測服務](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/datastreams/bot-detection)，可新增機器人分數至透過Edge Network傳送的資料。 透過Edge Network傳送的Analytics資料會經過這兩個系統，但Analytics機器人規則不會使用機器人分數。 這兩個系統都可以使用IAB機器人清單，但結果可能有所不同，因為資料流機器人偵測也支援其自己的規則和訊號型偵測。 若要在Analytics報表中使用機器人分數，請參閱[使用Edge Network機器人分數](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score)。

## 更新或上傳機器人規則

>[!IMPORTANT]
>
>在移除機器人流量之前，請與利害關係人溝通，以確保他們能夠因這項變更對關鍵績效指標進行必要的調整。 如果可行，建議先移除小型報告套裝中的機器人流量，評估可能造成的影響。


>[!BEGINSHADEBOX]

如需示範影片，請參閱![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [設定機器人規則](https://experienceleague.adobe.com/zh-hant/docs/analytics-learn/tutorials/administration/manage-report-suites/configure-bot-rules-in-analytics){target="_blank"}。

>[!ENDSHADEBOX]


若要更新或上傳機器人規則：

1. 移至&#x200B;**[!UICONTROL Analytics]** > **[!UICONTROL 管理員]** > **[!UICONTROL 報表套裝]**。

1. Select您要更新機器人規則的報表套裝，然後選取&#x200B;**[!UICONTROL 編輯設定]** > **[!UICONTROL 一般]** > **[!UICONTROL 機器人規則]**。

1. 使用下列任一選項來更新或上傳報表套裝的機器人規則：

   * Select [!UICONTROL **啟用IAB機器人篩選規則**]&#x200B;以移除IAB （國際Advertising局）國際編目程式與機器人清單中的機器人，進而移除機器人流量。

     建議您至少選取此選項。

     如需詳細資訊，請參閱下節，[標準IAB機器人規則](#standard-iab-bot-rules)。

   * Select [!UICONTROL **新增規則**]，以根據使用者代理程式、IP位址或IP範圍來定義與新增自訂機器人規則。

     如需詳細資訊，請參閱以下小節： [自訂機器人規則](#custom-bot-rules)。

   * 在&#x200B;[!UICONTROL **要匯入的Select CSV機器人檔案**]&#x200B;區域旁邊，選取&#x200B;[!UICONTROL **選擇檔案**]，然後選取定義機器人規則的CSV檔案。

     如需詳細資訊，請參閱以下章節： [上傳機器人規則](#upload-bot-rules)。

1. 選取&#x200B;[!UICONTROL **「儲存」**]。

## 標準 IAB 機器人規則

勾選[!UICONTROL 「啟用 IAB 機器人篩選規則」]核取方塊，即可開啟標準 IAB 機器人規則 。 這個選項會移除 IAB (國際廣告局) 國際編目程式與機器人清單中的機器人，藉此移除機器人流量。 Adobe 每月都會從 IAB 更新此清單。

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-iab-checkbox.png)

Adobe 無法提供詳細的 IAB 機器人清單給客戶，但您可使用「機器人報表」來檢視曾存取您網站之機器人的清單。 若要提交機器人給 IAB 清單，請造訪 [IAB](https://www.iab.com)。

如需如何在報表套裝中啟用標準IAB機器人規則的詳細資訊，請參閱[更新或上傳機器人規則](#update-or-upload-bot-rules)。

## 自訂機器人規則

>[!NOTE]
>
>使用者介面可手動定義 500 個規則。 達到上限之後，必須透過「匯入檔案」和「匯出機器人規則」選項來大量管理規則。

自訂機器人規則可讓您根據定義的條件來篩選流量。 若要開始啟用報表套裝中自訂機器人規則的程式，請參閱[更新或上傳機器人規則](#update-or-upload-bot-rules)。

自訂機器人規則是使用下列條件型別定義：

* 使用者代理
* IP 位址
* IP 範圍

可為單一規則定義多個條件。 使用「或」來比對多個條件。 例如，如果您提供使用者代理程式和IP位址的值，則符合任一條件時，流量會被視為機器人流量。

### 使用者代理

使用者代理條件會檢查使用者代理值，查看其是否&#x200B;**[!UICONTROL 開頭為]**&#x200B;或&#x200B;**[!UICONTROL 包含]**&#x200B;指定之字串。 如果選取了&#x200B;**[!UICONTROL 包含]**，則子字串出現在使用者代理中任何位置都算符合。

可以在&#x200B;**[!UICONTROL 不包含]**&#x200B;清單中加入選用值，定義使用者代理不應包含該值，才能算是成功符合。 每行包含一個值，可指定多個值。 如果使用者代理符合相符字串中指定的條件，但也包含不包含清單上的字串，則不會視為相符專案。

**[!UICONTROL 「包含」]**&#x200B;欄位限制在 100 個字元。 不包含清單限製為每行最多255個字元減去分隔字元。 (這等於字串數目 — 1。 若您指定4個&#x200B;*不包含*&#x200B;字串，則需要3個分隔字元。) 所有相符字串均不區分大小寫。

### IP 位址 (包括萬用字元比對)

比對 IP 位址或使用萬用字元比對同一區塊中的多個位址 (&#42;)。 提供您要比對之 IP 位址的數值。 使用 &#42; 替換您要以萬用字元來比對的值。 下列清單包含 IP 位址符合字串的範例：

```
10.10.10.1
10.10.10.*
```

### IP 位址範圍

提供要比對之 IP 位址的開始和結束範圍。 使用 &#42; 替換您要以萬用字元來比對的值。

### 定義自訂機器人規則

1. 前往&#x200B;**[!UICONTROL 「Analytics]** > **[!UICONTROL 管理員」]**，選取一或多個報告套裝並按一下&#x200B;**[!UICONTROL 「一般]** > **[!UICONTROL 機器人規則」]**。
1. 按一下&#x200B;**[!UICONTROL 「新增規則」]**，定義一或多個符合條件。
1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。 變更應會在 30 分鐘內生效。

## 上傳機器人規則

若要大量匯入機器人規則，您可以上傳定義規則的CSV檔案。

1. 若要開始將機器人規則上傳至報表套裝的程式，請參閱[更新或上傳機器人規則](#update-or-upload-bot-rules)。

1. 建立CSV檔案，在試算表的第1列上依下列順序加入欄：

   | 欄1，列1 | 欄2，列1 | 欄3，列1 | 欄4，列1 | 欄5，列1 | 欄6，列1 |
   |--- |--- |---|---|---|---|
   | 機器人名稱 | IP開始 | IP 結尾 | 規則<br>（包含或開頭為）</br> | 使用者代理包含 | 使用者代理排除<br>（255個字元限制）</br> |

   您可以定義 3 種機器人規則：

   * 使用者代理包含或開頭為
   * 單一IP位址或萬用字元相符
   * IP範圍相符

   匯入檔案中每一列都只能包含下列其中一種機器人定義：

   >[!NOTE]
   >
   >   若要使用與OR結合的規則組合（例如使用者代理或IP位址）來比對機器人，請在「機器人名稱」欄位中為您要結合的所有規則提供相同的名稱。 不支援AND相符專案。


   * **使用者代理包含或開頭為**：提供單一使用者代理字串，與「代理包含」欄比對。 在[代理程式比對規則]欄位中放置&#x200B;*包含*&#x200B;或&#x200B;*開頭為*，以指定您要執行的比對型別。 可以在「代理排除」欄中加上選用值，定義代理不可包含的一或多個垂直號分隔 (`|`) 字串。 字串比對不區分大小寫。 「IP開頭」和「IP結尾」欄都必須是空的。

   * **單一 IP 位址或萬用字元符合**：若要比對單一 IP 位址 (`10.10.10.1`) 或萬用字元 IP 位址 (`10.10.*.*`)，請在「IP 開頭」和「IP 結尾」欄中放置相同的值。 「符合規則」、「代理包含」和「代理排除」必須為空。

   * **IP 範圍符合**：使用「IP 開頭」和「IP 結尾」欄，定義 IP 位址的範圍。 您可以使用萬用字元來比對 IP 範圍，例如 `10.10.10.*` 到 `10.10.20.*`。 「符合規則」、「代理包含」和「代理排除」必須為空。

1. 在「報表套裝管理器」的「機器人規則」頁面上，在要匯入的&#x200B;[!UICONTROL **Select CSV機器人檔案**]&#x200B;區域旁邊，選取「[!UICONTROL **選擇檔案**]」，然後選取定義您要匯入之機器人規則的CSV檔案。

1. （選用） Select的&#x200B;**[!UICONTROL 覆寫現有規則]**&#x200B;核取方塊可刪除所有現有規則，並以上傳檔案中定義的規則加以取代。

1. Select [!UICONTROL **匯入檔案**]。

1. 在&#x200B;[!UICONTROL **規則集**]&#x200B;區域中，檢閱匯入的規則。

1. 選取&#x200B;[!UICONTROL **「儲存」**]。

## 匯出機器人規則

若要將UI中定義的所有規則匯出為CSV格式：

1. 移至&#x200B;**[!UICONTROL Analytics]** > **[!UICONTROL 管理員]** > **[!UICONTROL 報表套裝]**。

1. 將包含您要匯出之機器人規則的報表套裝Select，然後選取「**[!UICONTROL 編輯設定]** > **[!UICONTROL 一般]** > **[!UICONTROL 機器人規則]**」。

1. Select **[!UICONTROL 匯出機器人規則]**，然後將CSV檔案儲存至您的檔案系統。

## 機器人規則對資料彙集的影響 {#section_F01A3130E7A04A9993371CF26F6586F2}

「機器人規則」會套用至所有分析資料。 「機器人規則」移除的資料只會顯示在「機器人」和「機器人頁面」報表中。

會先套用 Bot 規則，然後才會套用 VISTA 規則。 請參閱技術說明使用手冊中的[處理順序](/help/technotes/processing-order.md)。

**高點擊瀏覽處理：**&#x200B;如果一次瀏覽中超過 100 次點擊，報告會判斷瀏覽的秒數是否小於或等於瀏覽的點擊數。 在此情況下，由於處理長期、大量造訪的成本緣故，報告會從新的造訪開始。 高點選瀏覽次數通常是由機器人攻擊造成，不被視為正常訪客瀏覽。

>[!NOTE]
>
>標示為 *`bots`* 的點擊會在帳單中計為[伺服器呼叫](/help/admin/tools/server-call-usage/overage-overview.md)。

## IP 模糊化對機器人篩選的影響 {#section_92E60B95BE8940D983F28C79E0CD6B12}

IAB機器人清單僅以使用者代理程式為基礎，因此根據該清單進行篩選不會受到IP模糊化設定的影響。 對於非IAB機器人篩選（自訂規則），IP可能是篩選條件的一部分。 如果使用IP篩選機器人，則在啟用該設定時，機器人篩選會在最後一個八位元組移除後，在其他IP模糊化選項（例如刪除整個IP或將其取代為某個唯一ID）之前進行。

若啟用IP模糊化，系統會在將IP位址模糊化前即排除IP，因此客戶在啟用IP模糊化至後，不必再進行任何變更。

如果移除最後一個八位元，則會在IP篩選前完成。 因此，最後八位數字被 0 取代，而 IP 排除規則應更新為符合最後為零的 IP 位址。 符合 &#42; 應符合 0。
