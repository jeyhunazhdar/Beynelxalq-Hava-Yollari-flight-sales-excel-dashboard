# Beynəlxalq Hava Yolları — Uçuş və Satış Analitikası (Excel Dashboard)
İnteraktiv **Microsoft Excel** dashboard layihəsi uçuş və bilet satışları üzrə əsas maliyyə və əməliyyat göstəricilərini izləmək üçün hazırlanıb.
## Əsas Göstəricilər (KPI Kartları)
* **Ümumi Gəlir (`AZN` / `₼`)** — seçilmiş filtr üzrə ümumi satış məbləği
* **Toplam Bilet Sayı** — satılan biletlərin ümumi sayı
* **Orta Bilet Qiyməti** — ortalama bilet dəyəri
* **Orta Baqaj Çəkisi (`kq`)** — sərnişin baqajının orta çəkisi
## Vizualizasiyalar və İnteraktivlik
* **İstiqamətlər üzrə Satış** — əsas uçuş istiqamətlərinin gəlir müqayisəsi
* **Bilet Sinifləri** — siniflər üzrə paylanma (`Biznes`, `Ekonom`, `Komfort`)
* **Ödəmə Üsulları** — ödəniş kanalları üzrə bölgü
* **Aylar üzrə Gəlir** — aylıq gəlir dinamikası
* **Slicer-lər və Report Connections** — filtrlər vasitəsilə KPI kartlarının və PivotChart-ların sinxron yenilənməsi
## Dashboard Görüntüsü
![AZAL Excel Dashboard](https://raw.githubusercontent.com/jeyhunazhdar/Beynelxalq-Hava-Yollari-flight-sales-excel-dashboard/main/Beyn%C9%99lxalq%20Hava%20Yollar%C4%B1-%20U%C3%A7u%C5%9F%20v%C9%99%20sat%C4%B1%C5%9F%20analitikas%C4%B1.png)
## Fayl Strukturu
* `DASHBOARD` — əsas vizuallar, KPI kartları və Slicer-lər
* `Sheet1` / `Sheet3` — KPI və qrafiklər üçün PivotTable hesablamaları
* `Beynəlxal Hava Yolları_Melumatlari` — əsas uçuş və satış məlumat bazası
