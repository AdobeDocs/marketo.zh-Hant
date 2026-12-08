---
description: 瞭解AWS移轉如何影響您的Marketo Engage訂閱，包括時程表、預期的服務影響以及建議的準備步驟。
title: AWS移轉
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
source-git-commit: 3d6924894c5de2b13e55051eb7cb8a7544304e8a
workflow-type: tm+mt
source-wordcount: '1459'
ht-degree: 5%
---
# AWS移轉 {#aws-migration}

在接下來的幾個月中，所有Marketo Engage訂閱都將從私人資料中心移轉至AWS公用雲端，以提升可靠性、擴充性和速度。

您將會在[移轉](#identify)前約30天收到電子郵件和應用程式內通知。 使用本指南進行準備。

## 建議的動作 {#actions}

在移轉期間，所有Marketo Engage服務都將無法使用。 建議您採取下列步驟，以免對業務造成任何影響。

* **避免建立或更新銷售機會/人員**，或執行修改人員記錄的程式。

* **不要觸發後續程式**，因為所有排程的行銷活動都將暫停。

* **暫時停用所有傳送資料給Marketo Engage或從接收資料的整合**。

* **避免執行**&#x200B;資料匯入或匯出，或任何主要的銷售機會/人員產生行銷活動。

* **檢閱並更新IP允許清單**，以取得登入、API存取、電子郵件傳送、網頁追蹤和整合（例如CRM同步處理和Webhook）。

* **新增IP位址**&#x200B;並保留您目前的IP不變。 如需新增的IP位址，請參閱[&#128279;](#ip-addresses)下方的表格。

## 預期的服務影響 {#impacts}

您無需對下列影響執行任何動作。

* **CRM整合和LaunchPoint服務**&#x200B;將會停用，但之後應該會自動繼續。
* **登陸頁面、表單和資料彙集**&#x200B;將無法使用，且會顯示維護訊息（請參閱下文）。

  ![當您的客戶在停機期間存取您的Marketo Engage登入頁面時看到的訊息](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>如果您使用[外部表單](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"}，並且想要避免在移轉期間無法使用Marketo Engage時收集而遺失表單提交資料，請事先聯絡[Adobe支援](https://experienceleague.adobe.com/zh-hant/support){target="_blank"} **至少兩個工作日**，並提供表單ID和您訂閱的Munchkin ID。

## 識別您的資料中心/Pod {#identify}

在檢閱下列排程之前，[請先瞭解如何識別](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"}您的訂閱所在的資料中心和pod/伺服器。

## 排程 {#schedule}

新日期和Data Center/Pod資訊會定期新增或變更，因此請監視此排程以取得更新。 沒有選擇退出或要求將移轉移至其他日期的選項。

如果移轉由於某個原因失敗，您將會收到通知，而Adobe將會重新排程。

+++2026年排程

### 2026 年 7 月 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">資料中心/Pod</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">狀態</th>
  </tr>
  <tr>
   <td>2026年7月8日</td>
   <td>AB69<br>
   AB64</td>
   <td>下午5點PDT<br>
   下午6點PDT</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年7月9日</td>
   <td>AB70</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月11日</td>
   <td>AB46</td>
   <td>上午10點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月13日</td>
   <td>NLD101</td>
   <td>上午10點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月15日</td>
   <td>NLD102<br>
   NLD104</td>
   <td>上午10點PDT<br>
   上午11點PDT</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年7月17日</td>
   <td>NLD103<br>
   NLD105</td>
   <td>上午10點PDT<br>
   上午11點PDT</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年7月21日</td>
   <td>AB54</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月23日</td>
   <td>AB48</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年7月31日</td>
   <td>AB43</td>
   <td>下午3點PDT</td>
   <td>已完成</td>
  </tr>
  </tbody>
</table>

### 2026 年 8 月 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">資料中心/Pod</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">狀態</th>
  </tr>
  <tr>
   <td>2026年8月12日</td>
   <td>AB61<br>
   AB17</td>
   <td>下午3點PDT<br>
   下午4點PDT</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
  <td>2026年8月13日</td>
   <td>AB68</td>
   <td>下午4點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年8月20日</td>
   <td>AB42</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年8月26日</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td>下午<i>5 PDT</i><br>
   下午6點PDT</td>
   <td><i>已延遲（日期待定）</i><br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年8月28日</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td>下午<i>3 PDT</i><br>
   下午4點PDT</td>
   <td><i>已延遲（日期待定）</i><br>
   已完成</td>
  </tr>
  </tbody>
</table>

### 2026 年 9 月 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">資料中心/Pod</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">狀態</th>
  </tr>
  <tr>
   <td>2026年9月8日</td>
   <td>AB01<br>
   AB02</td>
   <td>下午5點PDT<br>
   下午6點PDT</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年9月10日</td>
   <td>AB03</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年9月15日</td>
   <td>AB05</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年9月17日</td>
   <td>AB07</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年9月22日</td>
   <td>AB09</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年9月25日</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td>下午<i>4 PDT</i><br>
   下午5點PDT</td>
   <td><i>已延遲（日期待定）</i><br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年9月29日</td>
   <td><i>AB14</i></td>
   <td><i>下午6點PDT</i></td>
   <td><i>已延遲（日期待定）</i></td>
  </tr>
  </tbody>
</table>

### 2026 年 10 月 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">資料中心/Pod</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">狀態</th>
  </tr>
  <tr>
   <td>2026年10月1日</td>
   <td>AB16</td>
   <td>下午6點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年10月9日</td>
   <td>AB19<br>
   AB22</td>
   <td>下午4點PDT<br>
   下午5點PDT</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年10月16日</td>
   <td>AB23</td>
   <td>下午4點PDT</td>
   <td>已完成</td>
  </tr>
   <tr>
   <td>2026年10月21日</td>
   <td>AB38</td>
   <td>下午5點PDT</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年10月22日</td>
   <td>AB51<br>
   AB52</td>
   <td>下午5點PDT<br>
   下午6點PDT</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  <tr>
   <td>2026年10月28日</td>
   <td>AB15<br>
   AB25</td>
   <td>下午5點PDT<br>
   下午6點PDT</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  </tbody>
</table>

### 2026 年 11 月 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">資料中心/Pod</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">狀態</th>
  </tr>
  <tr>
   <td>2026年11月6</td>
   <td>AB18</td>
   <td>下午4點（太平洋標準時間）</td>
   <td>已完成</td>
  </tr>
  <tr>
   <td>2026年11月18日</td>
   <td><i>SJ14</i></td>
   <td><i>下午5點（太平洋標準時間）</i></td>
   <td><i>已延遲（日期待定）</i></td>
  </tr>
  <tr>
   <td>2026年11月20日</td>
   <td>AB44<br>
   SJ38</td>
   <td>下午5點（太平洋標準時間）<br>
   下午6點（太平洋標準時間）</td>
   <td>已完成<br>
   已完成</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">日期</th>
   <th style="width:25%">資料中心/Pod</th>
   <th style="width:25%">時間</th>
   <th style="width:25%">狀態</th>
  </tr>
  <tr>
   <td>2027年1月14日</td>
   <td>日本精工01<br>
   ABQ</td>
   <td>下午4點（太平洋標準時間）<br>
   下午5點（太平洋標準時間）</td>
   <td>準時發行<br>
   依排程</td>
  </tr>
  <tr>
   <td>2027年1月20日</td>
   <td>AB04<br>
   SJ19</td>
   <td>下午4點（太平洋標準時間）<br>
   下午5點（太平洋標準時間）</td>
   <td>準時發行<br>
   依排程</td>
  </tr>
  <tr>
   <td>2027年1月22日</td>
   <td>SJ27<br>
   AB21</td>
   <td>下午4點（太平洋標準時間）<br>
   下午5點（太平洋標準時間）</td>
   <td>準時發行<br>
   依排程</td>
  </tr>
  <tr>
   <td>2027年1月27日</td>
   <td>日本精工03<br>
   AB12</td>
   <td>下午4點（太平洋標準時間）<br>
   下午5點（太平洋標準時間）</td>
   <td>準時發行<br>
   依排程</td>
  </tr>
  <tr>
   <td>2027年1月29日</td>
   <td>SJ39<br>
   SJ29</td>
   <td>下午4點（太平洋標準時間）<br>
   下午5點（太平洋標準時間）</td>
   <td>準時發行<br>
   依排程</td>
  </tr>
  </tbody>
</table>

## 要新增的IP位址 {#ip-addresses}

如果您的組織使用IP允許清單、防火牆、存取控制清單、安全性群組，或任何其他設定為接受來自Marketo Engage的連線的伺服器或協力廠商服務，請與您的IT部門合作，為您的資料中心新增下表列出的IP位址。

<table>
<tbody>
<tr>
  <th style="width:25%">資料中心</th>
  <th style="width:75%">IP位址</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## 更新與支援 {#support}

如需最新資訊，請將此頁面加入書籤。

若要取得狀態更新，您可以[訂閱以在移轉開始和完成時收到這些更新](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"}。 您也可以在移轉期間造訪[status.adobe.com](https://status.adobe.com/zh-tw/){target="_blank"}。

如果您有任何問題，請透過Admin Console的支援入口網站或[Experience League](https://experienceleague.adobe.com/zh-hant/support){target="_blank"}聯絡Adobe支援。

## 常見問題集 {#faq}

**資料儲存於何處？**

所有Marketo使用者資料都儲存在Amazon Web Services (AWS)上。 Marketo已將其基礎架構從擁有的實體資料中心移轉至AWS的企業級雲端平台。

**個人資料的具體儲存位置？**

個人資料儲存在AWS完全受管理的關聯式資料庫服務Amazon Aurora中。 Aurora會以六種方式在AWS地區的三個獨立可用區中複製資料，以保護個人資料免於硬體故障、儲存裝置降級和本地化基礎架構事件。

**誰擁有儲存環境？**

儲存基礎建設由Amazon Web Services (AWS)所擁有和營運。 Adobe (Marketo)是以AWS客戶的身分來運作，並採用共同責任模式：AWS負責基礎建設的安全性和可用性，而Adobe則負責基礎建設中執行之資料和應用程式的安全性。

**生產、備份/DR位置和儲存技術的完整詳細資料為何？**

Marketo使用Amazon Aurora （完全由AWS管理的雲端原生關聯式資料庫引擎）作為主要資料庫技術。 Aurora會將運算與儲存分離，以六種方式自動複製生產區域內3個可用區中的資料，並需要四份法定復本才能確認任何寫入操作。

Aurora也會即時執行持續自動備份至Amazon S3，以便在設定的保留期間內，隨時進行時間點復原(PITR)。

目前，Marketo的Aurora部署可在單一AWS區域運作，無需跨區域復寫。 生產資料會保留在指定的區域基礎架構中，而災難回覆是透過Aurora的多可用區儲存備援和持續備份來提供，而不是透過地理容錯移轉至次要區域。 隨著Marketo的AWS基礎建設日漸成熟，可進一步評估這項作業。

**在停機期間如何處理取消訂閱？**

系統仍會收到標準和清單取消訂閱（來自電子郵件使用者端），移轉後不久便會處理這些訂閱。

**暫停行銷活動是否有任何其他選擇？**

是的。 如果您想防止人員前進但不想遺失傳入的資料，請考慮以下選項：

* 新增選擇步驟：不要停用您的行銷活動，讓行銷活動保持作用中，但在流程最上方新增[等待流程步驟](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"}或立即的「不做任何事」步驟。 設定[選擇規則](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"}，將您的人員導向此暫停狀態，然後在您準備好時更新選擇規則。
* 從流量移除：如果人員已進入行銷活動，但您需要停止其進度，請使用[從流量移除](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"}動作將其拉出，而不永久停用行銷活動的觸發器。
* 替代批次：如果您不需要立即路由或回應，而且只想隔夜或依排程間隔處理人員，請考慮將觸發行銷活動轉換為批次行銷活動。
