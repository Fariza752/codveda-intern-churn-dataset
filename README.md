# Telekom Müştəri Churn (İtirilməsi) Proqnozu

## 📌 Data haqqında

**Mənbə:** [Telecom Churn Dataset — Kaggle](https://www.kaggle.com/datasets/mnassrib/telecom-churn-datasets) *(linkə klik et, birbaşa Kaggle səhifəsi açılır)*

Fayllar: `churn-bigml-80.csv` (2666 sətir) + `churn-bigml-20.csv` (667 sətir) — birləşdirilib, cəmi **3333 müştəri, 20 dəyişən**.

Data Orange Telecom şirkətinin təmizlənmiş müştəri fəaliyyət (activity) məlumatlarıdır. Hər sətir bir müştəridir və göstərir ki, həmin müştəri xidmətdən imtina edib (**churn**) yoxsa yox.

**Əsas dəyişənlər:**
- Coğrafi/hesab məlumatları: `State`, `Account length`, `Area code`
- Plan məlumatları: `International plan`, `Voice mail plan`, `Number vmail messages`
- İstifadə göstəriciləri: gündüz/axşam/gecə/beynəlxalq dəqiqə, zəng sayı, ödəniş
- `Customer service calls` — müştərinin dəstək xəttinə neçə dəfə zəng etdiyi
- **Hədəf dəyişən:** `Churn` (True/False)

## 🎯 Niyə bu analiz aparılır?

Telekom sektorunda yeni müştəri cəlb etmək, mövcud müştərini saxlamaqdan **5-7 dəfə** baha başa gəlir. Şirkətin məqsədi — **hansı müştərinin yaxın vaxtda gedəcəyini əvvəlcədən bilmək** və həmin müştərilərə hədəflənmiş təklif etməkdir.

**Data-dan nə istəyirik:**
1. Churn-a səbəb olan davranış nümunələrini tapmaq
2. Churn-u yüksək dəqiqliklə proqnozlaşdıran model qurmaq
3. Nəticələri biznesə tətbiq oluna bilən tövsiyələrə çevirmək

---

## 🔍 Kəşfiyyat Analizi (EDA)

**Churn balansı (pie chart)** — Nə göstərir: qalan/gedən müştərilərin nisbəti.
**Nəticə:** 2850 müştəri qalıb (85.5%), 483 müştəri gedib (14.5%). Data **balanssızdır** — bu, model seçimində və qiymətləndirmə metrikalarında nəzərə alındı.

**Ştat üzrə churn faizi (bar chart)** — Nə göstərir: hər ştatda churn faizinin orta xəttlə müqayisəsi.
**Nəticə:** CA və NJ ən yüksək churn-a malikdir (~26%), HI və AK ən aşağı (~5-6%). Chi-square testi p-value = 0.0023 göstərdi ki, əlaqə statistik əhəmiyyətlidir, amma bəzi ştatlarda müştəri sayı az olduğu üçün fərqlər qismən nümunə ölçüsündən qaynaqlana bilər.

**Korrelyasiya matrisi (heatmap)** — Nə göstərir: bütün numerik sütunlar arasında xətti əlaqə gücü.
**Nəticə:** `Total day/eve/night/intl minutes` sütunları öz `charge` (ödəniş) qarşılıqları ilə demək olar 1.0 korrelyasiyaya malikdir — çünki ödəniş birbaşa dəqiqədən hesablanır. Bu **multikollinearlıq** növbəti addımda təmizlənməli idi.

**International Plan vs Churn (countplot)** — Nə göstərir: planı olan/olmayan müştərilər arasında churn müqayisəsi.
**Nəticə:** International plan-ı olan müştərilərdə churn faizi kəskin şəkildə yüksəkdir — ən güclü churn indikatorlarından biri.

**Voice Mail Plan vs Churn (countplot)** — Nə göstərir: voicemail planının churn-a təsiri.
**Nəticə:** Voice mail planı olan müştərilərdə churn nisbətən azdır — bu xidmətdən istifadə müştəri loyallığı ilə yüngül əlaqəlidir.

**Customer Service Calls vs Churn (countplot)** — Nə göstərir: dəstək xəttinə zəng sayının churn-a təsiri.
**Nəticə:** Dəstək xəttinə 3-4 dəfədən çox zəng edən müştərilərdə churn ehtimalı kəskin artır — məmnuniyyətsizliyin ən aydın erkən siqnalıdır.

**Account Length vs Churn (boxplot)** — Nə göstərir: hesab yaşının churn ilə əlaqəsi.
**Nəticə:** İki qrupun (churn/no-churn) paylanması demək olar üst-üstə düşür — vizual olaraq əlaqə yoxdur. Ona görə bu sütun sonrakı mərhələdə modeldən çıxarıldı.

---

## 🧹 Data Cleaning (Təmizləmə)

- `df.isnull().sum()` — **heç bir boş (null) dəyər tapılmadı**, data strukturca təmiz idi
- `Area code` sütunu silindi — yalnız 3 unikal dəyər var idi və churn-la məntiqi əlaqəsi yox idi
- **Multikollinear `charge` sütunları silindi** (`Total day/eve/night/intl charge`) — EDA-dakı heatmap-də aşkarlanan 1.0-a yaxın korrelyasiyaya görə → 20 → 15 sütun
- **`Account length` silindi** — EDA-dakı boxplot-da churn ilə vizual əlaqə tapılmadığı üçün → 15 → 14 sütun

**Outlier-lərin təmizlənməsi (IQR metodu, boxplot-lar əvvəl/sonra)** — Nə göstərir: hər sütunun kənar dəyərlərinin clip-dən əvvəl və sonra vəziyyəti.
**Nəticə:** Hər sütun üçün Q1-1.5×IQR və Q3+1.5×IQR sərhədlərindən kənar dəyərlər silinmədi, sərhədə "clip" edildi (qısaldıldı). `Customer service calls` bu prosesdən **istisna edildi**, çünki yüksək dəyərlər elə churn siqnalının özüdür — onları kəssəydik, vacib məlumat itərdi.

---

## ⚙️ Feature Engineering (Encoding və hazırlıq)

- `International plan`, `Voice mail plan` → Yes/No-dan **1/0**-a çevrildi (binary encoding)
- `State` → **frequency encoding** (hər ştatın datada rast gəlmə tezliyi ilə əvəz olundu — 51 unikal dəyər olduğu üçün one-hot encoding ölçünü lazımsız artırardı)
- `Churn` → bool-dan **0/1** int tipinə çevrildi (hədəf dəyişən model üçün hazırlandı)
- **Train/test bölgüsü:** 80/20, `stratify=y` ilə (balanssız data üçün mütləqdir ki, hər iki dəstdə churn nisbəti eyni qalsın)
- **StandardScaler:** yalnız Logistic Regression üçün tətbiq edildi (məsafə əsaslı model olduğu üçün scaling lazımdır; Random Forest və XGBoost ağac-əsaslı olduğundan scaling-ə ehtiyac yoxdur)

---

## 🤖 Modellər və nəticələr

Balanssız data (14.5% churn) olduğu üçün hər üç modeldə `class_weight='balanced'` və ya `scale_pos_weight` istifadə olundu.

| Model | Accuracy | Precision (Churn=1) | Recall (Churn=1) | F1-score (Churn=1) |
|---|---|---|---|---|
| Logistic Regression | 0.769 | 0.362 | **0.773** | 0.493 |
| Random Forest (tuned) | 0.942 | 0.882 | 0.691 | 0.775 |
| **XGBoost** | **0.957** | **0.925** | 0.763 | **0.836** |

**Model müqayisəsi (bar chart)** — Nə göstərir: üç modelin Accuracy/Precision/Recall/F1 üzrə yanaşı müqayisəsi.
**Nəticə:** XGBoost bütün metriklərdə (Accuracy istisna olmaqla demək olar hamısında) liderdir.

**Confusion Matrix — Logistic Regression** — Nə göstərir: proqnoz vs həqiqi nəticələrin sayı.
**Nəticə:** Model çoxlu sayda "false positive" verir (real qalan müştəriləri "gedəcək" kimi işarələyir) — bu da aşağı Precision-un səbəbidir.

**ROC Curve müqayisəsi** — Nə göstərir: hər modelin True Positive Rate / False Positive Rate əyrisi və AUC dəyəri.
**Nəticə:** XGBoost bütün threshold-larda ən yüksək AUC-a malikdir, yəni istənilən qərar həddində digər iki modeldən üstündür.

### Nəyə görə XGBoost seçildi?
- Ən yüksək F1-score (0.836) — Precision və Recall arasında ən yaxşı balans
- Precision 0.925 — model "churn" dediyi zaman 92.5% halda haqlıdır (yalançı həyəcan az)
- Recall 0.763 — gedəcək müştərilərin 76.3%-ni tuta bilir
- ROC-AUC əyrisində bütün threshold-larda liderdir

**Logistic Regression seçilmədi:** Recall yüksək (0.773) amma Precision çox aşağı (0.362) — çoxlu yalançı həyəcan verir, bu boş yerə retention xərci deməkdir.
**Random Forest seçilmədi:** XGBoost-a yaxın olsa da bütün metriklərdə az fərqlə geridə qaldı.

**Feature Importance (XGBoost, horizontal bar chart)** — Nə göstərir: modelin qərar verərkən hansı dəyişənlərə daha çox əhəmiyyət verdiyi.
**Nəticə:** Ən çox təsir edən dəyişənlər: `International plan`, `Customer service calls`, `Total day minutes` — bu, EDA mərhələsindəki müşahidələri tam təsdiqlədi.

---

## 💡 Business Insight-lar

1. **International plan olan müştərilər prioritet risk qrupudur** — planın şərtləri nəzərdən keçirilməli, ya da xüsusi loyallıq təklifləri verilməlidir.
2. **3+ dəfə dəstək xəttinə zəng = erkən xəbərdarlıq siqnalı.** Bu müştərilər avtomatik risk siyahısına düşməli və proaktiv əlaqə saxlanılmalıdır.
3. **Gündüz dəqiqələri yüksək olan müştərilər** daha çox churn edir — qiymətə həssas qrup, fərqli tarif planları təklif oluna bilər.
4. XGBoost-un yüksək Precision-u sayəsində retention komandası resurslarını daha effektiv, doğru müştərilərə yönəldə bilər — boş yerə endirim xərcinə getmir.

## 🛠️ Texnologiyalar
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy (chi-square test), Scikit-learn, XGBoost

## 📁 Fayllar
- `Churn.ipynb` — bütün analiz, vizuallaşdırma və model kodları
