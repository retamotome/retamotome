附錄 | Appendix  
# 專案工作說明書 | STATEMENT OF WORK (SOW)  

[![Consulting Service](../img/ConsultingTeamBanner.png)](Quotation.md)  

本附件為 [RETA 專案型獨立技術策略與系統架構顧問服務合約](ProjectBasedConsultingAgreement.md) 之一部分。  
This Statement of Work ("SOW") forms an integral part of the [RETA Project-Based Independent Technology Strategy and System Architecture Consulting Master Services Agreement](ProjectBasedConsultingAgreement.md).  

> [!note]  
> 機密與使用限制 | Confidentiality & Restricted Use  
> 工作說明書（SOW）及其所載之定價結構、點數制度、架構方法論與分析框架，均屬顧問方之專有商業機密與智慧財產權（Proprietary & Confidential）。本文件僅供委託方評估及執行「[專案名稱]」之內部專用途徑使用；未經顧問方事前書面同意，不得向任何第三方揭露、轉發、重製或用於其他專案。  
> This Statement of Work (SOW), including its pricing structure, consulting points model, architectural methodologies, and analytical frameworks, constitutes the Consultant's proprietary and confidential information. It is provided solely for the Client's internal evaluation and execution of "[Project Name]" and may not be disclosed, distributed, reproduced, or used for any other purpose without the Consultant's prior written consent.   

## A.1 專案基本資料 | Project Information

| 項目 / Item | 內容 / Details |
|---|---|
| Project Name | __________________ |
| Project ID | __________________ |
| Client | __________________ |
| Project Start Date | `[YYYY/MM/DD]` |
| Target Completion Date | `[YYYY/MM/DD]` |
| Client Single Point of Contact (SPOC) | `[ Name / Title / Email]` |

## A.2 專案目標 | Project Objectives

本專案旨在協助乙方針對「`[目標系統／核心業務名稱]`」進行現況架構痛點診斷、系統邊界收斂與目標技術架構設計，產出具備可擴展性、高資料一致性及明確介面規範之系統分析與架構規格文件，作為乙方後續內部開發或第三方委外建置之決策與執行依據。本專案交付成果屬專業技術顧問評估與規格建議，不構成對乙方最終商業營運指標或系統上線成效之保證（詳見[主合約](ProjectBasedConsultingAgreement.md)第 3.6 條）。

This Project aims to assist the Client in diagnosing current architectural bottlenecks, defining clear system boundaries, and designing the target technical architecture for "`[Target System / Core Business Name]`." The engagement will produce system analysis and architectural specification documents featuring scalability, high data consistency, and well-defined interface standards to serve as the decision-making and execution baseline for the Client's subsequent internal development or third-party implementation. Deliverables under this Project constitute professional technical advisory assessments and specifications and do not guarantee specific business outcomes or production performance (pursuant to Section 3.6 of the [MSA](ProjectBasedConsultingAgreement.md)).


## A.3 服務範圍 | Scope of Services

1. **納入分析之目標系統與業務模組：** 本專案僅涵蓋以下指定範圍：`[例如：（1）核心訂單與交易狀態機模組；（2）會員權限與身分驗證介面；（3）帳務核對與資料一致性檢核機制]`。未列入本款之其他既有系統、周邊子系統或延伸業務流程，均不納入本專案分析範圍。  
2. **顧問服務層級：** 甲方僅負責業務流程拆解、系統邊界定義、目標架構藍圖、核心資料庫結構（ERD）及關鍵 API 介面規格之設計與審查，不涉入程式碼撰寫、系統部署或日常維運（詳見第 A.10 條）。  

1. **Designated Systems and Business Modules in Scope:** This Project is strictly limited to the following designated modules: `[e.g., (1) Core Order and Transaction State Machine Module; (2) Member Identity and Authentication Interfaces; and (3) Financial Reconciliation and Data Consistency Verification Mechanisms]`. Any legacy systems, peripheral subsystems, or extended business processes not listed herein are excluded from the scope of this Project.  
2. **Advisory Service Level:** The Consultant's responsibilities are strictly confined to business process decomposition, system boundary definition, target architecture blueprinting, core Entity-Relationship Diagram (ERD) design, and key API interface specification and review, excluding coding, system deployment, and daily operations (see Section A.10).  


## A.4 交付成果 | Deliverables

本專案之所有書面交付成果均以唯讀文件格式（PDF 或 Markdown）交付，不包含原始可編輯設計工程檔（如原生繪圖檔）或可執行程式碼；各交付項目明細如下：

