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
Beynəlxalq Hava Yolları- Uçuş və satış analitikası.png
## Fayl Strukturu
* `DASHBOARD` — əsas vizuallar, KPI kartları və Slicer-lər
* `Sheet1` / `Sheet3` — KPI və qrafiklər üçün PivotTable hesablamaları
* `AZAL_Ucus_Melumatlari` — əsas uçuş və satış məlumat bazası
