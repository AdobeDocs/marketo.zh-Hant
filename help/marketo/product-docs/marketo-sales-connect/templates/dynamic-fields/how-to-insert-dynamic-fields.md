---
unique-page-id: 14352592
description: 瞭解如何將動態欄位插入Sales Connect範本。 在範本編輯器中新增名字、公司和其他合併欄位。
title: 如何插入動態欄位
exl-id: e4989350-872d-47a1-84b0-210e631ae23a
feature: Marketo Sales Connect
TQID: 'https://experienceleague.adobe.com/WwKaorfXBu5Ah9wD6pXf5U4YzlpP9MoUMg-TtDzXDRo'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: ab9cc269-26ac-5c58-b645-e0736aefe9f3
    internal-label: Marketo Sales Connect
source-git-commit: f8f9d0bc881c93c43ff736d1e5434f67c5432a70
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 4%
---
# 如何插入動態欄位 {#how-to-insert-dynamic-fields}

我們允許您使用`{{first_name}}`或`{{company}}`等預先定義的屬性，個人化您的電子郵件範本。 這些欄位可讓您為多個連絡人個人化電子郵件，而不需手動輸入每個連絡人的資訊。

>[!TIP]
>
>Sales Connect和Salesforce都會檢查「first_name」、「last_name」、「name」和「company」欄位。 如果其中一個欄位在[網頁應用程式](https://toutapp.com/login)中的連絡人空白，我們會尋找[!DNL Salesforce]具有相符電子郵件地址的連絡人或潛在客戶，並使用該記錄的值。 然後使用該記錄中的資訊來填入欄位。

## 將動態欄位插入範本 {#insert-a-dynamic-field-into-a-template}

1. 在&#x200B;**[!UICONTROL Templates & Campaigns]**&#x200B;中，找到您要編輯的範本，然後按一下&#x200B;**[!UICONTROL Edit Template]**。

1. 按一下「**[!UICONTROL Tout Dynamic Fields]**」。

   >[!NOTE]
   >
   >以電子郵件傳送存在於[!DNL Sales Connect]中的連絡人時，您可以使用基本動態欄位。 這些會直接從連絡人提取。

如果您要傳送電子郵件給[!DNL Salesforce]中的連絡人，您可以利用[!DNL Salesforce]動態欄位。 這些全都以「sfdc」開頭。 只要您連線至[!DNL Salesforce]，這些欄位就會直接從[!DNL Salesforce]中的潛在客戶或連絡人提取資訊，以填入範本中的資訊。

## 在主旨列插入動態欄位 {#insert-dynamic-fields-in-a-subject-line}

將動態欄位複製並貼到電子郵件的主旨欄位中，確保其格式正確無誤。
