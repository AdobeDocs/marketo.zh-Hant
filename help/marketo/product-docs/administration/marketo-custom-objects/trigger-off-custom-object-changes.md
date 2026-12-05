---
unique-page-id: 11378713
description: 如何在Marketo自訂物件的智慧行銷活動智慧清單中使用自訂物件新增或變更觸發器，以及新增觸發器和設定限制的步驟。
title: 觸發自訂物件變更
exl-id: a2a3d82f-33ae-4191-b114-dbbf944a66c8
feature: Custom Objects
TQID: 'https://experienceleague.adobe.com/KjZuM-gPLIFa1umPF4pzN2OTak51i9I5TUcC7SacmZ8'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '196'
ht-degree: 6%
---
# 觸發自訂物件變更 {#trigger-off-custom-object-changes}

>[!NOTE]
>
>此功能僅適用於：
>
>* 僅適用於Marketo自訂物件，而非透過原生[!DNL Salesforce]或[!DNL Microsoft Dynamics]整合約步的自訂物件
>
>* 作為觸發器，而非篩選器
>
>連絡[Marketo支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant)以啟用自訂物件變更觸發程式。

在智慧行銷活動的智慧清單中，當自訂物件新增到人員或公司時，您可以觸發流量動作。 您也可以建立使用自訂物件中的&#x200B;_變更_&#x200B;作為觸發器的智慧清單。 例如，當課程名稱更新時，可使用它來傳送電子郵件。

>[!NOTE]
>
>變更自訂物件記錄時，不會建立活動記錄專案。

1. 在Marketo Engage中，移至&#x200B;**[!UICONTROL Marketing Activities]**。

   ![](assets/trigger-off-custom-object-changes-1.png)

1. 建立或開啟現有的Smart Campaign，然後選取「智慧列示」。

   ![](assets/trigger-off-custom-object-changes-2.png)

1. 搜尋您需要的觸發器，並將其拖曳至畫布上。

   ![](assets/trigger-off-custom-object-changes-3.png)

1. 選取 [!UICONTROL trigger attribute]。

   ![](assets/trigger-off-custom-object-changes-4.png)

1. 選擇性地設定限制。

   ![](assets/trigger-off-custom-object-changes-5.png)

1. 變更會自動儲存。

   ![](assets/trigger-off-custom-object-changes-6.png)

   >[!NOTE]
   >
   >* [建立智慧清單](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/creating-a-smart-list/create-a-smart-list.md)
   >* [瞭解Marketo自訂物件](/help/marketo/product-docs/administration/marketo-custom-objects/understanding-marketo-custom-objects.md)
