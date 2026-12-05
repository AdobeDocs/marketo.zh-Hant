---
unique-page-id: 4720433
description: 設定 Marketo Engage 的通訊協定 - Marketo Engage 文件 - 產品文件
title: 設定 Marketo Engage 的通訊協定
exl-id: cf2fd4ac-9229-4e52-bb68-5732b44920ef
feature: Getting Started
TQID: 'https://experienceleague.adobe.com/n72OlCpE-aAbj1MCQumumk-sh9TUZe-bNpreVmVl2q8'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: ea90ebee-5c84-42d9-8b21-006bdabc95a3
    internal-label: Reporting
  - id: f71e690b-4480-4b67-9ef5-88f42f9cdfdb
    internal-label: Resources
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
subfeature_v2:
  - id: d5c7388a-594e-4d15-9b39-98d6ce479e8b
    internal-label: Microsoft Dynamics
  - id: fc9b09fe-b844-4544-887b-e420c3b82065
    internal-label: Webhooks
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '2186'
ht-degree: 82%
---
# 設定 Marketo Engage 的通訊協定{#configure-protocols-for-marketo-engage}

如果您或您的組織使用限制性的防火牆或 Proxy 伺服器設定，您或您的網路管理員可能需要將特定網域與 IP 位址範圍加入允許清單，以確保 Adobe Marketo Engage 如預期般運作。

如需協助實作下列通訊協定，請和您的 IT 部門分享本文。 如果他們使用允許清單來限制網頁存取，請確保他們新增以下網域 (包括星號)，以便允許所有 Marketo Engage 資源和 WebSocket：

* `*.marketo.com`
* `*.marketodesigner.com`
* `*.mktoweb.com`
* `*.experience.adobe.com`
* `*.adobe.net`

## 步驟1：建立登陸頁面和電子郵件的 DNS 記錄 {#step-create-dns-records-for-landing-pages-and-email}

**追蹤連結 CNAME**

您的行銷團隊應傳送給您兩個新 CNAME 記錄的要求。 第一個是用於登陸頁面 URL，讓登陸頁面以反映您網域的 URL 顯示，而非以 Marketo Engage (實際主機) 顯示。 第二個用於追蹤從 Marketo Engage 傳送的電子郵件中所包含的連結。

`1` **為登陸頁面新增 CNAME**

將傳送給您的登陸頁面 CNAME 新增至您的 DNS 記錄，這樣 `[YourLandingPageCNAME]` 即會指向指派給您的 Marketo Engage 登陸頁面的唯一帳戶字串。 登入您的網域註冊機構的網站，然後輸入登陸頁面 CNAME 和帳戶字串。 這通常包含三個欄位：

* 別名：輸入 `[YourLandingPageCNAME]` (由行銷提供)
* 類型：CNAME
* 指向：輸入 `[MunchkinID].mktoweb.com` (由行銷提供)

`2` **新增電子郵件追蹤連結的 CNAME**

新增傳送給您的電子郵件CNAME行銷，讓`[YourEmailCNAME]`指向[MktoTrackingLink] （Marketo Engage指派的預設追蹤連結），格式為：
`[YourEmailCNAME].[YourDomain].com` IN CNAME `[MktoTrackingLink]`

例如：

`pages.abc.com IN CNAME mkto-a0244.com`

>[!NOTE]
>
>`[MktoTrackingLink]` 必須是預設品牌化網域。

`3` **通知您的行銷團隊**

完成此流程時，請通知您的行銷團隊。

`4` **聯絡 [Adobe 支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant){target="_blank"}，以開始佈建 SSL 憑證的流程。**

此流程可能需要最多 3 個工作天才能完成。

## 步驟 2：將 Marketo Engage IP 加入允許清單 {#step-allowlist-marketo-ips}

您的行銷群組使用 Marketo Engage 來傳送測試電子郵件 (在傳送電子郵件群發前的最佳做法) 時，測試電子郵件有時會遭到反垃圾郵件系統封鎖，這些系統依賴寄件者 IP 位址來驗證電子郵件是否有效。 為確保這些測試電子郵件順利送達，請將 Marketo Engage 新增至您的允許清單。

