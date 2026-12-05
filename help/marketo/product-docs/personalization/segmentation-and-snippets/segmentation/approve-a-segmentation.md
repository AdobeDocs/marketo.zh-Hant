---
unique-page-id: 2359457
description: 瞭解如何核准分段，以便用於動態內容和報表。 定義區段規則後，請使用「資料庫」和「區段」動作進行核准。
title: 核准細分
exl-id: c8b0fbe9-012c-47bf-8769-0167156b43d3
feature: Segmentation
TQID: https://experienceleague.adobe.com/hvFKybwLh1INYx2YWtOmdebJVYXOzhNMMncqeOoV8EU
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '243'
ht-degree: 2%
---
# 核准細分 {#approve-a-segmentation}

區段必須先經過核准，才能使用。

>[!PREREQUISITES]
>
>* [建立分段](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/create-a-segmentation.md)
>* [定義區段規則](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/define-segment-rules.md)

>[!NOTE]
>
>一次最多可核准20個區段。

1. 移至&#x200B;**[!UICONTROL Database]**。

   ![](assets/approve-a-segmentation-1.png)

1. 在「分段」中，按一下&#x200B;**[!UICONTROL Segmentation Actions]**，然後按一下&#x200B;**[!UICONTROL Approve]**。

   ![](assets/approve-a-segmentation-2.png)

   >[!NOTE]
   >
   >核准處理期間，狀態變更為&#x200B;_核准_。

   >[!CAUTION]
   >
   >核准可能需要幾分鐘到一兩天才能完成，視資料庫大小而定。

1. 核准後，[!UICONTROL Status]會從[!UICONTROL Approving]變更為[!UICONTROL Approved]。

   ![](assets/approve-a-segmentation-3.png)

   >[!TIP]
   >
   >每個區段中的人數會顯示在區段名稱旁的方括弧中。

1. **[!UICONTROL Segment]**&#x200B;中的&#x200B;**[!UICONTROL People]**&#x200B;索引標籤現在會顯示該區段的最終人員清單。

   ![](assets/approve-a-segmentation-4.png)

>[!CAUTION]
>
>您可以在區段中建立的區段總數，會根據使用的篩選器數量和型別，以及區段的邏輯複雜程度而定。 雖然您可以使用標準欄位建立最多100個區段，但使用其他型別的篩選器可能會增加複雜性，且您的區段可能無法核准。 範例包括：自訂欄位、清單成員、潛在客戶擁有者欄位和收入階段。
>
>如果您在核准期間收到錯誤訊息，且需要協助以降低細分複雜度，請聯絡[Marketo支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant)。

>[!MORELIKETHIS]
>
>[在智慧清單中使用區段篩選器](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/use-segment-filters-in-a-smart-list.md)
