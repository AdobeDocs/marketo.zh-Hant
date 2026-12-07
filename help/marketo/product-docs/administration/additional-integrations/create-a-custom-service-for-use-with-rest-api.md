---
unique-page-id: 2360350
description: 建立連結至僅限API使用者的自訂LaunchPoint服務，以進行ReST API整合。
title: 建立搭配 ReST API 使用的自訂服務
exl-id: d94f723b-2e98-4350-a9e5-bd57aff2303b
feature: Administration
TQID: https://experienceleague.adobe.com/7RYZTS-1WiaU0A8ThqHvk01S7GLIIP65xyKI3SIuPyo
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1d6f9386d159d2a4b0b363d3a783de02aa68c4b6
workflow-type: tm+mt
source-wordcount: '166'
ht-degree: 18%
---
# 建立搭配 ReST API 使用的自訂服務 {#create-a-custom-service-for-use-with-rest-api}

如果您想要透過ReST API與Marketo整合，請建立自訂服務。

>[!PREREQUISITES]
>
>* [建立僅限API的使用者角色](/help/marketo/product-docs/administration/users-and-roles/create-an-api-only-user-role.md)
>* [建立僅限API的使用者](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md)
>

>[!NOTE]
>
>**需要管理員權限**

>[!TIP]
>
>如需[REST API](https://developer.adobe.com/marketo-apis/)的詳細資訊，請參閱開發人員檔案。

## 建立自訂服務 {#create-custom-service}

1. 在「我的Marketo」中，按一下「**[!UICONTROL Admin]**」。
1. 按一下「**[!UICONTROL LaunchPoint]**」。

   ![](assets/create-a-custom-service-for-use-with-rest-api-1.png)

1. Select **[!UICONTROL New]**，然後&#x200B;**[!UICONTROL New Service]**。

   ![](assets/create-a-custom-service-for-use-with-rest-api-2.png)

1. 輸入&#x200B;**[!UICONTROL Display Name]**，為服務選取&#x200B;**[!UICONTROL Custom]**，輸入&#x200B;**[!UICONTROL Description]**，然後選取先前建立的&#x200B;**[!UICONTROL API Only User]** [&#128279;](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md)。 完成後請按一下 **[!UICONTROL Create]**。

   ![](assets/create-a-custom-service-for-use-with-rest-api-3.png)

   現在已建立服務。 擷取提供存取權所需的認證。

## API存取的認證 {#credentials-for-api-access}

1. 在「我的Marketo」中，按一下「**[!UICONTROL Admin]**」。
1. 按一下「**[!UICONTROL LaunchPoint]**」。
1. 按一下上面建立的自訂[!UICONTROL LaunchPoint]服務的&#x200B;**[!UICONTROL View Details]**。

   ![](assets/create-a-custom-service-for-use-with-rest-api-4.png)

1. 按一下「**[!UICONTROL Get Token]**」。

   ![](assets/create-a-custom-service-for-use-with-rest-api-5.png)

1. 複製並儲存&#x200B;**[!UICONTROL Client Id]**、**[!UICONTROL Client Secret]**、**[!UICONTROL Authorized User]**&#x200B;和&#x200B;**[!UICONTROL Token]**，並將它們提供給負責建立連線的人員。

   ![](assets/create-a-custom-service-for-use-with-rest-api-6.png)

>[!CAUTION]
>
>請勿與其他人共用此資訊，因為此資訊可讓您存取資料。
