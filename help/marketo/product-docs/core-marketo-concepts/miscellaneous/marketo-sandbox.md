---
unique-page-id: 11386358
description: 瞭解用於生產前測試的Marketo Engage沙箱。 使用沙箱例項進行測試，而不會影響生產。
title: Marketo 沙箱
exl-id: c040fac6-2290-4de5-b27d-2c7cb28f6e30
TQID: https://experienceleague.adobe.com/Cb1H0PKG-G0c4FkIcjI-erNzR0dwRtj7TwfqtwhFFMI
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '303'
ht-degree: 1%
---
# Marketo 沙箱 {#marketo-sandbox}

Marketo Engage沙箱是在生產環境中實作之前用於測試用途的額外例項。

>[!AVAILABILITY]
>
>並非每個人都購買過此功能。 如需詳細資訊，請聯絡Adobe客戶團隊（您的客戶經理）。

如果Marketo沙箱已同步至您的生產執行個體，則無法將其同步至一般CRM。 使用您CRM的沙箱進行同步，並遵循與原始同步相同的所有步驟。

## 沙箱須知 {#things-to-know-about-sandboxes}

* 如果您想要新增使用者，程式與[在生產環境中新增使用者](/help/marketo/product-docs/administration/users-and-roles/add-or-remove-a-user.md#add-a-user)相同。 同樣地，如果他們已經擁有Marketo登入資訊，則必須使用不同的電子郵件地址。
* 您的Marketo沙箱一開始是空的，但具有與生產執行個體相同的可用功能。
* 如果您在沙箱中建立計畫並想要將其移至生產環境，您可以執行[計畫匯入](/help/marketo/product-docs/core-marketo-concepts/programs/working-with-programs/import-a-program.md)。
* 沙箱會進行節流，使生產執行個體不會受到測試環境的不利影響。 您最多可以在每次行銷活動執行時傳送20封電子郵件。

>[!CAUTION]
>
>目前不支援Marketo Dynamics _或_ Salesforce Sync的沙箱重新整理。 如果您需要重新整理CRM沙箱，則需要新的Marketo沙箱。 如需詳細資訊，請聯絡Adobe客戶團隊（您的客戶經理）。

## 執行個體複製 {#instance-copy}

您可以提交支援案例，要求一次性執行個體副本以填滿沙箱。 不過，執行個體副本不會帶入&#x200B;_所有_。 如需詳細資料，請連絡[Marketo支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant)。

>[!NOTE]
>
>如果您變更原生CRM，則需要新的Marketo執行個體，且無法將執行個體複製到新的Marketo執行個體。 請改為與Marketo支援部門合作，探索匯入計畫功能。
