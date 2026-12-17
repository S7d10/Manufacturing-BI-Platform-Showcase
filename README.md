# Manufacturing & Sales BI Platform
### منصة ذكاء الأعمال للتصنيع والمبيعات

> 🔒 **The source code is private.** This page is a showcase only. For a live demo or business inquiries, contact me at **s7.bayoud@gmail.com**.
>
> 🔒 **الكود المصدري خاص.** هذه الصفحة للعرض فقط. للعرض المباشر أو الاستفسارات التجارية تواصل معي على **s7.bayoud@gmail.com**.

![Platform overview](screenshots/cover.png)

---

## 📌 Overview | نظرة عامة

**EN:** An end-to-end Business Intelligence system that connects ERP data (Microsoft Dynamics AX 2009 structure) to a bilingual web dashboard and Power BI reports — all in **one connected project**. When data changes in the source system, every dashboard updates automatically.

**AR:** نظام ذكاء أعمال متكامل يربط بيانات نظام ERP (بهيكلة Microsoft Dynamics AX 2009) بموقع ويب ثنائي اللغة وتقارير Power BI في **مشروع واحد مترابط**. عند تغيّر البيانات في النظام المصدر، تتحدث جميع اللوحات تلقائياً.

---

## 🏭 Department Dashboards | لوحات الإدارات

| Dashboard | لوحة | What it shows |
|---|---|---|
| Production | الإنتاج | Output, trends and performance by period |
| Purchasing | المشتريات | Purchase orders, suppliers and spending |
| Planning | التخطيط | Plans vs. actual |
| Warehouses | المستودعات | Stock levels and inventory movement |
| Sales | المبيعات | Sales performance, top products and customers, AI insights |

---

## 📸 Screenshots | صور من المشروع

**Web dashboard | الموقع**
![Website](screenshots/website.png)

**Production | الإنتاج**
![Production](screenshots/production.png)

**Purchasing | المشتريات**
![Purchasing](screenshots/purchasing.png)

**Planning | التخطيط**
![Planning](screenshots/planning.png)

**Warehouses | المستودعات**
![Warehouses](screenshots/warehouses.png)

> All data shown is fictional sample data. | جميع البيانات المعروضة تجريبية.

---

## ⚙️ How It Works | آلية العمل

```
ERP Database (Dynamics AX 2009 structure)
        │
        ▼
Python Analysis Engine  ──►  Project Database (SQL)
                                   │
                    ┌──────────────┴──────────────┐
                    ▼                             ▼
          Bilingual Web Dashboard          Power BI Reports
```

- **Auto-sync:** checks for changes every 5 minutes and refreshes only when data changes.
- **One connection point:** the company database is configured once, then the website and Power BI share it.
- **AI layer:** Python analyses that produce insights tables used in the dashboards.

- **مزامنة تلقائية:** فحص كل 5 دقائق وتحديث فقط عند تغيّر البيانات.
- **نقطة ربط واحدة:** يُضاف خادم قاعدة بيانات الشركة مرة واحدة فقط ويستخدمه الموقع وPower BI معاً.
- **طبقة ذكاء اصطناعي:** تحليلات بلغة Python تُنتج جداول رؤى تُعرض في اللوحات.

---

## 🛠️ Tech Stack | التقنيات

`Python` · `Pandas` · `SQL` · `Power BI (DAX, Drillthrough)` · `Microsoft Dynamics AX 2009 (data structure)` · `HTML / CSS / JavaScript`

---

## 👤 Author | المطوّر

**Saad Muflih Alqahtani** — Computer Science graduate, King Khalid University
📧 s7.bayoud@gmail.com · 🔗 [LinkedIn](https://linkedin.com/in/saad-muflih) · 💻 [GitHub](https://github.com/S7d10)

© 2026 Saad Muflih Alqahtani. All rights reserved. | جميع الحقوق محفوظة.
