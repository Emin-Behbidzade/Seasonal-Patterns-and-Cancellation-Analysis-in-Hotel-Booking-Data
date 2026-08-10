# Seasonal-Patterns-and-Cancellation-Analysis-in-Hotel-Booking-Data


## Metodologiya

- Dataset 119.390 sətir, 32 sütundan ibarətdir.
- Missing value-lar: `children` (4), `country` (488), `agent` (16.340), `company` (112.593).
- Doldurma: `country` → "Unknown", `agent`/`company` → 0 (0 = rezervasiyaya bağlı agent/şirkət yoxdur), `children` → 0.
- `arrival_date_year`, `arrival_date_month`, `arrival_date_day_of_month` sütunları birləşdirilərək tam `arrival_date` datetime sütunu yaradıldı.
- Pivot cədvəl: sətirlər `arrival_date_month`, sütunlar `hotel`, dəyər — rezervasiya sayı.
- Hər hotel üçün aylıq iptal nisbəti (`is_canceled` ortalaması) hesablandı.
- İptal edilmiş və edilməmiş rezervasiyalar üçün ortalama `lead_time` müqayisə edildi.
- Top-10 ölkə (`country`) bookinq sayına görə seçildi və hər biri üçün iptal nisbəti hesablandı.
- `market_segment` üzrə rezervasiya sayı və iptal nisbəti aqreqasiya edildi.

## Əsas Tapıntılar

- **Ümumi iptal nisbəti:** City Hotel **41.7%**, Resort Hotel **27.8%** — City Hotel demək olar ilin bütün aylarında daha yüksək iptal nisbətinə malikdir, bu mövsümi deyil, strukturaldır.
- **Ən yüksək tələbat ayı: Avqust** (~13.877 rezervasiya, hər iki hotel birlikdə), **ən aşağı: Yanvar** (~5.929 rezervasiya).
- Pivot cədvəl göstərir ki, City Hotel demək olar bütün aylarda Resort Hotel-i rezervasiya sayına görə üstələyir, amma hər ikisi eyni mövsümi formaya malikdir (yay ayları pik, qış aylarında düşüş).
- **Lead time fərqi:** iptal edilən rezervasiyaların ortalama gözləmə müddəti **~145 gün**, iptal edilməyənlərin isə **~80 gün** — lead time uzandıqca iptal nisbəti də artır — bu, aydın bir korrelyasiyadır (səbəb-nəticə əlaqəsi bu analizdən çıxarılmır). Lead time bucket-lərinə görə: 0–7 gün → ~9.6% iptal, 365+ gün → ~67.7% iptal.
- **Top-10 ölkə:** Portuqaliya (PRT) ən çox rezervasiya edən ölkədir (48.590 rezervasiya) — növbəti ölkədən (GBR, 12.129) 4 dəfədən çox öndə. Maraqlıdır ki, PRT həm də ən yüksək iptal nisbətinə malikdir (~56.6%), İngiltərə (~20.2%), Fransa (~18.6%) və Almaniya (~16.7%) ilə müqayisədə xeyli yüksəkdir.
- **Market segment:** "Online TA" ən böyük seqmentdir (~47.3% bütün rezervasiyaların), sonra "Offline TA/TO" (~20.3%) və "Groups" (~16.6%). Amma "Groups" seqmenti ən yüksək iptal nisbətinə malikdir (~61.1%), "Complementary" isə ən aşağı (~13.1%, lakin çox kiçik həcmdə). Real həcmi olan seqmentlər arasında "Direct" (~15.3%) və "Corporate" (~18.7%) ən etibarlı kanallardır.
- **ADR (bonus):** Resort Hotel-in ortalama günlük qiyməti yayda (Avqust ~187) qışdakı (Yanvar ~49) ilə müqayisədə demək olar 3-4 dəfə artır və hətta yayın zirvəsində City Hotel-i keçir. City Hotel-in ADR-i isə daha sabit, yalnız orta səviyyəli yay yüksəlişi göstərir.

## Biznes Tövsiyələri (Revenue Management üçün)

1. **City Hotel üçün ayrıca overbooking strategiyası tələb olunur.** İptal nisbəti bütün il boyu Resort Hotel-dən yüksək olduğu üçün, hər iki hoteldə eyni siyasəti tətbiq etmək əvəzinə, City Hotel-ə xüsusi (daha yüksək) overbooking buferi tətbiq edilməlidir.

2. **Lead time-a görə risk-based təsdiqləmə sistemi qurulmalıdır.** 90 gündən çox əvvəldən edilən rezervasiyalar iptal riskinin xeyli yüksək olduğu qrupdur (44%+ iptal nisbəti).  Bu qrupa proaktiv təsdiq xatırlatmaları göndərilməli və ya daha çevik, lakin izlənilə bilən qiymət planları tətbiq edilməlidir.

3. **Distribution kanalına görə marketinq büdcəsi yenidən qurulmalıdır.** Direct və Corporate rezervasiyalar TA kanallarına nisbətən təxminən yarı iptal nisbətinə malikdir (~15-19% vs ~34-37%). OTA-lar həcm gətirsə də, birbaşa rezervasiya kanallarına investisiya (loyallıq proqramları, birbaşa endirimlər) iptaldan itirilən gəliri azaldacaq.

4. **Resort Hotel-in yay qiymət gücündən daha çox faydalanmaq olar.** ADR qışdan yaya demək olar 3-4 dəfə artır və yayın zirvəsində City Hotel-i belə keçir, bu da güclü tələb elastikliyini göstərir. Yay aylarında daha yüksək qiymət və ya minimum qalma müddəti tələbləri sınaqdan keçirilə bilər, çünki tələb artıq kompakt və proqnozlaşdırıla bilən formadadır.
