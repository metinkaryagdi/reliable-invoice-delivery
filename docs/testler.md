# Testler

| Ne | Komut |
|---|---|
| Unit ve entegrasyon testleri | `dotnet test erp-simulator`, `dotnet test invoice-service/InvoiceService.slnx` (entegrasyon testleri için Docker gerekir), `npm test --prefix operations-ui` |
| Yük testi | `docker compose run --rm k6` ([aşağıda](#yük-testi)) |
| Kaos otomasyonu | `.\chaos\kaos.ps1` ([aşağıda](#kaos-otomasyonu)) |
| ERP Simulator | [`manual-tests/gun1/`](../manual-tests/gun1/README.md) |
| Gün 3 kontrol listesi | [`manual-tests/gun3/`](../manual-tests/gun3/README.md) |
| Gün 4 kontrol listesi, adım ve ek testleri | [`manual-tests/gun4/`](../manual-tests/gun4/) |
| Gün 5 kontrol listesi (2-9. maddeler; 1. madde Gün 3 ve Gün 4 listeleridir), adım ve ek test | [`manual-tests/gun5/`](../manual-tests/gun5/) |
| Gün 6 kontrol listesi | [`manual-tests/gun6/`](../manual-tests/gun6/README.md) |
| Gün 7 kontrol listesi (script'li maddeler) ve ekrandan yapılan maddelerin adımları | [`manual-tests/gun7/`](../manual-tests/gun7/README.md) |
| Gün 8 kontrol listesi | [`manual-tests/gun8/`](../manual-tests/gun8/) |
| Gün 9 kontrol listesi | [`manual-tests/gun9/`](../manual-tests/gun9/) |
| Gün 10 ölçümleri (yük testi önce/sonra, iki kopya) | [`manual-tests/gun10/`](../manual-tests/gun10/) |
| Gün 11 kontrol listesi (pano, alarmlar, metrikler) | [`manual-tests/gun11/`](../manual-tests/gun11/README.md) |
| Gün 12 kontrol listesi (pano ve alarmlar, Jaeger'daki izler, log satırlarında trace_id) ve izlemenin maliyeti | [`manual-tests/gun12/`](../manual-tests/gun12/) |
| Gün 13 kontrol listesi (yük altında örnekleme ve Collector belleği, boşta worker izleri, uzun süren faturanın izi, mutabakat ve yeniden gönderim izde, repeat_interval) | [`manual-tests/gun13/`](../manual-tests/gun13/) |
| Gün 14 kontrol listesi (Collector'ın bellek sınırı; 10 dakikalık yük testinde Collector belleği, reddedilen span'ler, zaman içinde saklanan sorunsuz oranı, sorunlu faturaların izleri) | [`manual-tests/gun14/`](../manual-tests/gun14/) |
| Gün 15 kontrol listesi (10 dakikalık yük testinde saklanan sorunsuz oranı, sorunlu ve oluşturma izleri, Collector belleği; boşta bekleyen trace; kuyrukta 30 dakikadan uzun beklemiş faturanın izi; bellek sınırı denemesi) | [`manual-tests/gun15/`](../manual-tests/gun15/) |
| Gün 16 kontrol listesi (bellek sınırı denemesinde metriklerin sürekliliği ve alarmlar; 2 dakikalık karar süresiyle 10 dakikalık yük testi ve metrik Collector'ının maliyeti; servis ve veritabanı durdurma; alarm geçmişi; iz Collector'ını durdurma ve iki kopya; metrik Collector'ını durdurma) | [`manual-tests/gun16/`](../manual-tests/gun16/) |
| Gün 17 kontrol listesi (compose sonrası realm; endpoint × durum tablosu; operator_actions'ta token'daki ad; token ömründen uzun yük testi; webhook HMAC; Keycloak durdurma) ve audience / issuer kontrolü | [`manual-tests/gun17/`](../manual-tests/gun17/) |
| Gün 18 kontrol listesi (kayıtta kullanıcı adıyla `sub`; `/health` token'sız; varsayılan kurulumda `fatura-test` yok; süresi dolmuş token 30 sn sonra `401`; izleyicinin token'ıyla müdahale `403`; çıkıştan önce ve sonra Keycloak oturumu; Keycloak durdurma). Ekran maddeleri tarayıcıda yapılır | [`manual-tests/gun18/`](../manual-tests/gun18/) |
| Gün 19 kontrol listesi (ekranda işlemsizlik süresi, kısaltılmış süreyle; rol ve audience kontrolü kaldırılınca kırılan testler; bütün testlerin 10 kez koşulması) ve Keycloak kapalıyken açılan servisin log satırı | [`manual-tests/gun19/`](../manual-tests/gun19/) |
| Gün 21 kontrol listesi: kapatılan bulguların önce/sonra istekleri (Grafana, kaba kuvvet ve şifre politikası, offline token ve refresh token'ın ikinci kullanımı, ekranın başlıkları, veritabanı kullanıcıları, izleme araçlarına kimliksiz ve başka origin'den istek), yük testi | [`manual-tests/gun21/`](../manual-tests/gun21/) |
| Gün 22 kontrol listesi: hesap kilitleme, iptal (onaylanmış fatura, tekrar denemedeki fatura, iptal gönderilirken servisin öldürülmesi); ek canlı kontroller, dünkü veriyle migration, yük testi | [`manual-tests/gun22/`](../manual-tests/gun22/) |
| Gün 23 kontrol listesi: yeniden deneme, ERP'de iptal edilen fatura, ERP'ye hiç gitmemiş fatura, iptal haberi, kayıp haber ve mutabakat; ekran verisi; yük testi | [`manual-tests/gun23/`](../manual-tests/gun23/) |
| Gün 24 kontrol listesi: mutabakat sorgu sınırı ve kaybolan iptal; dünkü yük testiyle iptal beklemesi; yük altında felaket ve geri dönüş | [`manual-tests/gun24/`](../manual-tests/gun24/) |
| Gün 25 kontrol listesi: cevapsız fatura ekranda; v2 uçları; yük altında kademeli geçiş, geri dönüş ve v1'in kapatılması; doküman komutları | [`manual-tests/gun25/`](../manual-tests/gun25/) |
| Gün 26 kontrol listesi: yeni sürümde farklı içerikle kayıtlı numara; Gün 25'teki 1.000 Takılı Fatura'nın nedeni (o koşunun veritabanlarından, yalnız okuma); ağ kopukken vazgeçilen POST'un geç ulaşması (çift fatura) | [`manual-tests/gun26/`](../manual-tests/gun26/) |
| Veritabanı / loglar | `.\manual-tests\gun1\db.ps1`, `.\manual-tests\gun1\loglar.ps1` (ERP Simulator), `.\manual-tests\gun2\db.ps1` (Invoice Service) |
| ERP Simulator bash script'leri | `./scripts/erp-simulator-checklist.sh`, `./scripts/erp-simulator-distribution.sh <adet>` |

`manual-tests/gun2/` script'leri Gün 2'deki eşzamanlı gönderimi test eder ve [gun-2](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-2)
tag'inde çalıştırılmalıdır. Gün 1-16 script'leri token göndermez: API'ye istek atanlar o günlerin tag'lerinde çalıştırılmalıdır. Prometheus, Alertmanager ya
da Jaeger'a istek atan Gün 11-20 script'leri de token göndermez; o günlerin tag'lerinde çalıştırılmalıdır.

## Entegrasyon testleri

[`invoice-service/tests/InvoiceService.IntegrationTests`](../invoice-service/tests/InvoiceService.IntegrationTests). Docker dışında bir şey
gerekmez: Testcontainers bir PostgreSQL 17 container'ı açar, migration'ları bir şablon veritabanına uygular, her test şablondan kendi
veritabanını alır (testler birbirinin verisini görmez). ERP yerine testin içinde açılan küçük bir HTTP sunucusu vardır. Beklemeler koşula
bağlıdır (`Eventually.WaitUntilAsync`); sabit süreli bekleme yalnızca token'ın süresi ve toleransı içindir.

Kimlik doğrulama testleri ayrıca gerçek bir Keycloak açar (Testcontainers, `quay.io/keycloak/keycloak:26.8.1`); realm
[`keycloak/fatura-realm.json`](../keycloak/fatura-realm.json)'dan kurulur, kullanıcı token'ları için `fatura-test` client'ı
`manual-tests/keycloak/`'taki tanımdan yönetim API'siyle eklenir (ekranın client'ı PKCE ile tarayıcı istediği için kullanılmaz; iki
client'ın token'ında roller, audience ve issuer aynıdır). Servis test içinde bütün HTTP hattıyla açılır
(`WebApplicationFactory`) ve gerçek token'larla istek alır. Bir farkı sınayan test (kısa token ömrü, audience'sız ya da `sub`'sız
token, ikinci realm, anahtar değişimi) client'ın ya da realm'in bir kopyasını açar; Keycloak'ı kapatan test kendi container'ını kullanır.

- **Komutlar:** `dotnet test invoice-service/InvoiceService.slnx` birim ve entegrasyon testlerini birlikte çalıştırır;
  `dotnet test invoice-service/tests/InvoiceService.IntegrationTests` yalnızca entegrasyon testlerini. Birim testler bu projeye
  eklenmedi, hızlı kalır.
- **GitHub Actions:** [`.github/workflows/invoice-service-tests.yml`](../.github/workflows/invoice-service-tests.yml) her push'ta
  `dotnet test invoice-service/InvoiceService.slnx` çalıştırır.

| Senaryo | Test |
|---|---|
| 1. İki worker aynı kaydı almaz | `OutboxClaimTests.Two_workers_taking_at_the_same_moment_never_take_the_same_entry` |
| 2. Süresi dolan worker'ın geç sonucu ezmez | `OutboxClaimTests.A_late_result_of_the_old_worker_...` (2 test) |
| 3. Gönderildi'den önce gelen haber kaybolmaz | `WebhookEventTests.An_event_that_comes_before_the_invoice_is_Gonderildi_...` |
| 4. Aynı haber 10 kez aynı anda, bir kez işlenir | `WebhookEventTests.The_same_event_arriving_ten_times_at_once_is_processed_once` |
| 5. Mutabakat iki kez çalışmaz, çöken kopyanın kilidi düşer | `ReconciliationLockTests` (2 test) |
| 6. Mutabakat düzeltmesi ve haber birbirini bozmaz | `ReconciliationFixRaceTests.A_fix_and_an_event_...` |
| 7. Başarısız faturada düzeltme ve resend aynı anda | `ReconciliationFixRaceTests.A_fix_of_a_Failed_invoice_and_a_resend_...` |
| 8. İki kopya, 100 sıra: ardışık sıralar ve gönderimlerin başladığı anlar aralıktan kısa değil; sistem boşta kaldıktan sonra da | `SendPaceTests` (2 test: sıra `now()` iken ve bir dakika geride iken) |
| 9. Zamanı gelmiş kayıtlar kuyruğa giriş sırasıyla alınır | `OutboxClaimTests.Entries_whose_time_has_come_are_taken_in_the_order_they_entered_the_queue_...` |
| 10. Sürekli hata alan faturalar yeni faturanın gönderimini durdurmaz | `OutboxClaimTests.Invoices_that_keep_failing_do_not_hold_back_a_new_invoice` |
| 11. İlk deneme başlattığı trace'i kayda yazar, resend trace'i değiştirmez | `OutboxClaimTests.The_first_attempt_stores_the_trace_it_started_and_a_resend_keeps_it` |
| 12. Rol kuralları: okuma, müdahale ve fatura oluşturmanın her endpoint'i, webhook ve `/health`; izleyici, operatör, rolsüz ve sipariş sistemi token'larıyla | `RoleRuleTests` (15 endpoint × 4 token = 60 durum) |
| 13. Geçersiz token'lar `401` (nedeniyle): imzası bozulmuş, süresi ve 30 sn toleransı dolmuş, başka realm'den, audience'ı tutmayan | `InvalidTokenTests` (4 test) |
| 14. Keycloak imza anahtarını değiştirince yeni anahtarlı token kabul, kaldırılan anahtarlı token ret; servis yeniden başlatılmaz | `KeyRotationTests` |
| 15. Müdahale kaydında token'daki ad ve `sub`; `sub`'sız token'la müdahale `403`, kayıt yok | `InterventionRecordTests` (2 test) |
| 16. Keycloak kapalıyken açılan servis token'ı reddeder ve logda uyarı satırı yazar; Keycloak açılınca yeniden başlatılmadan kabul eder | `KeycloakDownTests` (Keycloak aynı portta yeni container olarak açılır: Testcontainers durdurulan Keycloak container'ını yeniden hazır hale getirirken takılıyor; yeni container yeni anahtar ürettiği için kabul yeni token'la sınanır) |
| 17. Servis listeyi okuduktan hemen sonra Keycloak'tan kaldırılan anahtar, `Keycloak:JwksRefreshMinutes`'tan önce reddedilmez, ardından en geç rastgele pay ve 6 sn içinde reddedilir | `KeyRefreshTests` (~5 dk 10 sn sürer; test realm'inde token ömrü 15 dk) |
| 18. Realm'in giriş kuralları: art arda 5 yanlış şifreden sonra doğru şifre de reddedilir ve kullanıcı kilitli görünür; ekranın client'ı `offline_access` isteyince `invalid_scope`; bir refresh token ikinci kez kullanılınca `invalid_grant` | `RealmSecurityTests` (3 test; kilit testi realm'in bir kopyasında) |
| 19. İptal faturadan önce ERP'ye gitmez: fatura tekrar denemedeyken, iki worker aynı anda alırken ve öldürülen worker'ın lock'undayken; servis iptal gönderilirken öldürülünce iptal ikinci kez POST edilmez; ERP'de olmayan fatura için ERP'ye hiçbir şey gitmez, fatura `İptal Edildi` olur; `Başarısız` iptal yeniden denenir; iptal haberi önce ya da iki kez gelse de sonuç aynıdır; mutabakatın iptal düzeltmeleri | `CancelOrderTests` |

Özet sayısının yük altındaki ölçümü: [`manual-tests/gun9/1-ozet-yuk-altinda.ps1`](../manual-tests/gun9/1-ozet-yuk-altinda.ps1)
(yük testi sürerken çalıştırılır).

## Yük testi

[`load-test/invoices.js`](../load-test/invoices.js) Invoice Service'e dakikada 3000 fatura (saniyede 50) gönderir, 5 dakika boyunca,
toplam 15.000. k6 kurulmaz: compose'daki `k6` servisi (profil `yuk-testi`, sabit sürümlü imaj) aynı ağın içinden çalışır.

```bash
docker compose run --rm k6
```

İstekler sipariş sisteminin token'ıyla gider (client credentials); her VU kendi token'ını bitmeden 30 sn önce yeniler. Token ömrü
5 dakika olduğu için yenilemeyi görmek için süre uzatılır (`DURATION=7m`).

Ortam değişkenleri: `BASE_URLS` (virgülle birden fazla adres; istekler sırayla dağıtılır), `RATE`, `DURATION`, `RUN_ID` (faturaların
müşteri kodu; verilmezse `LOAD-<zaman>`), `LOG_ACCEPTED=true` (202 alan her fatura için çıktıya `ACCEPTED <numara> <zaman>`; kaos otomasyonu kullanır). Sonuç ekrana ve `load-test/results/<RUN_ID>.json`'a yazılır (istek sayısı,
`POST /api/v1/invoices` p50 / p95 / p99, VU, alınan token ve 401 alan istek sayısı; token istekleri süreye ve istek sayısına
girmez); p95 200 ms'yi geçerse k6 hata koduyla biter. Kuyruk boşaldıktan sonraki sonuç tablosu:
`.\manual-tests\gun8\6-yuk-olcum.ps1 -RunId <RUN_ID>`.

Manuel deneme: Swagger UI veya `.http` dosyaları
([ERP Simulator](../erp-simulator/src/ErpSimulator.Api/ErpSimulator.Api.http), [Invoice Service](../invoice-service/src/InvoiceService.Api/InvoiceService.Api.http);
Invoice Service'inki önce operatörün (test client'ı eklendikten sonra) ve sipariş sisteminin token'ını alır, Swagger UI token istediği için tarayıcıda açılmaz);
loglar için `docker compose logs -f erp-simulator` / `docker compose logs -f invoice-service`.
Script'ler engellenirse önce `Set-ExecutionPolicy -Scope Process Bypass`.

## Kaos otomasyonu

[`chaos/kaos.ps1`](../chaos/kaos.ps1) bugüne kadar ayrı ayrı denenen sekiz arızayı yük altında, rastgele sırayla ve zamanla oluşturur,
sistemin durulmasını bekler ve garantileri birlikte kontrol eder. Bir değişiklikten sonra önceki günlerin garantilerinin hâlâ tuttuğunu
görmek için çalıştırılır. Docker ve Git Bash gerekir; çalışan compose kurulumunun yerine geçer (koşunun kendi boş volume'leriyle).

```powershell
.\chaos\kaos.ps1                        # yeni sıra; seed rastgele seçilir, sonuçta yazılır
.\chaos\kaos.ps1 -Seed 4711             # aynı seed: aynı plan (aynı arızalar, aynı sırada, aynı planlanan başlangıç ve sürelerle)
.\chaos\kaos.ps1 -Seed 4711 -PlanOnly   # yalnız planı gösterir, hiçbir şey çalıştırmaz
```

Bir koşu 18–26 dakika sürdü (ölçülen koşular): kurulum, 10 dakika yük (saniyede 20 fatura, iki kopyaya), durulma, iki mutabakat.
Plan seed'den gelir; gerçekleşen başlangıç ve bitişler bundan kayabilir (ölçülen koşularda başlangıçlar en çok 19,6 sn, bitişler en çok 20,6 sn) (simülatörün yeniden başlatılması, aynı
container'ı tutan önceki arızanın bitmesini beklemek), bu yüzden gerçekleşen bir arıza 90 sn'yi birkaç saniye aşabilir. Sıra değişmez.

**Arızalar.** Her koşuda her biri bir kez: ERP çökmesi (`kill`, sonra `start`), ERP yavaşlaması (gönderimlerin %60'ı 30 sn sonra
cevaplanır), ağın kopması (simülatör `apps` ağından çıkarılır), worker'ın ölmesi (kopya 1 `kill`), servis kopyasının ölmesi (kopya 2
`kill`), haberlerin kaybolması (kararların %50'si kaybolur, %30'u çift gelir), veritabanı kaybı (volume silinir,
[FELAKET-KITAPCIGI.md](FELAKET-KITAPCIGI.md)'deki gibi `scripts/restore-invoice-db.sh` ile son yedekten dönülür), ERP sürüm geçişi
(yüzde 10, 50 ya da 100, bazı koşularda pencere boyunca v1 kapalı; sonunda yüzde 0). Yük sırasında her 5 sn'de rastgele üç faturanın
iptali istenir.

**Sınırlar** (parametreyle değişir): her arızanın planlanan süresi 20–90 sn (`-MinFaultSeconds`, `-MaxFaultSeconds`; 10 deneme ~5 dakikada bittiği için
daha uzun kesinti faturayı meşru biçimde Başarısız yapar), aynı anda en çok 3 arıza (`-MaxOverlap`), aynı container'a dokunan iki arıza
üst üste gelmez, hepsi yük bitmeden en az 30 sn önce biter, veritabanı kaybı yük başladıktan en erken 5,5 dk sonra (yedek aralığı 5 dk).
Yük `-Rate` ve `-Duration`, durulma süresi `-SettleMinutes` (45).

**Durulma:** outbox'ta `Bekliyor` satır ve ERP'de gönderilmeyi bekleyen haber kalmaz; süre son arızanın bitişinden sayılır. Durulunca
mutabakat iki kez çalışır: ilki kaybolan kararları düzeltir, ikincisi son mutabakattır.

**Garantiler:**

| Garanti | Nasıl kontrol edilir |
|---|---|
| 202 almış hiçbir fatura kaybolmamış | k6'nın 202 aldığı her numara serviste var; serviste ERP referansı olan her fatura ERP'de var. Veritabanı kaybında 202'si son yedekten sonra, silmeden önce alınan kayıplar ayrı sayılır (saat farkı için yedekten 2 sn önce ile silmeden 10 sn sonrası arası) |
| ERP'de çift fatura yok | ERP'de birden fazla kaydı olan numara yok |
| Hiçbir iptal faturasından önce ERP'ye ulaşmamış | ERP'de faturasının kaydından önce oluşmuş iptal yok; simülatör logunda `status=404 reason=notRecorded` yok |
| Takılı fatura ya da iptal kalmamış | ilk mutabakattan sonra `Gönderildi` / `İşleme Alındı` fatura ve `Bekliyor` outbox satırı yok |
| Son mutabakat temiz | ikinci mutabakatta düzeltilen 0, raporlanan 0 (yedek aralığında kaybolan faturaların `Serviste Yok` ve `Tanınmayan Haber` bulguları hariç) |

**Sonucun okunuşu:** `chaos/results/<zaman>-seed<seed>/sonuc.txt`, aynısı ekranda. İlk satır:

- `SONUÇ: YEŞİL` — sistem durulmuş, beş garanti de tutmuş.
- `SONUÇ: KIRMIZI` — en az bir garanti bozulmuş. "Bozulmalar" bölümünde her satır: garanti, fatura, an (yük başlangıcından dk:sn ve
  saat), o an açık olan arızalar, ayrıntı.
- `SONUÇ: DURULMADI` — sistem `-SettleMinutes` içinde durulmamış; kalan satır ve haber sayısı yazılır. Durulmaya bağlı olmayan garantiler
  (kayıp, çift, iptal sırası) yine kontrol edilir, ikisi "kontrol edilmedi" olur. Garanti de bozulduysa `DURULMADI + KIRMIZI`.

İkinci satır aynı sırayla yeniden çalıştırma komutudur. Ardından gerçekleşen arıza sırası (başlangıç–bitiş) ve bilgi satırları gelir:
iptal isteklerinin cevapları, deneme hakkı bitip `Başarısız` olan faturalar (operatörün önündedir, garanti bozulması sayılmaz), iki
mutabakatın sayıları, veritabanı kaybının yedek ve silme anı. Aynı klasörde `plan.json` (seed'in planı), `arizalar.csv` (gerçekleşen
başlangıç ve bitişler; iki koşu karşılaştırılırken bu dosyalar yan yana konur), `k6.txt`, `simulator.log`, `veritabani-kaybi.txt`, `yedek/`.