將這些 IP 位址新增至您的公司允許清單：

130.248.172.0/24

130.248.173.0/24

130.248.244.88/29

185.28.196.0/22

192.28.144.0/20

192.28.160.0/19

199.15.212.0/22

有些反垃圾郵件系統會使用電子郵件返回路徑 (Return-Path) 欄位而不是 IP 位址來設定允許清單。 在這些情況下，最好的方法是將 &#39;&#42;.mktomail.com&#39; 加入允許清單，因為 Marketo Engage 會使用好幾個信箱子網域。 其他反垃圾郵件系統則會根據寄件者地址來設定允許清單。 在這些情況下，請務必包含您的行銷群組用來與人員/銷售線索通訊的所有傳送 (「寄件者」) 網域。

>[!NOTE]
>
>Postini 採用獨特技術，並要求將 IP 範圍加入允許清單。 請參閱[使用 Postini 進行允許清單設定](https://nation.marketo.com/docs/DOC-1066)。

## 步驟 3：設定 SPF 和 DKIM {#step-set-up-spf-and-dkim}

您的行銷團隊應該已經傳送給您 DKIM (Domain Keys Identified Mail) 資訊，以便新增至您的 DNS 資源記錄 (如下所列)。 依照下列步驟即可成功地設定 DKIM 和 SPF (寄件者原則框架)，然後通知您的行銷團隊此項目已更新。

1. 若要設定 SPF，請將下面一行新增至我們的 DNS 項目：

   `[CompanyDomain]` IN TXT v=spf1 mx ip4：`[CorpIP]`
   包含： mktomail.com ~all

   如果在我們的 DNS 項目中已經有現有的 SPF 記錄，則只要新增以下內容即可：
   包含： mktomail.com

   將 CompanyDomain 以您的網站主網域 (例如 `(company.com/)`) 取代，並將 CorpIP 替換成您公司電子郵件伺服器的 IP 位址 (例如， &quot;255.255.255.255&quot;). 如果您要透過 Marketo Engage 從多個網域傳送電子郵件，請要求 IT 人員為每個網域新增此行 (在同一行)。

1. 若是 DKIM，請為每個我們要設定的網域建立 DNS 資源記錄。 下列為我們將簽署的每個網域的主機記錄和 TXT 值：

   `[DKIMDomain1]`：主機記錄為 `[HostRecord1]`，TXT 值為 `[TXTValue1]`。

   `[DKIMDomain2]`：主機記錄為 `[HostRecord2]`，TXT 值為 `[TXTValue2]`。

   請依照[此處的指示](/help/marketo/product-docs/email-marketing/deliverability/set-up-a-custom-dkim-signature.md){target="_blank"}為您已設定的每個 DKIMDomain 複製 HostRecord 和 TXTValue。 IT 人員完成此步驟後，別忘了在「管理員 > 電子郵件 > DKIM」中驗證每個網域。

## 步驟 4：設定 DMARC {#set-up-dmarc}

DMARC (Domain-based Message Authentication, Reporting &amp; Conformance) 是一種驗證通訊協定，用於協助組織保護其網域免於未經授權的使用。 DMARC 可擴展現有的驗證通訊協定 (例如 SPF 和 DKIM)，以便在收件者的網域驗證失敗時，可通知收件者伺服器應採取什麼動作。 雖然 DMARC 目前為選用項目，但強烈建議您使用，因為這樣可以為貴組織的品牌和聲譽提供更佳保護。 Google 和 Yahoo 等主要供應商從 2024 年 2 月開始即要求大量郵件的寄件者使用 DMARC。

要讓 DMARC 正常運作，您必須至少擁有以下其中一項 DNS TXT 記錄：

* 有效的 SPF
* 為您的寄件者: 網域設定有效的 DKIM 記錄 (建議用於 Marketo Engage)。

此外，您必須為您的寄件者: 網域設定 DMARC 特定 DNS TXT 記錄。 您可定義一個自由選擇的電子郵件地址，以指定組織內接收 DMARC 報告的位置，以便您監視報告。

建議您逐步推出DMARC實作，將DMARC政策從p=none提升至p=quarantine、至p=reject，因為您已經瞭解DMARC的潛在影響，並將DMARC政策設定為放鬆SPF和DKIM的一致性。

### DMARC 範例工作流程 {#dmarc-example-workflow}

1. 如果您已設定為可接收DMARC報表，您應執行下列動作……

   I. 分析您收到的意見反應與報告並使用 (p=none)，這會告知接收者不要對驗證失敗的郵件執行任何動作，但仍將電子郵件報告傳送給寄件者。

   II. 如果合法郵件驗證失敗，請檢閱並修正 SPF/DKIM 的問題。

   III. 確定 SPF 或 DKIM 是否一致，且是否通過所有合法電子郵件的驗證。

   IV. 檢閱報告以確保結果符合您根據 SPF/DKIM 原則所預期的結果。

1. 繼續將原則調整為 (p=quarantine)，這會告知接收電子郵件的伺服器將未通過驗證的電子郵件隔離 (這通常表示將這些郵件放入垃圾郵件資料夾中)。

   I. 檢閱報告以確保結果符合您的預期。

1. 如果您對p=隔離層級的訊息行為感到滿意，您可以將原則調整為（p=拒絕）。 p=reject 原則會告知接收者，完全拒絕 (退回) 來自驗證失敗網域的任何電子郵件。 啟用此原則後，只有確認為已經過網域 100% 驗證的電子郵件才有機會進入收件匣。

>[!CAUTION]
>
>請謹慎使用此原則，並判斷其是否適合您的組織。

### DMARC 報告 {#dmarc-reporting}

DMARC 可以接收未通過 SPF/DKIM 驗證的電子郵件之報告。 在驗證流程中，ISP 服務商會產生兩種不同的報告，寄件者可透過 DMARC 原則中的 RUA/RUF 標記來接收這些報告。

* 彙總報告 (RUA)：不包含任何可能屬於 GDPR (一般資料保護規範) 敏感資訊的 PII (個人識別資訊)。

* 鑑識報告 (RUF)：包含屬於 GDPR 敏感資訊的電子郵件地址。 在使用之前，最好是在內部檢查如何處理需要符合GDPR的資訊。

這些報告的主要用途是讓您大致了解哪些電子郵件正遭到偽冒嘗試。 這些報告含有大量技術知識，因此最好透過第三方工具來消化。

### DMARC 記錄範例 {#example-dmarc-records}

* 最低限度記錄：`v=DMARC1; p=none`

* 導向至電子郵件地址以便接收報告的記錄：`v=DMARC1; p=none;  rua=mailto:emaill@domain.com;     ruf=mailto:email@domain.com`

### DMARC 標記及其功用 {#dmarc-tags-and-what-they-do}

DMARC 記錄有多個組成部分，稱為 DMARC 標記。 每個標記都有一個值，可用來指定 DMARC 的某個部分。

<table>
<thead>
  <tr>
    <th>標記名稱 </th>
    <th>必要/選用 </th>
    <th>功能 </th>
    <th>範例 </th>
    <th>預設值 </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>v</td>
    <td>必要</td>
    <td>此 DMARC 標記會指定版本。 目前只有一個版本，因此其固定值為 v=DMARC1</td>
    <td>V=DMARC1 DMARC1</td>
    <td>DMARC1</td>
  </tr>
  <tr>
    <td>p</td>
    <td>必要</td>
    <td>顯示已選取的 DMARC 原則，並指示接收者報告、隔離或拒絕未通過驗證檢查的電子郵件。</td>
    <td>p=none、quarantine 或 reject</td>
    <td>-</td>
  </tr>
  <tr>
    <td>fo</td>
    <td>選用</td>
    <td>允許網域擁有者指定報告選項。</td>
    <td>0：如果一切失敗，則產生報表
    <br>1：如果發生任何失敗，則產生報告
    <br>d：如果DKIM失敗則產生報告
    <br>：如果SPF失敗，則產生報告</td>
    <td>1 (DMARC 報告建議使用)</td>
  </tr>
  <tr>
    <td>pct</td>
    <td>選用</td>
    <td>告知需要篩選之郵件的百分比。</td>
    <td>pct=20</td>
    <td>100</td>
  </tr>
  <tr>
    <td>rua</td>
    <td>選用 (建議)</td>
    <td>識別彙總報告的送達位置。</td>
    <td>rua=mailto:aggrep@example.com</td>
    <td>-</td>
  </tr>
  <tr>
    <td>ruf</td>
    <td>選用 (建議)</td>
    <td>識別鑑識報告的送達位置。</td>
    <td>ruf=mailto:authfail@example.com</td>
    <td>-</td>
  </tr>
  <tr>
    <td>sp</td>
    <td>選用</td>
    <td>為上層網域的子網域指定 DMARC 原則。</td>
    <td>sp=reject</td>
    <td>-</td>
  </tr>
  <tr>
    <td>adkim</td>
    <td>選用</td>
    <td>可以是 Strict (s) 或 Relaxed ®。 寬鬆比對表示用於 DKIM 簽章的網域可以是「寄件者」地址的子網域。 嚴格比對表示用於 DKIM 簽章的網域必須和用於寄件者地址的網域完全相符。</td>
    <td>adkim=r </td>
    <td>r</td>
  </tr>
  <tr>
    <td>aspf</td>
    <td>選用</td>
    <td>可以是嚴格 (s) 或寬鬆 ®。 寬鬆比對表示 ReturnPath 網域可以是寄件者地址的子網域。 嚴格比對表示 Return-Path 網域必須和寄件者地址完全相符。</td>
    <td>aspf=r</td>
    <td>r</td>
  </tr>
</tbody>
</table>

如需有關 DMARC 及其所有選項的完整詳細資料，請造訪 [https://dmarc.org/](https://dmarc.org/){target="_blank"}。

### DMARC 和 Marketo Engage {#dmarc-and-marketo-engage}

DMARC 有兩種比對類型：DKIM 比對和 SPF 比對。

>[!NOTE]
>
>建議在DKIM上與Marketo Engage的SPF上進行DMARC校準。

* DKIM 對齊的 DMARC—若要設定 DKIM 對齊的 DMARC，您必須：

  * 為您的郵件的寄件者: 網域設定 DKIM。 使用[&#128279;](/help/marketo/product-docs/email-marketing/deliverability/set-up-a-custom-dkim-signature.md){target="_blank"}本文中的指示。
  * 為先前已設定的寄件者:/DKIM 網域設定 DMARC

* 與 DMARC 比對的 SPF - 若要透過具品牌識別的 return-path 來設定與 DMARC 比對的 SPF，您必須：

  * 設定具品牌識別的 Return-Path 網域
    * 設定適當的 SPF 記錄
    * 將 MX 記錄變更為指向傳送出您的郵件之資料中心的預設 MX

  * 設定具品牌識別的 Return-Path 網域之 DMARC

* 如果您透過專用IP從Marketo Engage傳送郵件，但尚未實作品牌傳迴路徑，或不確定您是否有，請開啟[Adobe支援](https://experienceleague.adobe.com/support/v2/?lang=zh-Hant){target="_blank"}的票證。

* 如果您是透過共用IP集區從Marketo Engage傳送郵件，您可以透過[在此套用](https://na-sjg.marketo.com/lp/marketoprivacydemo/Trusted-IP-Sending-Range-Program.html){target="_blank"}來檢視您是否符合信任的IP資格。 具品牌識別的 return-path 會免費提供給從 Marketo Engage 受信任的 IP 傳送的使用者。 如果此方案獲得核准，請聯繫 Adobe 支援部門來設定具品牌識別的 return-path。

  * 受信任的 IP：IP 的共用集區，保留給每月寄送量低於 75,000 封、且不符合專用 IP 資格的少量使用者。 這些使用者也必須滿足最佳做法的需求。

* 如果您透過共用IP從Marketo Engage傳送郵件，但不符合信任的IP資格，且每月傳送的郵件超過100,000封，您將需要聯絡Adobe客戶團隊（您的客戶經理）以購買專用IP。

* 在 Marketo Engage 中，不支援也不建議使用嚴格的 SPF 比對。

## 步驟 5：設定您的網域的 MX 記錄 {#step-set-up-mx-records-for-your-domain}

MX記錄可讓您接收寄送電子郵件至之網域的郵件，以處理回覆及自動回應者。 如果您從公司網域傳送，您可能已設定此專案。 如果沒有，您通常可以將其設定為對應至您公司網域的 MX 記錄。

## 傳出 IP 位址 {#outbound-ip-addresses}

傳出連線是 Marketo Engage 代表您與網際網路上的伺服器所建立的連線。 與您合作的部分合作夥伴/廠商或者您自己的 IT 組織可能會使用允許清單來限制對伺服器的存取。 如果是這樣，您必須把 Marketo Engage 的傳出 IP 位址區塊提供給他們，以便新增至允許清單中。

### Webhooks

Marketo Engage [Webhook](/help/marketo/product-docs/administration/additional-integrations/create-a-webhook.md){target="_blank"} 為傳出整合機制。 在智慧行銷活動中，執行[呼叫 Webhook](/help/marketo/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/call-webhook.md){target="_blank"} 流程動作時，會向外部 Web 服務發出 HTTP 要求。 如果 Web 服務發佈者使用外部 Web 服務所在網路的防火牆上的允許清單，則發佈者必須將下列 IP 位址區塊新增至其允許清單。

### CRM 同步

Marketo Engage [Salesforce CRM Sync](/help/marketo/product-docs/crm-sync/salesforce-sync/sfdc-sync-details/add-an-existing-salesforce-field-to-the-marketo-sync.md){target="_blank"} 和 [Microsoft Dynamics Sync](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/understanding-the-microsoft-dynamics-sync.md){target="_blank"} 為整合機制，會向您的 CRM 廠商所發佈的 API 發送傳出 HTTP 要求。 您必須確保您的 IT 組織不會封鎖下列任何 IP 位址區塊，而使其無法存取您的 CRM 廠商 API。

### Marketo Engage傳出IP位址區塊

下列表格會涵蓋所有發出傳出呼叫的 Marketo Engage 伺服器。 如果您正在設定任何IP允許清單、伺服器、防火牆、存取控制清單、安全性群組或協力廠商服務，以接收來自Marketo Engage的傳出連線，請使用下列清單。

**IP區塊（CIDR標籤法）**

<table>
 <tbody>
   <tr>
   <td>130.248.172.0/24</td>
   <td>130.248.173.0/24</td>
  </tr>
   <tr>
   <td>130.248.244.88/29</td>
   <td>185.28.196.0/22</td>
  </tr>
  <tr>
   <td>192.28.144.0/20</td>
   <td>192.28.160.0/19</td>
  </tr>
  <tr>
   <td>199.15.212.0/22</td>
   <td> </td>
  </tr>
  </tbody>
</table>

<br>

**個別IP位址**
<table>
  <tbody>
    <tr>
      <td>13.237.155.207</td>
      <td>13.55.192.247</td>
      <td>18.200.201.81</td>
    </tr>
    <tr>
      <td>34.247.24.245</td>
      <td>35.165.244.220</td>
      <td>44.235.171.179</td>
    </tr>
    <tr>
      <td>52.20.211.99</td>
      <td>52.64.109.86</td>
      <td>54.160.246.246</td>
    </tr>
    <tr>
      <td>54.212.167.17</td>
      <td>54.220.138.65</td>
      <td>54.237.141.197</td>
    </tr>
    <tr>
      <td>66.235.146.130</td>
      <td>66.235.146.131</td>
      <td>124.47.174.193</td>
    </tr>
    <tr>
      <td>130.248.168.16</td>
      <td>130.248.168.17</td>
      <td>199.15.213.245</td>
    </tr>
    <tr>
      <td>199.15.215.245</td>
      <td> </td>
      <td> </td>
    </tr>
  </tbody>
</table>
