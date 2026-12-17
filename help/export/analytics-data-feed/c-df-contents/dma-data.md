---
title: 資料摘要中的DMA資料
description: 瞭解資料摘要中Nielsen DMA資料即將變更，以及如果貴組織擁有Nielsen的授權，如何繼續接收DMA資料。
feature: Data Feeds
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: ede9f3ba-4ee4-4497-9d8e-e9da5848bda0
    internal-label: Data feeds
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b7bde4b2df8a34316d8c55ed2a42f8c3fdbeec89
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 1%
---
# 資料摘要中的DMA資料

Nielsen已更新其指定市場區域(DMA)資料（與資料摘要相關）的授權條款。 自&#x200B;**2027年3月31日起**，只有當貴組織直接與Nielsen簽訂授權合約時，才會填入資料摘要中的事件層級DMA資料。 此變更可能會影響您的業務流程。

>[!IMPORTANT]
>
>對現有資料管道的變更可能需要規劃。 評估對DMA資料的任何下游相依性，並視需要在2027年3月31日之前與Nielsen完成授權流程以避免中斷。 請參閱[在資料摘要](#keep-receiving-dma-data)中繼續接收DMA資料。

## 變更內容 {#changing}

自2027年3月31日起，下列資料摘要欄僅會針對與Nielsen有直接授權協定的組織填入：

* `geo_dma`
* `m_geo_dma`

對於沒有直接授權合約的組織，這些欄會保留在資料摘要中，以便現有的摘要設定和結構描述可繼續運作。 不過，在新傳送的資料摘要檔案中，這些欄包含空字串(`""`)，而非DMA值。

## 未變更的內容 {#not-changing}

* Analysis Workspace、Data Warehouse和排程報表中的&#x200B;**DMA資料：**&#x200B;這些工具中的DMA資料不受影響。 不需使用Nielsen的額外授權，即可繼續使用。
* **先前傳遞的資料摘要檔案：**&#x200B;在2027年3月31日之前傳遞的資料摘要檔案仍包含DMA值。 檔案在傳送後不會變更。

## 繼續在資料摘要中接收DMA資料 {#keep-receiving-dma-data}

請完成下列步驟，判斷貴組織是否需要資料摘要中的DMA資料；如果需要，請在2027年3月31日之後繼續接收。

### 步驟1：決定是否使用DMA資料

檢閱您的組織如何使用資料摘要，並判斷是否有任何下遊程式或查詢依賴`geo_dma`或`m_geo_dma`欄。

* 如果您依賴DMA資料，請繼續[步驟2](#obtain-license)。
* 如果您不需要DMA資料，請確定當這些欄空白時，資料摘要可正常運作。

### 步驟2：從Nielsen取得授權 {#obtain-license}

若要討論使用案例的授權DMA資料，請連絡您的Nielsen代表或傳送電子郵件至[nielsendma@nielsen.com](mailto:nielsendma@nielsen.com)。

請在2027年3月31日之前開始此程式，以避免服務中斷。

### 步驟3：透過Adobe確認您的Nielsen授權

您與Nielsen的合約生效後，[請連絡客戶服務](https://experienceleague.adobe.com/zh-hant?support-solution=Analytics#support)。 接著Adobe就能為貴組織啟用DMA資料。

啟用DMA資料後，`geo_dma`和`m_geo_dma`欄會繼續填入新傳遞的資料摘要檔案中。

如果您對此變更對實施有何影響有任何疑問，請聯絡您的Adobe客戶團隊。
