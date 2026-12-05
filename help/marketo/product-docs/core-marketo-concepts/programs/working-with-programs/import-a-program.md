---
unique-page-id: 1147108
description: 瞭解如何將方案匯入Marketo。 從程式庫或其他執行個體匯入程式。
title: 匯入方案
exl-id: 15e23e38-a24b-45b3-89a9-ffec85649f4a
feature: Programs
TQID: https://experienceleague.adobe.com/uQNr3WjiGA4EIjRwxQ4nZqXG6CxuMRQj2Hz5aGX6hb8
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: cdd4e0f6-e87e-453f-88ee-2ee54a7de272
    internal-label: Dynamic content
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '555'
ht-degree: 2%
---
# 匯入方案 {#import-a-program}

程式可從一個Marketo Engage訂閱匯入到另一個訂閱。 例如，您可以在沙箱中建立計畫，然後將其匯入您的即時訂閱中。 您也可以從[Marketo程式庫](/help/marketo/product-docs/core-marketo-concepts/programs/program-library/program-import-library-overview.md){target="_blank"}匯入預先建立的程式。

>[!CAUTION]
>
>
>* 匯入程式時，會略過包含程式碼片段或[動態內容](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/understanding-dynamic-content.md){target="_blank"}的電子郵件/登陸頁面。
>
>* 程式若具有包含「自訂物件已更新」觸發器的智慧清單，將會導致匯入失敗。 在執行以下概述的步驟之前，請從所有智慧列示中移除此觸發器。

## 匯入方案 {#importing-a-program}

1. 前往 **[!UICONTROL Marketing Activities]**。

   ![](assets/import-a-program-1.png)

1. 按一下「**[!UICONTROL New]**」下拉式選單，選取「**[!UICONTROL Import Program]**」。

   ![](assets/import-a-program-2.png)

   >[!NOTE]
   >
   >* 「程式匯入」僅適用於已啟用「匯入程式」許可權之角色的使用者。 深入瞭解[管理使用者角色和許可權](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md){target="_blank"}。
   >
   >* 若要將沙箱帳戶連線至您的即時訂閱，請連絡[Marketo支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant){target="_blank"}。

1. Select a Marketo **[!UICONTROL Subscription]**&#x200B;和要匯入的方案。 按一下「**[!UICONTROL Next]**」。

   ![](assets/import-a-program-3.png)

1. 指定匯入程式的&#x200B;**[!UICONTROL Campaign Folder]**。 按一下「**[!UICONTROL Next]**」。

   ![](assets/import-a-program-4.png)

   >[!NOTE]
   >
   >確定已選取&#x200B;**[!UICONTROL Use default conflict]**&#x200B;個規則。 當您將方案匯入具有相同名稱資產的執行個體時，需要使用衝突規則。

1. 選擇您想要的衝突詳細資料，然後按一下&#x200B;**[!UICONTROL Next]**。

   ![](assets/import-a-program-5.png)

   >[!NOTE]
   >
   >將使用「自訂流程步驟」或「智慧列示」規則（衍生自「流程步驟服務」）的程式匯入目的地執行處理（其中有一個以上的相容服務提供者），將會提示匯入使用者將步驟或規則指派給目的地執行處理中的正確服務提供者。

1. 預覽詳細資料，並&#x200B;**[!UICONTROL Import]**&#x200B;程式。

   ![](assets/import-a-program-6.png)

匯入完成後，將會傳送電子郵件確認。

>[!NOTE]
>
>您需要重新排程匯入的批次行銷活動，並啟動觸發行銷活動。 系統會自動停用行銷活動排程，並觸發匯入方案中的行銷活動。

## 程式匯入期間對外部Assets的影響 {#impact-on-external-assets-during-program-imports}

程式會使用外部資產，例如電子郵件範本、登陸頁面範本、影像、表單、權杖和程式標籤。 您可以設定如何處理登入頁面範本和方案標籤，而Marketo會自動管理其餘專案。

**電子郵件/登陸頁面範本：**&#x200B;電子郵件/登陸頁面範本已匯入到Design Studio。 您可以使用衝突規則來設定相同名稱的範本存在時的行為。 使用預設規則時，如果存在具有相同名稱的數字，則會將數字附加至範本。 例如，如果您已有名為「標準範本」的範本，則新範本將命名為「標準範本 — 1」。

**登陸頁面/Forms：**&#x200B;如果Design Studio中存在同名的表單或登陸頁面，系統仍會匯入這些頁面，但會在名稱后面加上數字（例如：登陸頁面 — 1）。

**影像：**&#x200B;登陸頁面使用的影像已匯入設計工作室，除非有相同名稱的影像存在。

**代號：**&#x200B;在匯入過程中，程式外部的代號將會轉換為本機代號。

>[!CAUTION]
>
>影像型別我的權杖不支援程式匯入。 如果匯入的程式具有影像型別我的權杖，_no_&#x200B;權杖將會通過。

**程式標籤：**&#x200B;您可以使用衝突規則來控制如何處理目的地帳戶中不存在的程式標籤。 使用預設規則將會建立程式標籤，或者您可以選擇忽略標籤。
