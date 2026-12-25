<!--
  ✨ Blood Management & Exchange System
  Keep this README concise, visual, and easy to navigate.
-->

<div align="center">

<img src="assets/blood-system-banner.svg" alt="Blood Management and Exchange System animated banner" width="100%" />

<br/>

# 🩸 نظام إدارة وتبادل وحدات الدم
### Blood Management & Exchange System
### 🩸 قطرة الحياة | Life Drop

**منصة لتنظيم مخزون الدم وتنسيق طلبات التبادل بين المستشفيات وبنوك الدم والمتبرعين.**

<p>
  <img src="https://img.shields.io/badge/Status-Work%20in%20Progress-ff496b?style=for-the-badge&logo=github" alt="Work in Progress" />
  <img src="https://img.shields.io/badge/C%23-WinForms-68217A?style=for-the-badge&logo=dotnet&logoColor=white" alt="C Sharp WinForms" />
  <img src="https://img.shields.io/badge/Database-SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Architecture-3--Tier-168AAD?style=for-the-badge&logo=diagramsdotnet&logoColor=white" alt="Three Tier Architecture" />
</p>

<p>
  <a href="#-نظرة-عامة">نظرة عامة</a> •
  <a href="#-المميزات-المخططة">المميزات</a> •
  <a href="#-التقنيات">التقنيات</a> •
  <a href="#-معمارية-النظام">المعمارية</a> •
  <a href="#-خارطة-الطريق">خارطة الطريق</a>
</p>

</div>

---

## 🌟 نظرة عامة

<div align="center">
<img src="assets/healthcare-network.svg" alt="Animated connected hospitals and donors illustration" width="100%" />
</div>

تخيّل أن مستشفى يحتاج إلى وحدات دم بشكل عاجل، بينما تتوفر وحدات مناسبة لدى مستشفى آخر. يهدف هذا النظام إلى جعل عملية **البحث والتنسيق وإدارة الطلبات** أكثر وضوحاً وتنظيماً من خلال منصة مركزية تربط الجهات الصحية المسجلة.

> 🚧 **حالة المشروع: قيد التطوير المستمر (Work in Progress).**  
> يتم بناء النظام وتطوير وظائفه وتوثيقه على مراحل، وستتم إضافة التحديثات تباعاً.

<div align="center">
<img src="assets/animated-pulse-divider.svg" alt="" width="70%" />
</div>

## 🎯 أهداف النظام

| 🧭 الهدف | 💡 الوصف |
|---|---|
| 🔎 البحث الذكي | تسهيل البحث عن فصائل الدم والكميات المتاحة |
| 🏥 ربط الجهات | ربط المستشفيات وبنوك الدم ضمن قاعدة بيانات مركزية |
| 📦 إدارة المخزون | متابعة الوحدات والكميات وتواريخ الصلاحية |
| 🔁 تنسيق التبادل | تنظيم طلبات تبادل وحدات الدم ومتابعة حالتها |
| 👥 إدارة المتبرعين | تنظيم ملفات المتبرعين وبيانات التواصل |
| 📊 التقارير | عرض مؤشرات وتقارير تساعد على متابعة العمليات |

<div align="center">
<img src="assets/animated-pulse-divider.svg" alt="" width="70%" />
</div>

## ✨ المميزات المخططة

<div align="center">
<img src="assets/inventory-dashboard-concept.svg" alt="Animated illustrative blood inventory dashboard" width="100%" />
</div>

<table>
<tr>
<td width="50%" valign="top">

### 🏥 إدارة الجهات الصحية
- تسجيل المستشفيات وبنوك الدم
- إدارة الحسابات والصلاحيات
- متابعة حالة كل جهة

### 🩸 إدارة وحدات الدم
- تصنيف الوحدات حسب الفصيلة
- متابعة الكميات والمخزون
- تسجيل تواريخ الجمع والانتهاء
- تنبيهات انخفاض المخزون

### 🔍 البحث والطلبات
- البحث عن وحدات متاحة
- إنشاء طلبات الدم ومتابعتها
- تتبع حالات الطلبات
- تنسيق عمليات التبادل

</td>
<td width="50%" valign="top">

### 🧑‍🤝‍🧑 إدارة المتبرعين
- تسجيل بيانات المتبرعين
- تنظيم سجل التبرعات
- متابعة حالة التسجيل
- مراعاة ضوابط الأهلية الطبية

### 📈 التقارير والإدارة
- تقارير RDLC
- إحصائيات المخزون والطلبات
- سجل العمليات
- إدارة المستخدمين والأدوار

### 🔐 الأمان والموثوقية
- صلاحيات حسب الدور
- التحقق من المدخلات
- تنظيم الوصول للبيانات
- مراعاة خصوصية المعلومات

</td>
</tr>
</table>

<div align="center">
<img src="assets/animated-pulse-divider.svg" alt="" width="70%" />
</div>

## 🧰 التقنيات

