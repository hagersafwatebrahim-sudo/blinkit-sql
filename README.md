@꧁꧂# مشروع تحليل بيانات Blinkit (Blinkit Data Analysis)

يحتوي هذا المشروع على مجموعة من استعلامات SQL (SQL Queries) المصممة لتنظيف وتحليل بيانات المبيعات الخاصة بـ Blinkit. يهدف المشروع إلى استخراج مؤشرات الأداء الرئيسية (KPIs) وتقديم رؤى تفصيلية حول المبيعات بناءً على نوع المنتجات، محتوى الدهون، حجم الفروع، ومواقعها الجغرافية.

---

## 📌 محتويات المشروع

1. [تنظيف البيانات (Data Cleaning)](#1-تنظيف-البيانات-data-cleaning)
2. [مؤشرات الأداء الرئيسية (KPIs)](#2-مؤشرات-الأداء-الرئيسية-kpis)
3. [التحليلات التفصيلية (Detailed Analysis)](#3-التحليلات-التفصيلية-detailed-analysis)

---

## 🛠️ 1. تنظيف البيانات (Data Cleaning)

لتجنب المشاكل في التقارير والتجميع والتصفية الناتجة عن وجود عدة تسميات لنفس الفئة، تم توحيد قيم حقل Item_Fat_Content (مثل تحويل 'LF' و 'low fat' إلى 'Low Fat'):

`sql
UPDATE blinkit_data
SET Item_Fat_Content = 
    CASE 
        WHEN Item_Fat_Content IN ('LF', 'low fat') THEN 'Low Fat'
        WHEN Item_Fat_Content = 'reg' THEN 'Regular'
        ELSE Item_Fat_Content
    END;
