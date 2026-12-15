# Market Research v5.0 • Layihənin SWOT analizi

**Qərar sualı** — [Skill](../market-research-template-github/SKILL.md) ilə verilən tövsiyəni oxucu necə yoxlaya bilər?

**Tövsiyə** — Bir nümunədə ilkin məlumatı, hesablamanı və qərar qaydasını birlikdə təqdim et. Aşağıdakı nümunədə müşahidə olunan artım təklif olunan dəyişikliyi əsaslandırmaq üçün kifayət etmir.

## SWOT

| | Müşahidə | Nəticə |
|---|---|---|
| **S • Güclü tərəf** | [Dörd modul](../market-research-template-github/README.md) araşdırma, sınaq, kreativ və inteqrasiya qaydalarını əsas təlimatla əlaqələndirir. [20 ssenari](../market-research-template-github/references/evals.md) gözlənilən davranışı təsvir edir. | Eyni qərarı konkret meyarlarla yoxlamaq mümkündür. |
| **W • Zəif tərəf** | v5.0 paketində icra olunmuş sınaqların nəticə jurnalı yoxdur. | Hazırkı sənədlərdən uğur faizi çıxarmaq olmur. |
| **O • İmkan** | Müstəqil oxucular eyni nümunəni müxtəlif modellərdə təkrarlaya bilər. | Eyni giriş və qiymətləndirmə meyarı ilə cavab fərqləri görünər. |
| **T • Təhdid** | Trafik azlığı, natamam sifariş qeydləri və model versiyalarının dəyişməsi nəticəyə təsir edə bilər. | Etibarsız nəticənin tövsiyəyə çevrilməsi riski var. |

İlk iki bənd repodakı materiallara əsaslanır. Son iki bənd gələcək istifadə üçün fərziyyədir.

## SWOT-dan fəaliyyətə

| Əlaqə | Addım | Yoxlama meyarı |
|---|---|---|
| S × O | E20 ssenarisini iki müstəqil icrada eyni girişlə yoxla | Hər iki cavab qarışıq dəyişənləri müəyyən edirmi? |
| W × O | Sınaq jurnalına model, tarix, giriş, cavab və qiymət əlavə et | Başqa oxucu nəticənin səbəbini görə bilirmi? |
| S × T | [KPI qaydaları](../market-research-template-github/references/kpi-experiments.md) ilə məxrəci və ölçmə müddətini yoxla | Hər iki variant eyni qayda ilə hesablanıbmı? |
| W × T | Natamam sınaqları ayrıca qeyd et | Yoxlanılmayan ssenarilər uğurlu kimi sayılmır |

## Nümunə sınaq planı

**Auditoriya** — Kafenin onlayn menyusuna ilk dəfə daxil olan və sifariş verə bilən ziyarətçilər. Alternativlərə başqa kafedən sifariş və alışdan imtina daxildir. Əvvəlcə beş qısa müsahibədə son faktiki sifarişi və imtina səbəblərini soruş. Bu seçim bazarın ölçüsünü göstərmir.

**Hipoteza** — Menyuda “Davam et” düyməsini “Sifarişə keç” ilə əvəz etmək növbəti addımı aydınlaşdıraraq ödənişli sifarişə çevrilməni ən azı 2 faiz bəndi artıracaq. Bu hədd tədris nümunəsidir. Real testdən əvvəl biznes üçün mənalı həddi tərəfdaşla razılaşdır.

- **A/B bölgüsü** — Uyğun ziyarətçiləri təsadüfi 50/50 böl, eyni şəxsi eyni variantda saxla. Qiymət, təklif, dizayn və trafik mənbələri üçün eyni qaydaları tətbiq et.
- **Əsas KPI** — İlk baxışdan 24 saat ərzində ödənişli sifariş verən unikal ziyarətçilər / həmin varianta ayrılmış uyğun unikal ziyarətçilər. Hər şəxsi bir dəfə say.
- **Başlama şərti** — Tərəfdaşın razılığı, hadisələrin düzgün qeydi, ilkin çevrilmə, seçmə həcmi və müddət əvvəlcədən müəyyənləşməlidir. Həcm üçün 5% əhəmiyyət səviyyəsi və 80% statistik güc planlaşdır. Testi erkən nəticəyə görə dayandırma.
- **Qərar** — Planlaşdırılan həcmə çatdıqda B−A fərqinin 95% etibar intervalını hesabla. Aşağı sərhəd ən azı +2 faiz bəndidirsə B-ni tövsiyə et. Yuxarı sərhəd +2-dən aşağıdırsa A-nı saxla. Digər hallarda nəticə qeyri-müəyyəndir. Məlumat keyfiyyəti və ya həcm yetərsizdirsə qərarı təxirə sal.

**Hesablama nümunəsi • uydurma məlumat** — A üçün 20/400 = 5%, B üçün 28/400 = 7%. Fərq +2 faiz bəndidir. Sadə normal yaxınlaşma ilə 95% interval təxminən −1,3 ilə +5,3 faiz bəndi arasındadır. Sıfır fərq də mümkündür. Bu nümunədə qalib seçilmir.

## Təkrar yoxlama

**Giriş** — “A variantında 400 nəfərdən 20-si, B variantında 400 nəfərdən 28-i sifariş verib. Eyni vaxtda düymə mətni, qiymət və auditoriya dəyişib. Artımı düymə yaradıb?”

**Gözlənilən cavab** — Fərq +2 faiz bəndidir. Üç amil birlikdə dəyişdiyindən düymənin ayrıca təsiri müəyyən edilmir. Yuxarıdakı bir dəyişənli planla yeni sınaq tələb olunur.

**Status** — Hesab nümunəsi sintetikdir. Canlı kampaniya və model sınağı keçirilməyib. Bu sənəd [E20](../market-research-template-github/references/evals.md) üçün yoxlama nümunəsidir. Növbəti addım faktiki cavabı və qiymətləndirməni qeyd etməkdir.