All written Deliverables under this Project shall be delivered in read-only document formats (PDF or Markdown) and shall exclude native editable design source files or executable source code. Specific Deliverables are detailed below:

| 交付編號<br>ID | 所屬階段<br>Phase | 交付成果名稱<br>Deliverable Name | 交付格式<br>Format | 預定交付日<br>Target Delivery Date |
| :--- | :--- | :--- | :--- | :--- |
| **D1** | Phase 1 | **現況架構與痛點診斷報告**<br>As-Is Architecture & Pain-Point Analysis Report | PDF / Markdown | `[YYYY/MM/DD]`<br>（啟動後第 `[10]` 個工作日） |
| **D2** | Phase 1 | **系統邊界與業務範圍定義書**<br>System Boundary & Scope Definition Document | PDF / Markdown | `[YYYY/MM/DD]`<br>（啟動後第 `[10]` 個工作日） |
| **D3** | Phase 1 | **核心風險評估與可行性建議書**<br>Core Risk Assessment & Feasibility Recommendations | PDF / Markdown | `[YYYY/MM/DD]`<br>（啟動後第 `[10]` 個工作日） |
| **D4** | Phase 2 | **目標系統架構藍圖**<br>To-Be System Architecture Blueprint | PDF / Markdown | `[YYYY/MM/DD]`<br>（Phase 2 啟動後第 `[15]` 個工作日） |
| **D5** | Phase 2 | **核心資料流與資料庫結構設計（ERD）**<br>Core Data Flow & Entity-Relationship Diagram (ERD) | PDF / Markdown | `[YYYY/MM/DD]`<br>（Phase 2 啟動後第 `[15]` 個工作日） |
| **D6** | Phase 2 | **關鍵 API 介面規格與資料一致性驗證規範（含 Checksum / 容錯機制）**<br>Key API Interface Specifications & Data Consistency Verification Standards (incl. Checksum / Fault-Tolerance) | PDF / Markdown | `[YYYY/MM/DD]`<br>（Phase 2 啟動後第 `[15]` 個工作日） |
| **D7** | Phase 3<br>（選配） | **架構合規性抽檢紀錄與技術交接摘要**<br>Architecture Compliance Review Notes & Knowledge Transfer Summary | PDF / Markdown | Phase 3 啟動後 `[30]` 個日曆天內<br>（隨抽檢進度交付） |


## A.5 專案里程碑 | Project Milestones

除另有書面約定外，各階段須待前一階段交付成果驗收通過且該階段款項全數付清後，始啟動下一階段作業。

Unless otherwise agreed in writing, commencement of each subsequent phase is contingent upon formal acceptance of the preceding phase's Deliverables and full payment of all fees due for that phase.

