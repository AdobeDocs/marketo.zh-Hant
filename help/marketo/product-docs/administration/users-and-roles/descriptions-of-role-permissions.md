---
unique-page-id: 6848747
description: Marketo中所有角色許可權的參考清單，包括存取管理員、存取API，以及您建立或編輯角色時可指派的其他許可權群組。
title: 角色權限說明
exl-id: 00963cd9-2d53-455f-bc6f-42a573468ff9
feature: Users and Roles
TQID: https://experienceleague.adobe.com/3n-kUApPaDh4HNYgYPGgo94S04tjxqrTgA7UxdwY1h4
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: a8c137b3-8aa5-433e-bdc9-0a216c2a11c1
    internal-label: Custom activities
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
  - id: f7d2c504-7d5f-4a94-b77e-7fce7ef46c22
    internal-label: Audit trail
  - id: fc5c4f1e-5467-43ac-94e9-0acfa71c517d
    internal-label: Users and roles
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b7516e5be62107018699918237adcb7777f71777
workflow-type: tm+mt
source-wordcount: '1384'
ht-degree: 1%
---
# 角色權限說明 {#descriptions-of-role-permissions}

以下是您可以指派給角色的所有可用許可權清單。 許可權通常與Marketo內的特定功能區域相關聯，並可協助您控制不同使用者可存取的區域和功能。

關於許可權的其他資訊：

* 「存取」許可權可授予角色檢視和編輯應用程式該部分的許可權。
* 若要讓角色擁有子許可權（「建立」、「刪除」等）的存取權，該角色必須擁有該部分應用程式的「存取權」。 例如，如果您想要授與某人「編輯促銷活動」的許可權，該人員必須擁有存取行銷活動的整體許可權。
* 您可能會看到您沒有許可權使用的動作或資產。 但是，如果您嘗試存取這些檔案，您會看到一則訊息，警告您存取許可權受限。

## 可用許可權 {#available-permissions}

當您[建立或編輯角色](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md)時，您可以核取適當的方塊，選取下列哪些許可權以允許該角色。

![](assets/descriptions-of-role-permissions-1.png)

## 存取管理員  {#access-admin}

在「管理員」的「我的帳戶」區段中檢視設定並進行變更。

* 存取Adobe Connect — 提供使用者存取Adobe Connect畫面的許可權
* 存取Adobe Experience Manager — 提供使用者存取Adobe Experience Manager畫面的許可權
* 存取Adobe組織對應 — 提供使用者存取Adobe組織對應畫面的許可權
* 存取管理員稽核軌跡 — 提供使用者對管理員稽核軌跡畫面的存取權
* 存取稽核軌跡 — 提供使用者存取稽核軌跡的許可權
* 存取稽核軌跡 — 可讓使用者存取資產稽核軌跡和管理稽核軌跡
* 存取驗證碼 — 存取驗證碼畫面
* 存取頻道 — 僅授予使用者修改頻道標籤的存取權，不授予其他自訂標籤
* 存取通訊限制 — 提供使用者存取權，以便在「管理員」中啟用通訊限制
* 存取CRM — 讓使用者在管理員中存取CRM （例如[!DNL Salesforce]或[!DNL Microsoft Dynamics]）
* 存取`Data.com` — 讓使用者存取Data.com流程動作
* 存取電子郵件管理員 — 讓使用者存取電子郵件管理員，以變更預設設定，例如取消訂閱和品牌化網域
* 存取事件合作夥伴 — 讓使用者在管理員中存取LaunchPoint
* 存取Experience Cloud受眾共用 — 讓使用者有權將受眾從Adobe Experience Cloud同步至Marketo Engage
* 存取欄位管理 — 提供使用者存取管理員欄位管理的許可權
* 存取檔案上傳 — 讓使用者能夠將影像和檔案上傳到Design Studio
* 存取登陸頁面 — 提供使用者在Admin中存取登陸頁面的許可權
* 存取位置 — 可讓使用者存取管理員中的位置，以設定預設語言、地區設定、時區和貨幣
* 存取登入歷史記錄 — 可讓使用者存取稽核軌跡中的使用者登入歷史記錄
* 存取登入設定 — 讓使用者可存取管理員中的登入設定，包括安全性、IP限制和智慧列示報表設定
* 存取新體驗 — 讓使用者能存取新體驗畫面
* 存取Marketo自訂活動 — 讓使用者能在「管理員」中存取Marketo自訂活動
* 存取Marketo自訂物件 — 讓使用者能夠在「管理員」中存取Marketo自訂物件
* 存取[!DNL Munchkin] — 為使用者提供Admin中[!DNL Munchkin]的存取權，以設定追蹤代碼、人員追蹤及啟用API設定
* 存取預測對象 — 讓使用者可存取預測對象畫面
* 存取Revenue Cycle Analytics — 讓使用者能夠存取Admin中的Revenue Cycle Analytics，以設定同步摘要和歸因
* 存取角色 — 提供使用者管理和編輯角色的存取權，但不提供使用者
* 存取Sales Insight — 讓使用者能在Admin中管理Sales Insight，設定Status、API設定、人員評分和其他設定
* 存取單一登入 — 提供使用者在Admin中管理單一登入的存取權，可啟用SAML並使用SAML設定和重新導向頁面URL
* 存取Smart Campaign — 讓使用者可存取Admin中的Smart Campaign，以限制合格人員的限制
* 存取SOAP API — 讓使用者能在Admin中管理網站服務中的SOAP API
* 存取標籤 — 讓使用者可存取所有自訂標籤，但通道標籤除外
* 存取Treasure Check — 讓使用者在Admin中存取Treasure Check的實驗功能
* 存取使用者 — 提供使用者在管理員中編輯和管理使用者（而非角色）的存取權
* 存取Webhook — 讓使用者能夠存取Admin中的Webhook，以設定詳細資料和回應對應
* 存取工作區和分割區 — 提供使用者在Admin中建立、編輯和刪除工作區和分割區的存取權

