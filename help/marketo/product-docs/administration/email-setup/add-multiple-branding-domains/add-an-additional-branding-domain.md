---
unique-page-id: 11377395
description: 在一個例項中為多個品牌新增額外品牌網域，以便每個品牌都有自己的品牌追蹤連結。
title: 新增其他品牌化網域
exl-id: df6e5afe-dbb0-4fbe-bf06-79d92a91b986
feature: Email Setup
TQID: 'https://experienceleague.adobe.com/sPW8Gy4nhaxQ3kx7VPMaPG1ZrmE8ZnAN65qas0Idwqw'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
subfeature_v2:
  - id: a03c57fb-0705-4a0d-b463-bbc931d4cefa
    internal-label: Email setup
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '683'
ht-degree: 14%
---
# 新增其他品牌化網域 {#add-an-additional-branding-domain}

當您從單一Marketo例項執行多個品牌，並希望每個品牌都有自己的品牌追蹤連結時，請新增一個品牌網域。

>[!PREREQUISITES]
>
>在新增其他品牌網域之前，您必須[以品牌網域取代一般追蹤連結](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/edit-your-default-branding-domain.md){target="_blank"}。

1. 在「我的Marketo」中，按一下「**[!UICONTROL Admin]**」。

   ![](assets/add-an-additional-branding-domain-1.png)

1. 按一下「**[!UICONTROL Email]**」。

   ![](assets/add-an-additional-branding-domain-2.png)

1. 按一下&#x200B;**[!UICONTROL Add]**&#x200B;以新增其他品牌化網域。

   ![](assets/add-an-additional-branding-domain-3.png){width="600"}

1. 輸入您新品牌化網域的名稱，選取&#x200B;_建立主要網域_&#x200B;和/或&#x200B;_產生SSL憑證_ （兩者皆為選用），然後按一下&#x200B;**[!UICONTROL Save]**。

   ![](assets/add-an-additional-branding-domain-4.png)

>[!NOTE]
>
>* _設為主要網域_：將此設為主要網域，所有設為「預設」的現有未傳送電子郵件和所有新建立的電子郵件將預設為主要網域。 您可以[以每封電子郵件為基礎](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/overwrite-primary-domain-for-emails.md){target="_blank"}覆寫此專案。
>
>* _產生SSL憑證_：您可以使用建立網域來建立安全通訊端層(SSL)。 第一個追蹤網域將啟動可能需要數小時的一次性基礎結構設定。 完成後，您將會收到通知，然後您可以設定第一個網域。 若要將SSL新增至您現有的網域，請連絡[Marketo支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant){target="_blank"}。

## 編輯現有網域的SSL

請依照下列步驟，為您現有的網域啟用SSL。

1. 從&#x200B;_[!UICONTROL Admin]_&#x200B;區域，選取&#x200B;**[!UICONTROL Email]**。

1. 在&#x200B;_[!UICONTROL Domain]_&#x200B;索引標籤上，選取網域列並按一下&#x200B;**[!UICONTROL Add SSL]**。

   ![管理員 — 電子郵件 — 網域 — 新增SSL](./assets/admin-email-branding-domain-add-ssl.png){width="600"}

1. 在對話方塊中，按一下&#x200B;**[!UICONTROL Confirm]**。

   ![新增SSL — 確認](./assets/generate-ssl-cert-confirm.png){width="400"}

## 錯誤訊息 {#error-messages}

<table><thead>
  <tr>
    <th>錯誤</th>
    <th>詳細資料</th>
  </tr></thead>
<tbody>
<tr>
    <td><i>網域已經存在。</i></td>
    <td>已有相同名稱的網域存在。</td>
  </tr>
  <tr>
    <td><i>網域未對應到預設網域。</i></td>
    <td>自訂網域未正確對應到預設網域。 驗證網域對應設定，並確定DNS設定指向正確的預設網域。</td>
  </tr>
  <tr>
    <td><i>因為不支援的CAA記錄，所以無法發行SSL憑證。 請要求您的IT更新您的CAA記錄。</i></td>
    <td>CAA記錄不是最新的。 若是使用Marketo Engage管理的SSL憑證，CAA記錄需要更新為Marketo廠商建議的憑證。 請連絡您的IT部門以更新CAA記錄。 如需其他詳細資訊，請參閱<a href="https://nation.marketo.com/t5/product-blogs/changes-to-marketo-engage-secured-domains-platform/ba-p/329305#M2246">此頁面</a>。</td>
  </tr>
  <tr>
    <td><i>SSL憑證已發行。</i></td>
    <td>此自訂網域已存在SSL憑證。 除非憑證已過期或需要重新核發，否則不需要進一步動作。</td>
  </tr>
  <tr>
    <td><i>找不到預設網域。 請聯絡支援以尋求協助。</i></td>
    <td>嘗試尋找預設網域時發生問題。 請聯絡支援以進行調查。</td>
  </tr>
  <tr>
    <td><i>建立網域時遇到未預期的錯誤。 請聯絡支援以尋求協助。</i></td>
    <td>發生非預期的錯誤。 收集記錄檔和錯誤詳細資料，並將問題升級至<a href="https://experienceleague.adobe.com/support/v2/?lang=zh-Hant" target="_blank">Marketo支援</a>。</td>
  </tr>
</tbody></table>

## 注意事項 {#things-to-note}

* **網域與Marketo Engage的DNS對應**：在UI中新增網域之前，您必須[將CNAME對應到Marketo提供的網域](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/getting-started/initial-setup/setup-steps#customize-your-landing-page-urls-with-a-cname){target="_blank"}。

* **自訂SSL**：如果您需要自訂SSL，請提交[支援票證](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant){target="_blank"}。 請勿使用自助核取方塊來建立SSL。

* **預先存在的SSL**：新增網域時，系統會檢查預先存在的SSL （可能先前已手動建立）。 如果您遇到此驗證，請建立您的網域，而不選取SSL建立，並連絡[支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant){target="_blank"}以連線網域。

* **刪除網域**：自動刪除網域&#x200B;**不會**&#x200B;刪除SSL憑證。 此護欄可防止使用者發生導致網站沒有SSL憑證的錯誤。 如果您確實要移除SSL憑證，[請連絡支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant){target="_blank"}。

* 如果您新增的網域列為CNAME以外的任何專案，則新增更多品牌追蹤網域的功能將會鎖定。 您將需要編輯任何現有的網域，並確保它是CNAME記錄而不是（例如）A記錄。 「新增」按鈕只會動態檢查CNAME。

>[!MORELIKETHIS]
>
>[編輯您的預設品牌化網域](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/edit-your-default-branding-domain.md){target="_blank"}