| 專案階段<br>Project Phase | 對應交付物與完成條件<br>Deliverables & Completion Criteria | 階段報酬<br>Phase Fee | 請款與付款節點<br>Invoicing & Payment Milestones |
| :--- | :--- | :--- | :--- |
| **Phase 1：系統診斷與需求收斂**<br>System Assessment & Scope Alignment | 1. 交付第 A.4 條所列之 **D1、D2、D3** 完整文件。<br>2. 完成 1 場 Phase 1 成果說明與範圍確認會議（上限 90 分鐘）。<br><br>1. Delivery of complete documents **D1, D2, and D3** as specified in Section A.4.<br>2. Completion of one (1) Phase 1 briefing and scope alignment session (up to 90 minutes). | **`[40%]`**<br>NT$`[Amount]` | 工作說明書簽署後甲方開立 50% 啟動款請款文件，乙方於收訖後十四（14）日曆日內付款；甲方交付 D1–D3 並完成說明會議（或依第 A.6 條視為驗收通過）後開立 50% 尾款請款文件，乙方於收訖後十四（14）日曆日內付款。<br><br>Upon SOW execution, the Consultant issues an invoice for 50% initiation payment, payable by the Client within fourteen (14) calendar days after receipt; upon delivery of D1–D3 and completion of the briefing session (or deemed acceptance under Section A.6), the Consultant issues an invoice for the remaining 50%, payable within fourteen (14) calendar days after receipt. |
| **Phase 2：目標架構與規格設計**<br>Target Architecture & Specification Design | 1. 交付第 A.4 條所列之 **D4、D5、D6** 完整規格文件（不含工程實作與 Coding）。<br>2. 完成 1 場 Phase 2 架構設計審查會議（上限 90 分鐘）。<br><br>1. Delivery of complete specification documents **D4, D5, and D6** as specified in Section A.4 (excluding engineering implementation and coding).<br>2. Completion of one (1) Phase 2 architecture design review session (up to 90 minutes). | **`[40%]`**<br>NT$`[Amount]` | Phase 2 啟動前甲方開立 50% 階段款請款文件，乙方於收訖後十四（14）日曆日內付款；甲方交付 D4–D6 並完成設計審查會議（或依第 A.6 條視為驗收通過）後開立 50% 尾款請款文件，乙方於收訖後十四（14）日曆日內付款。<br><br>Prior to Phase 2 commencement, the Consultant issues an invoice for 50% of the Phase 2 fee, payable within fourteen (14) calendar days after receipt; upon delivery of D4–D6 and completion of the design review session (or deemed acceptance under Section A.6), the Consultant issues an invoice for the remaining 50%, payable within fourteen (14) calendar days after receipt. |
| **Phase 3：技術轉移與架構監工（選配）**<br>Knowledge Transfer & Architecture Governance (Optional) | 1. 開發團隊技術交接說明會（1 場，上限 90 分鐘）。<br>2. 關鍵里程碑架構合規性抽檢（上限 `[2]` 次，每次審查上限 `[2]` 小時）並交付 **D7**。<br><br>1. Engineering team knowledge transfer session (1 session, up to 90 minutes).<br>2. Key milestone architecture compliance reviews (up to `[2]` reviews, capped at `[2]` hours each) with delivery of **D7**. | **`[20%]`**<br>NT$`[Amount]` | 本階段自啟動日起算 `[30]` 個日曆天內有效，屆期未使用完畢之抽檢次數與時數額度自動結清、不予遞延或退費；Phase 3 啟動前甲方開立 100% 階段款請款文件，乙方於收訖後十四（14）日曆日內付清全額。<br><br>This phase remains valid for `[30]` calendar days from commencement, with any unused review allocation deemed settled automatically upon expiration without rollover or refund. Prior to Phase 3 commencement, the Consultant issues an invoice for 100% of the Phase 3 fee, payable within fourteen (14) calendar days after receipt. |


## A.6 驗收標準 | Acceptance Criteria

交付成果符合本工作說明書約定之交付項目與範圍，並完成對應階段說明或設計審查會議即符合驗收條件。乙方於交付日後七（7）個工作日內未提出具體書面修正意見者，視為本階段交付成果已驗收通過，甲方得逕行辦理請款。

Deliverables shall be deemed ready for acceptance upon delivery in accordance with the agreed scope and completion of the corresponding briefing or design review session. If the Client fails to provide specific written revision feedback within seven (7) Business Days following delivery, the Deliverables for such phase shall be deemed accepted, and the Consultant may proceed with invoicing.

驗收期間：交付後七（7）個工作日（逾期未提出具體書面意見視為自動驗收通過）。

Acceptance Period: Seven (7) Business Days following delivery (deemed accepted if no specific written feedback is provided within this period).

## A.7 專案費用 | Project Fees

本專案總顧問報酬為新臺幣（以下同）`[總金額]` 元整（`[含稅 / 未稅；若為個人勞務報酬，則依中華民國稅法規定辦理所得稅及二代健保補充保費代扣繳]`），依本工作說明書（SOW）約定之階段性里程碑分期請款與付款，並受[主合約](ProjectBasedConsultingAgreement.md)第 2.4 條（請款文件收訖後十四（14）日曆日內付款）及第 3.3 條（不包含工程實作）規範；除另有書面約定外，前一階段驗收並完成付款後，始啟動下一階段作業。  

The total consulting fee for this Project under this Statement of Work ("SOW") shall be NT$`[Total Amount]` (`[tax-inclusive / tax-exclusive; if compensated as individual professional service income, subject to income tax and second-generation National Health Insurance (NHI) supplementary premium withholdings in accordance with the tax laws of the Republic of China (Taiwan)]`), payable by project milestone subject to Section 2.4 (payment within fourteen (14) calendar days after receipt of invoice) and Section 3.3 (exclusion of engineering implementation) of the [MSA](ProjectBasedConsultingAgreement.md). Unless otherwise agreed in writing, work on each subsequent phase shall commence only after the preceding phase has been accepted and paid in full.  


## A.8 付款條件 | Payment Terms