## Access API  {#access-api}

僅授予&#x200B;**API**&#x200B;的使用者對下列個別API的&#x200B;**角色**&#x200B;存取權。

* 存取使用者管理API
* 啟動行銷活動
* 核准Assets
* 停用行銷活動
* 執行行銷活動
* 唯讀活動
* 唯讀活動中繼資料
* 唯讀Assets
* 唯讀行銷活動
* 唯讀公司
* 唯讀自訂物件
* 唯讀自訂物件型別
* 唯讀具名帳戶
* 唯讀具名帳戶清單
* 唯讀機會
* 唯讀人員
* 唯讀平台Insight量度
* 唯讀重新導向規則
* 唯讀銷售人員
* 讀寫活動
* 讀寫活動中繼資料
* 讀寫Assets
* 讀寫行銷活動
* 讀寫公司
* 讀寫自訂物件
* 讀寫具名帳戶
* 讀寫具名帳戶清單
* 讀寫機會
* 讀寫人員
* 讀寫重新導向規則
* 讀寫銷售人員
* 讀寫結構描述自訂欄位
* 讀寫結構描述標準欄位

## 存取Analytics {#access-analytics}

讓使用者能存取Analytics標籤、電子郵件分析、報表及以下三個專案（未勾選者除外）。

* 存取Revenue Explorer — 取消核取將移除使用者對Revenue Explorer的存取權
* 建立報表 — 提供使用者在Analytics和行銷活動中建立、複製、讀取、更新和移動報表資產的存取權，以及收入週期Modeler資產
* 刪除報告 — 取消核取將移除使用者刪除報告的能力
* 匯出Analytics資料 — 取消勾選會移除使用者匯出Analytics資料的能力

## 存取行事曆簡報 {#access-calendar-presentations}

讓使用者可以存取「行事曆」簡報 — 在底部顯示「簡報」按鈕。

* 編輯行事曆簡報 — 可讓使用者編輯行事曆中的簡報

## 存取Design Studio {#access-design-studio}

可讓使用者存取Design Studio標籤和樹狀檢視，但無法存取詳細資訊。

* 存取電子郵件
  * 編輯電子郵件 — 提供使用者編輯、建立和複製電子郵件的許可權
    * 製作和編輯營運電子郵件 — 授予使用者建立和/或編輯營運電子郵件的許可權。 請參閱：[讓電子郵件運作](/help/marketo/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational.md)

    * 核准電子郵件 — 讓使用者可核准電子郵件。
    * 刪除電子郵件 — 讓使用者可以刪除電子郵件。
    * 設定品牌領域 — 讓使用者能夠使用品牌領域。 請參閱： [新增其他品牌化網域](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/add-an-additional-branding-domain.md)

* 存取電子郵件範本

  * 核准電子郵件範本
  * 刪除電子郵件範本
  * 編輯電子郵件範本 — 編輯、建立和複製電子郵件範本

* 存取表單

  * 核准表單
  * 刪除表單
  * 編輯表單 — 編輯、建立和複製表單

* 存取影像

  * 刪除影像
  * 上傳影像

* 存取登陸頁面

  * 核准登陸頁面
  * 刪除登陸頁面
  * 編輯登陸頁面 — 編輯、建立和複製登陸頁面

* 存取登入頁面範本

  * 核准登陸頁面範本
  * 刪除登入頁面範本
  * 編輯登入頁面範本 — 編輯、建立和複製登入頁面範本

* 存取代碼片段

  * 核准程式碼片段
  * 刪除程式碼片段
  * 編輯代碼片段

* 存取社交應用程式

  * 核准社交應用程式
  * 刪除社交應用程式
  * 編輯社交應用程式

## Access資料庫 {#access-database}

檢視資料庫，以及檢視和編輯智慧/靜態清單。

* 存取區段

  * 核准分段
  * 刪除分段
  * 編輯分段

* 刪除人員
* 建立清單
  * 存取在資料庫和行銷活動中建立清單資產
  * 存取在資料庫和行銷活動中建立智慧列示資產
* 刪除清單
* 編輯人員 — 防止手動編輯和執行單一流程步驟；您仍然可以透過執行行銷活動來編輯人員
* 匯出人員 — 從資料庫清單匯出試算表
* 匯入自訂物件
* 匯入清單
* 合併人員
* 執行單一流程動作 — 讓使用者對資料庫中的人員執行&#x200B;**變更資料值**&#x200B;流程步驟

* 檢視機會資料 — 隱藏個人詳細資訊頁面上的機會資訊

## 存取行銷活動 {#access-marketing-activities}

檢視行銷活動標籤、行銷活動和行銷活動資料夾。

* 存取簡訊訊息

  * 核准簡訊訊息
  * 刪除簡訊訊息
  * 編輯SMS訊息

* 存取推播通知

  * 核准推播通知
  * 刪除推播通知
  * 編輯推播通知

* 存取獎勵
* 啟動觸發程式行銷活動
* 核准電子郵件方案
* 原地複製行銷資產
* 刪除行銷資產
* 編輯行銷活動限制
* 編輯行銷資產
* 匯出行銷活動內容
* 匯入計畫
* 清單匯入
* 排程批次行銷活動

## 目標定位與Personalization {#targeting-and-personalization}

* 管理Web Personalization
* CRE行銷活動編輯器
* CRE Campaign啟動器
* 網站行銷活動編輯器
* 網頁行銷活動啟動器

Workspace管理

* 特定Workspace的管理員存取權（僅限已啟用工作區時）
* 在工作區之間移動資產（前提是您已啟用工作區）
