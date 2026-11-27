# ☕ Coffeeshop Weekly Sales Analysis

Bir qəhvəxananın həftəlik satış datasını təmizləyib analiz etdim və sahibkara konkret, ölçülə bilən tövsiyələr hazırladım.

## Biznes sualı
1. Hansı günlər və saatlar ən çox gəlir gətirir?
2. Hansı məhsullar satışın əsasını təşkil edir?
3. Gəliri artırmaq üçün nə etmək olar?

## Əsas nəticələr
- **Həftə sonu** (2 gün) həftəlik gəlirin **40%-ni** gətirir. Həftə sonu orta çek də daha yüksəkdir (4.26 vs 3.74 AZN).
- **Latte** tək başına gəlirin **40%-ni** təşkil edir. Gəlir bir məhsuldan çox asılıdır.
- Sifarişlərin **30%-i** səhər **8:00–10:00** arasına düşür.
- İş günləri Espresso və Kruassan, həftə sonu isə Latte və desertlər daha populyardır.

## Tövsiyələr
- Səhər pikində (8:00–10:00) əlavə barista
- İş günləri üçün "Səhər kombosu" (Espresso + Kruassan)
- Həftə sonu "Latte + Cheesecake" seti
- Potensial təsir: həftəlik gəlirdə təxminən **+60 AZN**

## Nə etdim
- **Data təmizləmə:** boş dəyərlər və səhv formatlı qiymət aşkarlandı və həll edildi
- **Analiz:** günlər, məhsullar, saatlar, iş günü və həftə sonu müqayisəsi (Pandas `groupby`)
- **Vizuallaşdırma:** Matplotlib və Seaborn ilə nəticəni başlığında deyən qrafiklər

## Alətlər
Python · Pandas · Matplotlib · Seaborn · Google Colab

## Fayllar
| Fayl | Təsvir |
|---|---|
| `coffeeshop_weekly_analysis.ipynb` | Analizin tam notebook-u |
| `coffeeshop_data.csv` | 190 sifarişlik data (təlim məqsədilə yaradılıb) |

## Necə işlətmək olar
Notebook-u Google Colab və ya Jupyter-də aç, `coffeeshop_data.csv` faylını eyni qovluğa qoy və **Run all** et.

---
**Müəllif:** Famil Həmidli