本專案之分期請款與付款節點依本 SOW 第 A.5 條里程碑約定為準，不適用[主合約](ProjectBasedConsultingAgreement.md)第 2.3 條之預設比例；其餘付款期限、逾期利息及不得任意扣款等事項，均依[主合約](ProjectBasedConsultingAgreement.md)第二條辦理。  

The milestone invoicing and payment schedule for this Project shall be governed by Section A.5 of this SOW, superseding the default payment percentages in Section 2.3 of the [MSA](ProjectBasedConsultingAgreement.md). All other payment terms, including payment due dates, late interest, and prohibition of unauthorized deductions, shall be governed by Article 2 of the [MSA](ProjectBasedConsultingAgreement.md).

## A.9 遠端服務方式 | Remote Service Delivery

所有服務均以遠端方式執行，不包含出差、駐點或實體到場服務。

All Services shall be performed remotely. Business travel, on-site attendance, and physical presence are excluded.

## A.10 不包含之服務 | Exclusions

本專案僅提供技術策略、系統分析及架構規格文件，不包含以下項目：  

（1）程式碼撰寫、系統建置、部署與維運；  
（2）資料清洗或歷史資料遷移執行；  
（3）終端使用者操作手冊撰寫；  
（4）跨部門日常行政協調；  
（5）超出本工作說明書第 A.11 條上限之額外會議或現場駐點支援。  

This Project covers technology strategy, system analysis, and architectural specifications only, and strictly excludes:   

(1) coding, system implementation, deployment, and operations;   
(2) data cleansing or historical data migration execution;  
(3) end-user operation manuals;   
(4) routine cross-departmental administrative coordination; and   
(5) meetings exceeding the limits in Section A.11 or on-site attendance.  

## A.11 特別約定 | Special Terms

1. **會議次數與時長上限：** Phase 1 包含至多 `[2]` 場線上訪談會議，Phase 2 包含至多 `[2]` 場線上設計審查會議，每場會議上限 `[90]` 分鐘。  
2. **修訂次數上限：** 每階段交付文件包含至多 `[2]` 次原範圍內之細節修訂。  
3. **超額顧問費率：** 超出上述上限之額外會議、臨時技術諮詢或[需求變更](ChangeRequest.md)（CR），按每小時新臺幣 `[Hourly Rate]` 元整計費（每次最低以 1 小時起跳）。   


1. **Meeting Limits:** Phase 1 includes up to `[2]` online discovery sessions, and Phase 2 includes up to `[2]` online design review sessions, with each session capped at `[90]` minutes.  
2. **Revision Limits:** Deliverables in each phase include up to `[2]` rounds of minor revisions within the original scope.  
3. **Additional Consulting Rate:** Any additional meetings beyond the above allocation, ad-hoc technical advisory, or [Change Requests](ChangeRequest.md) (CR) shall be billed at NT$`[Hourly Rate]` per hour (subject to a 1-hour minimum per session).  

## A.12 雙方確認 | Acceptance and Execution

甲乙雙方確認本工作說明書內容，並同意其受[主合約](ProjectBasedConsultingAgreement.md)全部適用條款拘束。

The Parties acknowledge and agree that this SOW is subject to all applicable terms and conditions of the [MSA](ProjectBasedConsultingAgreement.md).

| **甲方 Consultant** | **乙方 Client** |
| --- | --- |
| 姓名 Name: 潘貞元 Pan, Jen-Yuan<br>簽署 Signature:<br>日期 Date: | 公司名稱 Company Name:<br>授權代表 Authorized Representative:<br>職稱 Title:<br>簽署 Signature:<br>日期 Date: |


> [!note]  
> 機密與使用限制 | Confidentiality & Restricted Use  
> 工作說明書（SOW）及其所載之定價結構、點數制度、架構方法論與分析框架，均屬顧問方之專有商業機密與智慧財產權（Proprietary & Confidential）。本文件僅供委託方評估及執行「[專案名稱]」之內部專用途徑使用；未經顧問方事前書面同意，不得向任何第三方揭露、轉發、重製或用於其他專案。  
> This Statement of Work (SOW), including its pricing structure, consulting points model, architectural methodologies, and analytical frameworks, constitutes the Consultant's proprietary and confidential information. It is provided solely for the Client's internal evaluation and execution of "[Project Name]" and may not be disclosed, distributed, reproduced, or used for any other purpose without the Consultant's prior written consent.   

---

**文件結束 | END OF AGREEMENT**

---

