---
unique-page-id: 2360309
description: 瞭解工作區如何組織行銷資產，以及人員分割區如何作為個別資料庫運作。
title: 了解工作區和人員分割
exl-id: 27d00a0d-ebf1-4dff-b41e-1644ec9dbd28
feature: Partitions, Workspaces
TQID: 'https://experienceleague.adobe.com/Ex-WBSNYTFvevcwryuO4CzUsg79nOmjkVx4WMUx9nqA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: b4e49ca2-9149-5443-90e6-11978bb87c2f
    internal-label: Partitions
  - id: fffc2f21-ba05-5d98-924c-16da987a5b69
    internal-label: Workspaces
subfeature_v2:
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 74%
---
# 了解工作區和人員分割 {#understanding-workspaces-and-person-partitions}

## 工作區 {#workspaces}

>[!CAUTION]
>
>工作區的設定方式可能很複雜。 請連絡[Marketo支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant)，瞭解他們是否適合您。

工作區是在 Marketo 中保存行銷資產的獨立區域，例如計畫、登陸頁面、電子郵件等。 其可供多人使用。 每個使用者都可存取一或多個工作區。

>[!NOTE]
>
>**範例**
>
>您可能會使用工作區的部分原因：
>
>* 地理位置：歐洲、亞洲和北美洲的行銷部門各有專屬工作區
>* 業務單位：[!DNL Quicken]、[!DNL Quickbooks] 和 [!DNL TurboTax] 各有專屬工作區
>
>在每種情況下，分隔的原因是因為行銷資產完全不同。 如果其可共用行銷資產，則工作區可能就並非適合您使用的工具。

>[!NOTE]
>
>瞭解如何[建立新的工作區](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-new-workspace.md)。

## 跨工作區共用 {#sharing-across-workspaces}

下列步驟說明如何在工作區之間共用資產。 無論您想要共用什麼，運作方式都一樣；此範例則展示分段。

>[!NOTE]
>
>包含您資產的上層資料夾是唯一可共用的資料夾，下層資料夾則無法共用。

1. 按一下「**[!UICONTROL Database]**」。

   ![](assets/understanding-workspaces-and-person-partitions-1.png)

1. 在「分段」資料夾上按一下滑鼠右鍵，然後按一下 **[!UICONTROL New Folder]**。

   ![](assets/understanding-workspaces-and-person-partitions-2.png)

1. 為資料夾命名，然後按一下 **[!UICONTROL Create]**。

   ![](assets/understanding-workspaces-and-person-partitions-3.png)

1. 將您想要共用的資產移至資料夾。

   ![](assets/understanding-workspaces-and-person-partitions-4.png)

1. 以滑鼠右鍵按一下資料夾，然後選取 **[!UICONTROL Share Folder]**。

   ![](assets/understanding-workspaces-and-person-partitions-5.png)

1. 選取您想要共用該資料夾的工作區，然後按一下 **[!UICONTROL Save]**。 「共用資料夾」對話框只會顯示您擁有檢視權限的工作區。

   ![](assets/understanding-workspaces-and-person-partitions-6.png)

   >[!NOTE]
   >
   >原始資料夾現在會有一個小型綠色箭頭，表示已共用該資料夾。 在已共用的工作區中，資料夾會出現表示唯讀的掛鎖。

您可以跨工作區共用這些項目。

* 電子郵件範本
* 登陸頁面範本
* 模型
* 智慧行銷活動
* [智慧清單](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/using-smart-lists/reference-a-list-or-smart-list-across-workspaces.md)
* [分段](/help/marketo/product-docs/administration/workspaces-and-person-partitions/share-segmentations-across-workspaces-and-partitions.md)
* 程式碼片段

## 跨工作區原地複製 {#cloning-across-workspaces}

對於非範本的資產，建議在程式內將其復製為本機資產。 具有適當的存取層級後，您即可將這些資產拖放至另一個工作區：

* 方案
* 電子郵件
* 登陸頁面
* 表單

>[!IMPORTANT]
>
>雖然上述所有項目都可以跨工作區進行原地複製，但在原地複製時，_都必須在方案內_。

>[!NOTE]
>
>原地複製具有範本的資產時，必須先將這些範本和目的地工作區共用。

## 將資產搬移至其他工作區 {#moving-assets-to-other-workspaces}

若要將資產搬移至新的工作區，請將資產放入資料夾，然後將該資料夾拖曳至其他工作區。

>[!NOTE]
>
>含有成員的程式不能從一個工作區移動到另一個工作區。

## 人員分割 {#person-partitions}

人員分割的功用類似於獨立的資料庫。 每個分割都具有自己的人員，不會去除重複或與其他分割混合。 如果您的業務使用案例需要具有相同電子郵件地址的重複記錄，請聯絡[Marketo支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant)。

您可以指派人員分割至下列設定中的[工作區](create-a-new-workspace.md)：

* 一個工作區對一個人分割(1:1)
* 一個工作區對多個人員分割 (1:x)
* 將多個工作區分割為單一人員分割(x：1)

>[!NOTE]
>
>您會使用人員分割的原因：
>
>* 您的工作區不僅有不同的資產，而且未共用任何人員
>* 由於其他商務原因而需要重複項目

>[!CAUTION]
>
>人員分割相互獨立、不會互動，因此在設定時需特別小心。

>[!NOTE]
>
>了解如何[建立人員分割](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-person-partition.md)。