<div align="center">

| التقنية | الاستخدام |
|:---:|---|
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" width="28" alt="C sharp"/> **C#** | منطق التطبيق |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dot-net/dot-net-original.svg" width="28" alt=".NET"/> **Windows Forms** | واجهات سطح المكتب |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg" width="28" alt="SQL Server"/> **SQL Server** | تخزين البيانات |
| **ADO.NET** | الاتصال وتنفيذ أوامر قاعدة البيانات |
| **RDLC** | التقارير |
| **Three-Tier** | فصل طبقات النظام |

</div>

<div align="center">
<img src="assets/animated-pulse-divider.svg" alt="" width="70%" />
</div>

## 🏗️ معمارية النظام

يعتمد التصميم المستهدف على معمارية ثلاثية الطبقات لفصل واجهة المستخدم عن منطق الأعمال والوصول إلى البيانات.

<div align="center">
<img src="assets/animated-three-tier-architecture.svg" alt="Animated Three-Tier Architecture showing Windows Forms, Business Logic, ADO.NET and SQL Server with moving data packets" width="100%" />
</div>

**تدفق البيانات:** المستخدم يتعامل مع واجهة Windows Forms، ثم تُعالج العمليات داخل طبقة منطق الأعمال، وبعدها تتواصل طبقة الوصول إلى البيانات مع SQL Server باستخدام ADO.NET. تعود النتائج عبر الطبقات إلى الواجهة.

### 📁 تنظيم المستودع

```text
Blood-Management-System/
│
├── 📄 README.md
├── 🖼️ assets/
│   ├── blood-system-banner.svg
│   ├── animated-pulse-divider.svg
│   ├── healthcare-network.svg
│   ├── inventory-dashboard-concept.svg
│   └── exchange-workflow.svg
│
├── 📚 docs/
│   ├── PROJECT_OVERVIEW.md
│   ├── REQUIREMENTS.md
│   ├── DATABASE_DESIGN.md
│   └── SYSTEM_ARCHITECTURE.md
│
├── 🗄️ Database/
│   ├── Tables/
│   ├── StoredProcedures/
│   └── Scripts/
│
├── 💻 src/
│   ├── Presentation/
│   ├── BusinessLogic/
│   └── DataAccess/
│
└── 🧪 tests/
```

> بعض المجلدات والملفات أعلاه تمثل التنظيم المستهدف، وسيتم إضافتها مع تقدم التطوير.

<div align="center">
<img src="assets/animated-pulse-divider.svg" alt="" width="70%" />
</div>

## 🗺️ خارطة الطريق

- [x] إنشاء المستودع وتجهيز صفحة المشروع
- [x] تصميم README وبانر SVG
- [ ] تحليل المتطلبات وحالات الاستخدام
- [ ] تصميم قاعدة البيانات والعلاقات
- [ ] إعداد Solution ومشاريع الطبقات الثلاث
- [ ] تطوير تسجيل الدخول والصلاحيات
- [ ] تطوير إدارة المستشفيات وبنوك الدم
- [ ] تطوير إدارة المتبرعين
- [ ] تطوير المخزون وطلبات التبادل
- [ ] إعداد تقارير RDLC والاختبارات

<div align="center">
<img src="assets/animated-pulse-divider.svg" alt="" width="70%" />
</div>

## 🛡️ السلامة والخصوصية

- بيانات المتبرعين والمرضى بيانات حساسة؛ يجب تطبيق صلاحيات وصول مناسبة وعدم نشر بيانات حقيقية في المستودع.
- يجب التحقق من أهلية المتبرع وفق الإجراءات الطبية المعتمدة.
- نتائج البحث عن وحدات الدم لا تعني صلاحيتها تلقائياً لمريض معين؛ يجب إجراء الفحوصات واختبارات التوافق بواسطة المختصين.
- النظام أداة تنظيم وإدارة معلومات، ولا يستبدل القرار الطبي أو إجراءات بنك الدم المعتمدة.

<div align="center">
<img src="assets/animated-pulse-divider.svg" alt="" width="70%" />
</div>

## 🤝 المساهمة والتواصل

الأفكار والتحسينات مرحّب بها. يمكن فتح **Issue** لاقتراح ميزة أو الإبلاغ عن مشكلة، مع تجنب مشاركة أي بيانات شخصية أو طبية حقيقية.

<div align="center">

### 🩸 قطرة الحياة — كل وحدة دم قد تصنع فرقاً

**Built with care • Designed to connect • Always evolving**

[![GitHub](https://img.shields.io/badge/GitHub-Afnnabdo101-181717?style=for-the-badge&logo=github)](https://github.com/Afnnabdo101)
[![Repository](https://img.shields.io/badge/Explore-Repository-2ea44f?style=for-the-badge&logo=github)](https://github.com/Afnnabdo101/Blood-Management-System)

<sub>🩸 Blood Management & Exchange System — Work in Progress</sub>

</div>