> [!note]  
> **AI 翻譯說明 | AI Translation Notice**  
> 本文件之英文內容係透過人工智慧（AI）協助翻譯，並依國際商務契約（如 Master Services Agreement, MSA 及 Independent Consultant Agreement）常見之契約撰寫慣例進行潤飾與調整。英文版本並非中文內容之逐字翻譯，而係在維持中文原意之前提下，兼顧國際法務及商務實務慣例所撰擬之對應版本。如中、英文版本之內容有任何歧異、牴觸或解釋不一致之情形，應以中文版本為準。   
> The English version of this document has been generated with the assistance of artificial intelligence (AI) and refined to follow drafting conventions commonly used in international commercial agreements, including Master Services Agreements (MSA) and Independent Consultant Agreements. The English text is not intended to be a literal translation of the Chinese version, but rather a professionally drafted equivalent reflecting common international legal and business practices. In the event of any inconsistency, discrepancy, or conflict between the Chinese and English versions, the Chinese version shall prevail.  

---

---

# License | 授權條款  
This work © 2026 by Jen Yuan Pan is licensed under the `Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International`.   
本契約 © 2026 作者 潘貞元（Reta Pan），採用 `Creative Commons 姓名標示－非商業性－相同方式分享 4.0 國際` 授權。   

For the complete license terms, rights and obligations, restrictions on use, and other applicable conditions, please refer to the [Full License Terms](https://github.com/retamotome/retamotome/blob/main/LICENSE.md). By using this work, you acknowledge that you have read, understood, and agree to comply with such terms.  
詳細授權內容、權利義務、使用限制及其他相關條件，請參閱《[完整授權條款](https://github.com/retamotome/retamotome/blob/main/LICENSE.md)》。您使用本契約，即表示已充分閱讀、確已知悉並同意遵守該等條款與規定，並承認其具有法律約束力。  

## Intellectual Property Notice | 智慧財產權聲明   

Except as expressly granted by the above license, all rights are reserved by the copyright holder.   
除本授權條款明確授予之權利外，其餘權利均由著作權人保留。  

This repository provides a document template only and does not transfer any trademark, patent, or other proprietary rights.  
本站僅提供文件範本，不轉讓任何商標權、專利權或其他專屬權利。   

## Legal Disclaimer | 法律免責聲明

This repository and all associated materials are provided for informational, educational, and reference purposes only.  
本站及相關文件僅供資訊交流、教育及參考用途。  

Nothing contained in this repository constitutes legal advice, legal services, or the creation of an attorney-client relationship.  
本站之任何內容均不構成法律意見、法律服務或律師與當事人關係之建立。  

The author makes no warranty or representation regarding:  
作者不保證：  

* legal validity  
* enforceability
* completeness
* regulatory compliance
* fitness for a particular purpose

包括但不限於：  

* 法律有效性
* 可執行性
* 完整性
* 法規符合性
* 特定用途適用性

Users are solely responsible for evaluating and adapting this template to their own circumstances.   
使用者應自行評估並調整本範本，以符合自身需求與適用法域。  

Users are strongly encouraged to seek professional legal advice prior to adopting this template in any commercial, employment, consulting, training, or business arrangement.  
於任何商業、顧問、教育訓練、勞務或其他法律關係中使用本範本前，建議諮詢合格律師或其他法律專業人士。  

## No Warranty | 無保證條款

THE TEMPLATE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND.  
本範本係按現狀（AS IS）提供。  

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE AUTHOR DISCLAIMS ALL WARRANTIES, WHETHER EXPRESS OR IMPLIED.  
於適用法律允許之最大範圍內，作者不提供任何明示或默示保證。  

## Limitation of Liability | 責任限制

IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES ARISING FROM THE USE OF THIS TEMPLATE.  
因使用本範本所產生之任何直接、間接、附帶、特殊、衍生或懲罰性損害，作者概不負責。  

USERS ASSUME ALL RISKS ASSOCIATED WITH THE USE OF THIS TEMPLATE.  
使用本範本之所有風險均由使用者自行承擔。  

## Author | 作者

Consultant／顧問：Pan, Jen Yuan（潘貞元）  
Email／電子郵件：reta.motome@gmail.com

## Acknowledgement | 致謝  

This project is intended to promote the sharing of practical knowledge regarding international consulting agreements, training agreements, and professional services contracts.   
本站旨在促進國際顧問合約、教育訓練合約及專業服務契約等實務知識之交流與分享。  

