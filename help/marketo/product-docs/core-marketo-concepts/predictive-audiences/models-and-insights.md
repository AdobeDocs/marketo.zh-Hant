---
description: 瞭解預測對象模型和影響因素。 使用AI深入分析來調整目標定位及改善行銷活動績效。
title: 模型和洞察
exl-id: 7a01d6f0-000a-4b9a-8abb-9e7f9c4b1679
feature: Predictive Audiences
TQID: 'https://experienceleague.adobe.com/ikS8VQJfQ9ndHrtDY5K8GYbNYwJjk1nYkuqxnwfcWPY'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 60e4be0b-b3ea-5f4e-8b8c-da0f5a08dacd
    internal-label: Predictive Audiences
topic_v2:
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '224'
ht-degree: 2%
---
# 模型和洞察 {#models-and-insights}

模型的效能取決於輸入資料的品質和完整性。 檢視每個可能性AI模型的最大影響因素。 此外，也請檢視造成高/低事件註冊、事件出席率或取消訂閱的前幾個因素。

>[!NOTE]
>
>以(+)標籤的行為會對預測產生正面影響（反之亦然）。

使用下列專案來評估模型的健康情況。

導覽至Marketo Engage **[!UICONTROL Admin]**&#x200B;區域中&#x200B;**[!UICONTROL Predictive Audiences]**&#x200B;下的&#x200B;**[!UICONTROL Models and Data Health]**&#x200B;區段。 此處顯示所有模型及其狀態。

![影像1](assets/models-and-insights-1.png)

* **訓練狀態**：指出您的模型是否正在主動訓練（改善預測）。 每兩週自動進行訓練。 任何&#x200B;_處理_&#x200B;的模型最多可能需要24小時才能完成。 如需任何&#x200B;_失敗_&#x200B;的模型，請聯絡[Marketo支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant){target="_blank"}。
* **評分狀態**：指出您的模型是否正在主動計算方案成員的預測（可能性百分比）。
* **效能**：根據資料完整性和資料品質將模型狀況分類（請參閱下文）。
* **資料完整性**：存在/完成的資料屬性百分比。
* **資料品質**：包含良好可用資料的屬性百分比。
* **上次訓練時間**：目前模型與每兩週訓練的新模型之間評估中最佳的模型日期。
