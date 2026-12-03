# Invoice Service

.NET 10, ASP.NET Core Minimal API, kendi PostgreSQL veritabanı (`invoice-db`).

Fatura isteğin içinde ERP'ye gönderilmez: fatura ve Outbox kaydı (`erp_outbox`) aynı transaction'da yazılır, istek
hemen `202` döner. Arka plandaki `OutboxWorker` kayıtları ERP Simulator'a gönderir, hataya göre bekleyip tekrar dener
ve sonucu yazar. ERP'nin gönderdiği webhook event'leri imza doğrulandıktan sonra faturaya işlenir. Haberi hiç gelmeyen ya
da başka nedenle ERP'den ayrışan faturalar için mutabakat işi servisin içinde belirli aralıklarla çalışır
([Mutabakat](#mutabakat)). Webhook ve `/health` dışındaki bütün endpoint'ler Keycloak'ın verdiği JWT'yi ister
([Kimlik doğrulama](#kimlik-doğrulama)).

## ERP sürümü

Servis iki sürümle de çalışır. `GET` / `PUT /api/v1/erp-version` (`{"v2Percent": 0-100}`) ERP isteklerinin yüzde kaçının v2 kullanacağını okur ve değiştirir; değer
veritabanındadır (`erp_version_setting`), yeniden başlatma gerekmez, her kopya sonraki isteğinden itibaren kullanır. Sürüm faturanın numarasından hesaplanır ve faturaya bağlanmaz: yüzde artarken fatura yalnız v1'den v2'ye geçer, yüzde 0'da her istek v1'e döner. Toplu liste yüzde 100'de v2'den, altında v1'den okunur.

- **v1 kapalıysa:** `410` alan istek aynı denemede v2 ile yapılır; deneme hakkı harcamaz, fatura ya da iptal Başarısız olmaz.
- **ERP'nin kendi cevabı olmayan 404** (`Invoice not found` değilse) "kayıt yok" ya da kalıcı hata sayılmaz, tekrar denenir: v2 kurulmadan yüzde açılsa da fatura zarar görmez.
- **Aynı numara farklı içerikle:** v2 kayıtlı numaraya `202` ile mevcut kaydı döner. Servis bu kaydı (ve sonraki denemelerde ERP'ye sorduğunda bulduğu kaydı) faturayla karşılaştırır: tutar, para birimi, müşteri kodu ya da tarih farklıysa fatura kabul edilmiş sayılmaz, v1'in `409`'u gibi yeniden denenmeden `Başarısız` olur ve hata bu farkları yazar. Operatörün yeniden göndermesi de aynı sonuca varır. Bu faturanın iptali ERP'ye gönderilmez (ERP'deki kayıt başka bir faturanındır); iptal `Başarısız` olur, fatura değişmez. O kaydı ERP iptal ederse iptal haberi bekler, mutabakat kaydı faturayla karşılaştırır ve iptali uygulamaz (`Alan Farkı`); `Başarısız` faturaya gelen iptal haberi yalnız servisin kendi iptali tamamlanmışsa hemen uygulanır.
- **Haberler:** webhook ucu iki biçimi de her zaman kabul eder; bilinmeyen `schema` `400`.
- **Geçiş ve geri dönüş:** [ERP-GECIS.md](ERP-GECIS.md).

## Veri

| Tablo | İçerik |
|---|---|
| `invoices` | Fatura ve durumu. Numarayı servis üretir (sequence → `FTR-000001`; body'deki `invoiceNumber` yok sayılır). `send_attempt_count` ömür boyu sayaçtır, resend'de sıfırlanmaz. `reject_reason` yalnızca `Reddedildi`'de dolu. `erp_checked_at` / `erp_check_result`: mutabakatın ERP'ye bu faturayı en son ne zaman sorduğu ve cevabı (`Kayıt yok`, `Kayıtlı, karar: …`); yazılması `updated_at`'i değiştirmez |
| `erp_outbox` | Faturanın ERP'ye gidecek istekleri: `kind` = `Gönderim` ya da `İptal`, fatura ve tür başına bir satır (unique `(invoice_number, kind)`). `locked_until` / `locked_by` / `claim_token` sahipliği ve eski alımın sonucunun yenisini ezmesini önler. `trace_parent`: faturanın trace'inin W3C traceparent'ı; worker kaydı ilk aldığında yazılır, sonraki denemeler bu trace'i sürdürür, resend değiştirmez ([İzler](izleme.md#i̇zler)) |
| `erp_webhook_events` | Gelen her geçerli event bir satır (`event_id` birincil anahtar). `delivery_count` tekrar gelişi sayar, `ignore_reason` `Yok Sayıldı`'nın nedenidir (`Geri Götürüyor`, `Kesin Durumda`, `İlerletmiyor`, `Referans Farklı`, `Fatura Yok`) |
| `reconciliation_runs` | Bir mutabakat çalışması: durum (`Çalışıyor` / `Tamamlandı` / `Başarısız`), karşılaştırılan, düzeltilen ve raporlanan sayısı, hata, `started_by` (başlatan operatörün token'daki kullanıcı adı ya da `Zamanlayıcı`; başlatanın kaydedilmesinden önceki çalışmalarda boş), `started_by_sub` (başlatanın token'daki `sub`'ı; zamanlayıcının çalışmasında ve `sub`'ın kaydedilmesinden önceki çalışmalarda boş) |
| `reconciliation_findings` | Çalışmanın bulduğu fark: tür, eylem (`Düzeltildi` / `Raporlandı`), ayrıntı. `Düzeltildi` yalnızca düzeltilen üç türde olabilir (check constraint). Fatura tablosuna foreign key yoktur: ERP'de olup serviste olmayan fatura da raporlanır |
| `operator_actions` | Her müdahale: `operator_name` (token'daki kullanıcı adı), `operator_sub` (token'daki `sub`; `sub`'ın kaydedilmesinden önceki satırlarda boş), `action` (`Yeniden Gönderme`, `Toplu Yeniden Gönderme`, `Mutabakat Başlatma`, `Takibe Alma`, `Takibi Kapatma`, `İptal`), `invoice_number` (mutabakat başlatmada boş), `result` (`Kuyruğa alındı`, `Reddedildi: fatura Bekliyor`, `Başlatıldı: çalışma 12` …), `created_at`. Reddedilen istekler de yazılır; toplu gönderimde fatura başına bir satır |
| `erp_send_pace` | Tek satır: bütün servis kopyalarının paylaştığı bir sonraki boş gönderim sırası (`next_turn_at`). Yalnızca gönderim hızı için kullanılır ([Outbox Worker](#outbox-worker)); EF modelinde yoktur, migration'da SQL ile oluşturulur |
| `invoice_follow_ups` | Takılı bir faturanın elle takibi: `operator_name` / `operator_sub` (açan), `note`, `opened_at`, `closed_at` / `closed_by` / `closed_by_sub` (kapatan; açıkken boş). Fatura başına en fazla bir açık takip (kısmi benzersiz indeks); kapatılanlar geçmiş olarak kalır. Faturanın durumunu değiştirmez |

`invoices.status`: `Bekliyor` → `Gönderildi` ya da `Başarısız`; ERP event'leriyle `Gönderildi` → `İşleme Alındı` →
`Onaylandı` / `Reddedildi` (`Gönderildi`'den doğrudan karar da olur). `Onaylandı` ve `Reddedildi` kararlar için kesin durumdur.
`Başarısız`: bütün denemeler tükendiğinde ya da ERP Simulator 429 dışında bir 4xx döndüğünde; yalnızca resend onu
yeniden kuyruğa alır. `İptal Edildi`: iptal tamamlandı, hiçbir event ya da işlem bu durumdan çıkaramaz. Durumu ERP'nin
`invoice.cancelled` event'i değiştirir, gelmezse mutabakat; ERP'de fatura yoksa servis tarafında olur. Durum değerleri ve alanlar
veritabanında check constraint ile sınırlıdır. İptal isteğinin kendi durumu `erp_outbox`'taki `İptal` satırındadır
(`Bekliyor` / `Tamamlandı` / `Başarısız`).

## Endpoint'ler

Webhook ve `/health` dışındaki her endpoint `Authorization: Bearer <token>` ister: okuma izleyici ve operatöre, müdahale yalnızca operatöre,
fatura oluşturma yalnızca sipariş sistemine açıktır ([Kimlik doğrulama](#kimlik-doğrulama)).

| Endpoint | Davranış |
|---|---|
| `POST /api/v1/invoices` | Yalnızca sipariş sistemi. Body: `customerCode`, `amount`, `currency`, `invoiceDate`. Fatura `Bekliyor` durumunda ve `erp_outbox` kaydıyla aynı transaction'da yazılır, `202`. ERP Simulator bu istekte çağrılmaz. Geçersiz body `400` (tutar 0'dan büyük, en fazla 999.999.999.999,99, virgülden sonra en fazla iki basamak), hiçbir şey kaydedilmez. |
| `POST /api/v1/invoices/{invoiceNumber}/resend` | Operatör. Yalnızca `Başarısız` fatura için: Outbox kaydını sıfırlar (`Bekliyor`, 0 deneme, hemen), faturayı `Bekliyor` yapar, `202`. `Başarısız` değilse `409` (`code: invoice_not_failed`, `currentStatus`), iptali istenmişse `409` (`code: invoice_cancelled`), yoksa `404` (`code: invoice_not_found`). Aynı anda iki resend gelirse biri `202`, diğeri `409` alır. |
| `POST /api/v1/invoices/resend` | Operatör. Body `{"invoiceNumbers": [...]}`, 1-100 numara (aksi `400`). Her fatura tekli resend'in kurallarıyla, kendi transaction'ında; tekrarlanan numara bir kez. Her zaman `200` + fatura başına sonuç: `queued`, `not_found`, `not_failed` (+ `currentStatus`), `cancelled`, `error`. |
| `POST /api/v1/invoices/{invoiceNumber}/cancel` | Operatör. İptali `erp_outbox`'a `İptal` satırı olarak yazar, `202` + fatura; ERP bu istekte çağrılmaz, worker gönderir ([Outbox Worker](#outbox-worker)). Aynı istek `Başarısız` iptali yeniden kuyruğa alır (`Bekliyor`, 0 deneme). Reddedilmiş fatura `409` (`code: invoice_rejected`), `İptal Edildi` fatura ya da bekleyen veya tamamlanmış iptal `409` (`code: invoice_cancelled`), bulunamazsa `404`. Her istek sonucuyla `operator_actions`'a yazılır. |
| `GET /api/v1/invoices` | Sayfalı liste, en yeni üstte: `status` (geçersizse `400`), `stuck=true` (yalnızca özetin takılı saydığı faturalar; aynı koşul; her faturada `stuck` alanı da bu koşulla gelir), `search` (numaranın bir parçası, büyük/küçük harf fark etmez), `page` (1'den), `pageSize` (1-100, varsayılan 20). Cevap `{items, page, pageSize, totalCount, totalPages}`. |
| `GET /api/v1/invoices/summary` | Her durumdaki fatura sayısı (0 olanlar dahil), toplam, takılı sayısı (`Gönderildi` / `İşleme Alındı`'da `StuckAfterMinutes`'tan uzun kalan) ve ERP'ye gönderim kuyruğu: `queuedCount` (`erp_outbox`'ta `Bekliyor`), `oldestQueuedSeconds` (en eski `Bekliyor` kaydın oluşturulmasından bu yana; kuyruk boşsa `null`), `sentLastMinute` (son 60 sn'de `Tamamlandı` olan). Bütün sayılar tek snapshot'tan okunur. |
| `GET /api/v1/invoices/{invoiceNumber}` | Faturanın servisteki hali (`200`, `rejectReason` dahil) ya da `404`. |
| `GET /api/v1/invoices/{invoiceNumber}/details` | Fatura, `erp_outbox` kaydı, haberleri (geliş sırasıyla), mutabakat bulguları (en yeni üstte; `ERP Karar Vermedi`'den yalnızca en sonuncusu) ve müdahaleler (`operatorActions`, en yeni üstte) tek cevapta; yoksa `404`. |
| `POST /api/v1/reconciliation-runs` | Operatör. Mutabakatı elle başlatır: `202` + `Location` + çalışma (`Çalışıyor`); çalışma arka planda sürer. Başka bir çalışma sürüyorsa (zamanlanmış, elle ya da servisin diğer kopyasında) `409` (`code: reconciliation_running`). |
| `POST /api/v1/invoices/{invoiceNumber}/follow-up` | Operatör. Body `{"note": "..."}` (1-500 karakter, aksi `400`). Yalnızca takılı fatura (aksi `409`, `code: invoice_not_stuck`); açık takip varsa `409` (`code: follow_up_open`, açan ve zamanı); yoksa `404`. `201` + takip. Fatura takılı kalır |
| `POST /api/v1/invoices/{invoiceNumber}/follow-up/close` | Operatör. Açık takibi kapatır (`200`); yoksa `409` (`code: follow_up_not_open`) |
| `GET /api/v1/reconciliation-runs` | Sayfalı çalışma listesi, en yeni üstte (bulgusuz): `page` (1'den), `pageSize` (1-50, varsayılan 20). Cevap `{items, page, pageSize, totalCount, totalPages}`. |
| `GET /api/v1/reconciliation-runs/{id}` | `{ run, findings[] }` ya da `404`. |
| `GET /health` | Token istemez; yalnızca `{"status":"ok"}` döner (servisin ayakta olduğu). Docker ve Kubernetes yoklamaları token taşımaz. |
| `POST /api/v1/erp-webhooks` | ERP webhook event'i; JWT istemez, HMAC ile doğrulanır. İmza header'ları yok/yanlış ya da timestamp 5 dk'dan eski veya ileri: `401`, kaydedilmez. İmza doğru ama body geçersiz: `400`; 64 KB'tan büyük body: `413`. Event 4 sn içinde işlenemezse `503` (ERP tekrar gönderir). Aksi halde `200` + `{eventId, status, repeat}`. |

Müdahaleyi yapan, token'daki kullanıcı adı (`preferred_username`) ve `sub`'dır: `operator_actions`, `invoice_follow_ups` (açan ve
kapatan) ve `reconciliation_runs` (başlatan) ikisini birlikte tutar. Kullanıcı adı Keycloak'ta değiştirilebilir ya da silinen bir
kullanıcının adı ileride başkasına verilebilir; `sub` kullanıcının değişmeyen kimliğidir. Ekran ve API cevapları adı gösterir.
Yeniden gönderme, toplu yeniden gönderme ve mutabakat başlatmanın log satırlarında da `sub=` yazılır. İstekte gönderilen bir ad
(header, query ya da body) okunmaz. Token'da kullanılabilir ad yoksa (boş ya da 100 karakterden uzun) `403`
(`code: operator_name_required` / `operator_name_invalid`) ve hiçbir şey değişmez; token'da `sub` yoksa da `403`
(`code: operator_sub_required`) ve hiçbir şey değişmez.
Kayıt, müdahalenin yaptığı değişiklikle aynı transaction'da yazılır.

## Kimlik doğrulama

Keycloak (`docker-compose.yml`, 26.8.1) açılışta realm'i [`keycloak/fatura-realm.json`](../keycloak/fatura-realm.json)'dan kurar;
konsolda elle ayar yapılmaz. Realm zaten varsa dosya okunmaz: dosya değişince `docker compose up -d --force-recreate keycloak`.

| Rol | Kimde | Ne yapabilir |
|---|---|---|
| `fatura-izleyici` | kullanıcı `izleyici` | Okuma endpoint'leri |
| `fatura-operatoru` | kullanıcı `operator` | Okuma ve müdahale: yeniden gönderme, toplu yeniden gönderme, mutabakat başlatma, takibe alma ve kapatma |
| `fatura-olusturucu` | client `siparis-sistemi` (service account) | `POST /api/v1/invoices` |
| — | kullanıcı `rolsuz` | Rol isteyen hiçbir endpoint (yalnızca Swagger gibi geçerli token'ın yettiği adresler); ekranda "Yetkiniz yok" sayfası |

Client'lar: `operasyon-ekrani` (public, secret'sız; yalnızca Authorization Code + PKCE `S256`, şifreyle token vermez; giriş ve çıkıştan
sonra yalnızca `http://localhost:5100/*` adresine döner) ve `siparis-sistemi` (secret'lı, yalnızca client credentials). İkisinin
token'ında da `aud` `fatura-servisi`'dir (audience mapper). Token ömrü 5 dakikadır. Kullanıcı adı ve şifreyle token veren `fatura-test`
client'ı varsayılan kurulumda yoktur: tanımı [`manual-tests/keycloak/`](../manual-tests/keycloak/)'tadır, kullanıcı token'ı alan test
script'leri onu çalışan Keycloak'a yönetim API'siyle ekler (`test-client-ekle.ps1`, compose'daki `admin` kullanıcısıyla). Keycloak'ın
verisi container'ın içindedir: container yeniden oluşturulunca client da gider. `siparis-sistemi`'nin secret'ı realm dosyasında `${ORDER_SYSTEM_CLIENT_SECRET}`
olarak durur; Keycloak realm'i içe aktarırken değeri ortamdan okur, compose `.env`'deki değeri verir. Test kullanıcılarının şifreleri de
aynı yolla gelir (`TEST_IZLEYICI_PASSWORD`, `TEST_OPERATOR_PASSWORD`, `TEST_ROLSUZ_PASSWORD`). Realm yalnızca yokken içe aktarıldığı
için bu değerlerden biri değişince `docker compose up -d --force-recreate keycloak`.

- **Doğrulama** ([`Api/Auth/AuthExtensions.cs`](../invoice-service/src/InvoiceService.Api/Auth/AuthExtensions.cs)): servis token'ı kendisi
  doğrular: imza (realm'in yayımladığı anahtarlar, JWKS), issuer (`http://localhost:8080/realms/fatura`), audience (`fatura-servisi`)
  ve süre. Süresi dolan token `Keycloak:ClockSkewSeconds` (30 sn) daha kabul edilir, sonra `401` alır. Anahtarlar ilk istekte discovery
  belgesinden alınır ve bellekte tutulur; her istekte Keycloak'a sorulmaz.
- **Anahtar değişimi:** token'ın imza anahtarı (`kid`) servisin listesinde yoksa servis listeyi Keycloak'tan yeniden okur; yeniden
  başlatmak gerekmez. Okumayı yeni anahtarla gelen istek başlatır ve o istek `401` alır; okuma bitene kadar gelen başka istekler
  de `401` alabilir. Gün 19'daki bir denemede (istekler ~0,3 sn arayla) yalnızca ilk istek `401` aldı. Listede zaten bulunan bir anahtar yeniden okumayı
  tetiklemez: Keycloak'tan kaldırılan anahtar, liste bir sonraki okunuşa kadar kabul edilir. Liste `Keycloak:JwksRefreshMinutes`
  (5) dakikada bir okunur. 5, kütüphanenin izin verdiği en küçük değerdir; kütüphanenin varsayılanı 12 saattir.
  - Okumayı süre dolduktan sonra gelen ilk istek başlatır, o istek henüz eski listeyle doğrulanır. Kütüphane her okumadan sonra
    süreye 0 ile T/20 − 1 sn arasında rastgele bir pay ekler (T = ayardaki süre; 5 dk için en çok 14 sn). Okuma iki istektir
    (discovery belgesi ve JWKS), her biri en çok 60 sn bekler.
  - Servise istek gelmeye devam ediyor ve Keycloak'a ulaşılıyorsa kaldırılan anahtarın en uzun kabul süresi:
    T + en çok (T/20 − 1 sn) + okuma süresi. 5 dk için 300 + 14 sn + okuma süresi, yani yaklaşık 5 dk 14 sn. Keycloak yavaş
    ama zaman aşımından önce cevap veriyorsa en çok 300 + 14 + 2 × 60 sn ≈ 7 dk 14 sn (hesap, ölçülmedi).
  - Servis boştaysa süre dolduktan sonraki ilk istek daha geç gelebilir ve o istek de eski listeyle kabul edilir; kabul süresi bu
    isteğin ne zaman geldiğine bağlıdır.
  - Keycloak'a ulaşılamazken okuma başarısız olur, eski liste kalır; bu sürede üst sınır yoktur.
- **401 / 403:** token yoksa, imzası bozuksa, süresi dolmuşsa, issuer ya da audience tutmuyorsa `401`; nedeni `WWW-Authenticate`
  header'ındadır. Token geçerli ama rol yetmiyorsa `403`. Roller token'da `realm_access.roles` içindedir; servis her birini ayrı bir
  role claim'ine çevirir (`RealmRoles`).
- **Token istemeyen endpoint'ler** `POST /api/v1/erp-webhooks` (HMAC ile doğrulanır) ve `GET /health`'tir. Swagger (`/swagger`,
  `/openapi/v1.json`) ve `/` geçerli bir token ister, rol istemez. Kuralı yazılmamış yeni bir endpoint de token ister (varsayılan kural).
- **Issuer:** Keycloak'a bilgisayardan `localhost:8080`, container'lardan `keycloak:8080` ile ulaşılır. `KC_HOSTNAME` sayesinde iki
  durumda da token'daki issuer `http://localhost:8080/realms/fatura`'dır; servis anahtarları `keycloak:8080` üzerinden alır
  (`KC_HOSTNAME_BACKCHANNEL_DYNAMIC`).
- **Token almak** (PowerShell; sipariş sistemi için `grant_type = 'client_credentials'`, `client_id = 'siparis-sistemi'` ve `.env`'deki
  `ORDER_SYSTEM_CLIENT_SECRET`). Kullanıcı token'ı için test client'ı önce bir kez eklenir: `.\manual-tests\keycloak\test-client-ekle.ps1`.

  ```powershell
  $token = (Invoke-RestMethod -Method Post -Uri http://localhost:8080/realms/fatura/protocol/openid-connect/token -Body @{ grant_type = 'password'; client_id = 'fatura-test'; username = 'operator'; password = '<.env''deki TEST_OPERATOR_PASSWORD>' }).access_token
  curl.exe http://localhost:5090/api/v1/invoices/summary -H "Authorization: Bearer $token"
  ```

- **Keycloak durursa** çalışan servis anahtarları bellekte tuttuğu için eldeki geçerli token'ları kabul etmeye devam eder; yeni token
  alınamaz, ekran açılamaz. Keycloak kapalıyken yeniden başlayan servis anahtarları alamaz ve geçerli token'ı da reddeder; `401`'in
  açıklaması "issuer is invalid" der, logda ise nedeni söyleyen bir uyarı satırı vardır:
  `warn: InvoiceService.Api.Auth[0] Token rejected: Keycloak cannot be reached at http://keycloak:8080/realms/fatura, so its signing keys are not known: Name or service not known`.
  Keycloak açılınca token'lar servis yeniden başlatılmadan kabul edilir. Servis Keycloak'ı beklemez: compose'da Keycloak açılmadan
  gelen isteklere `401` döner.
- **Geliştirme modu:** Keycloak `start-dev` ile çalışır (HTTP, container içinde H2); servis Keycloak'ın HTTP adresini kabul eder
  (`RequireHttpsMetadata` kapalı). Container yeniden oluşturulunca realm dosyadan yeniden kurulur, kullanıcılar yeni `sub` alır ve
  Keycloak'ta elle yapılan değişiklik kalmaz. Swagger UI'da token girilecek yer yoktur, tarayıcıda açılmaz.

## Outbox Worker

Worker, zamanı gelmiş ve lock'u olmayan kayıtları tek bir SQL cümlesiyle alır (`FOR UPDATE SKIP LOCKED`), kayda
süreli sahiplik (`locked_until`) ve yeni bir `claim_token` yazar, deneme sayısını gönderimden **önce** artırır. Bir
servis instance'ı aynı anda en fazla 10 gönderim yapar (`MaxConcurrentSends`). Retry kuralları (`RetryPolicy`):

| ERP Simulator cevabı | Ne olur |
|---|---|
| ERP referansı içeren `202` | `Gönderildi` + `erp_reference`, Outbox `Tamamlandı` |
| `429` | `Retry-After` kadar beklenir; jitter eklenmez |
| `500`, 10 sn timeout, ulaşılamama | 2, 4, 8 … sn + 0–1 sn rastgele jitter; planlanan toplam bekleme en fazla 60 sn |
| 429 dışında 4xx | Hemen `Başarısız`, tekrar denenmez |
| 10. deneme de başarısız | Son ERP sorgusunda kayıt bulunursa `Gönderildi`; bulunamaz veya sorgulanamazsa iki kayıt da `Başarısız` |

- **Çift kayıt kontrolü:** fatura daha önce gönderilmeye çalışıldıysa POST'tan önce ERP Simulator'a `GET` ile sorulur:
  varsa referans alınır (POST yok), açıkça `404` ise gönderilir, sorulamazsa gönderilmez ve sonra tekrar denenir.
  Haklar bitince `Başarısız` yapmadan önce bir kez daha sorulur.
- **Sıra:** zamanı gelmiş kayıtlar kuyruğa giriş sırasıyla (`created_at`, sonra `id`) alınır. `next_attempt_at` yalnızca kaydın ne
  zaman alınabileceğini belirler: bekleme süresi dolan tekrar deneme, kendisinden sonra kuyruğa girenlerin önüne geçer. Bekleyen iptali
  olan faturanın satırları (iptal ve kendi gönderimi) diğerlerinin önüne geçer: sıra şartı yalnız bir fatura ile kendi iptali arasındadır.
- **Gönderim hızı:** bütün servis kopyalarının POST'ları saniyede `Outbox:SendsPerSecond`'a (18) göre sıraya konur; ERP Simulator'ın
  sınırı 20'dir, ağ gecikmesi için biraz altında. Her POST, `erp_send_pace` satırını tek bir `UPDATE … RETURNING` ile bir sıra
  ilerletir ve sırası gelene kadar bekler; sıra ve "şimdi" veritabanı saatinden alınır. Sıra bekledikten sonra kaydın hâlâ o alıma
  ait olduğu kontrol edilir, sonra POST yapılır. "ERP'de var mı?" sorguları (`GET`) bu sınıra girmez.
- **Servis öldürülürse** kayıt veritabanında kalır; lock `LockSeconds` (60 sn) sonra dolar ve kayıt yeniden alınabilir.
  Sonuç yalnızca kayıt hâlâ o alımın `claim_token`'ını taşıyorsa yazılır. Son denemesi yarıda kalan kayıt yeniden POST
  edilmez, yalnızca sorulur.
- **İptal:** `İptal` satırı, aynı faturanın `Gönderim` satırı `Bekliyor` iken (tekrar denemede, gönderilirken ya da öldürülen bir
  worker'ın lock'unda) alınmaz; kural claim SQL'indedir (`OutboxStore.ClaimAsync`). Böylece iptal ERP'ye faturadan önce gitmez.
  Alınan iptal önce ERP'ye sorulur (`GET`): iptal zaten varsa `Tamamlandı` (tekrar POST yok); fatura varsa sıra beklenir ve iptal
  POST edilir. Tekrar deneme, hız sınırı, `MaxAttempts` ve lock kuralları faturalarla aynıdır; iptal denemeleri faturanın
  `send_attempt_count`'una ve gönderim sonucu metriklerine
  yazılmaz; sıra bekleme süresi (`erp.send.pace_wait`) iptalleri de sayar. `Başarısız` iptal aynı istekle yeniden kuyruğa girer ve
  aynı claim sorgusundan geçer.
- **ERP'de olmayan faturanın iptali:** iptali istenen fatura, sırası geldiğinde ilk denemesinde de önce ERP'ye sorulur. ERP'de yoksa
  (`404`) ERP'ye hiçbir şey gitmez: iptal `Tamamlandı`, fatura `İptal Edildi`, `Gönderim` satırı `Başarısız` ("Fatura iptal edildi,
  ERP'ye gönderilmedi."). `Başarısız` faturanın iptali de aynı sonuca varır, `Gönderim` satırında son gönderim hatası kalır. Fatura ERP'de varsa gönderim `Tamamlandı` olur, yalnız
  iptal gider. Servis faturayı ERP'de sanıyorsa (ör. `Onaylandı`) ve ERP `404` dönerse iptal `Başarısız` olur.
- **Çift kayıt:** zaman aşımında ERP bağlantısı RST ile kapanır, çekirdek henüz ulaştıramadığı veriyi atar
  ([`ErpConnections`](../invoice-service/src/InvoiceService.Infrastructure/Erp/ErpConnections.cs)). Böylece ağ kopukken gönderilip
  vazgeçilen POST, ağ geri gelince ERP'ye ulaşıp sonraki denemenin `GET`'inden sonra ikinci kayıt açamaz. Bu yalnız servisin
  çekirdeğinde kalan veriyi kapsar: ERP isteği alıp kaydı zaman aşımından ve sonraki `GET`'ten sonra yazarsa ikinci POST yine çift
  kayıt oluşturabilir. v2 aynı numaraya yeni kayıt açmadığı için bu yalnız v1 açıkken mümkündür; v1'de `IdempotentInvoices=true` da önler.

## ERP webhook'ları

- **İmza:** `X-Erp-Timestamp` ve `X-Erp-Signature` raw byte'lar üzerinden, sabit zamanlı karşılaştırmayla doğrulanır.
  401'in nedeni yalnızca loga yazılır.
- **Tekrar:** event `INSERT … ON CONFLICT (event_id)` ile bir kez yazılır; sonrakiler `200` alır ve `delivery_count`'u artırır.
- **Uygulama:** fatura satırına `SELECT … FOR UPDATE` ile lock alınır. İleri götüren event uygulanır; `erp_reference`
  farklıysa ya da durumu ilerletmiyorsa event `Yok Sayıldı`, fatura değişmez.
- **Faturadan önce gelen event:** fatura henüz `Gönderildi` değilse `Bekliyor` saklanır; Outbox faturayı `Gönderildi`
  yaptığı transaction'da bekleyenleri geliş sırasıyla işler.
- **`invoice.cancelled`:** `Gönderildi`, `İşleme Alındı`, `Onaylandı` ve `Başarısız` fatura `İptal Edildi` olur; `Bekliyor` fatura
  gönderim bitene kadar bekler, `Reddedildi` faturada yok sayılır. Aynı transaction'da iptal satırı `Tamamlandı` olur. `Başarısız`
  faturada boş `erp_reference` event'ten yazılır, `Gönderim` satırı `Tamamlandı` olur, bekleyen event'ler `Yok Sayıldı` olur.
  `İptal Edildi` faturaya gelen her event yok sayılır; bu yüzden sıra ve tekrar sonucu değiştirmez.
- **Cevap süresi:** cevap en geç 4 sn'de döner. Bu sürede işlenemezse ya da fatura satırının lock'u 2 sn içinde
  alınamazsa `503` dönülür ve ERP event'i tekrar gönderir. `503`'ten sonra iş yine de commit olabilir; o durumda tekrar
  gelen event yalnızca sayılır.

## Mutabakat

`ReconciliationWorker` ayardaki aralıkta çalışır (varsayılan 60 dk; ilk çalışma servis açıldıktan bir aralık sonra); aynı iş
`POST /api/v1/reconciliation-runs` ile elle de başlar. Çalışma son `LookbackHours` saatte oluşan faturaları ERP Simulator'ın listesiyle karşılaştırır; pencereden eski
`Gönderildi`, `İşleme Alındı`, `Başarısız`, `Onaylandı` ve `İptal Edildi` faturalardan da en çok `MaxErpLookupsPerRun` tanesini, en uzun süredir sorulmayandan başlayarak ERP'ye sorar. Önce okur, sonra yazar: ERP listesi alınamazsa
çalışma `Başarısız` olur ve hiçbir fatura değişmemiştir. Tek bir faturanın cevabı alınamazsa o fatura bu çalışmada karşılaştırılmaz, değişmez, `Cevap Alınamadı` bulgusu olarak raporlanır ve sonraki çalışmada yine ilk sıradadır; diğerleri sürer.

| Bulgu türü | Eylem |
|---|---|
| `Takılı Fatura`: `Gönderildi` / `İşleme Alındı`'da `StuckAfterMinutes`'tan uzun kalmış | ERP'ye kararı sorulur, event'lerle aynı kurallara göre işlenir (**Düzeltildi**) |
| `Başarısız Ama ERP Kayıtlı` | ERP'deki referansla `Gönderildi` olur, karar varsa o da işlenir; `erp_outbox` `Tamamlandı` (**Düzeltildi**) |
| `Tanınmayan Haber`: serviste olmayan faturaya ait, `UnknownEventAfterMinutes`'tan eski bekleyen event | `Yok Sayıldı` (`Fatura Yok`) (**Düzeltildi**) |
| `ERP İptal Etmiş`: ERP'de iptal edilmiş, serviste edilmemiş (zaman eşiği yok) | `İptal Edildi` olur, iptal satırı `Tamamlandı` (**Düzeltildi**); fatura `Reddedildi` ise Raporlandı |
| `Serviste İptal Edilmiş`: serviste `İptal Edildi`, ERP'de kayıt var ama iptal yok | İptal yeniden kuyruğa alınır, bekleyen iptal sıfırlanmaz (**Düzeltildi**); ERP faturayı reddettiyse Raporlandı |
| `Serviste Yok`: ERP'de var, serviste hiç yok | Raporlandı; ERP kaydı iptal edilmişse ayrıntıda yazar |
| `ERP Çift Kayıt`: ERP'de birden fazla kaydı olan fatura | Raporlandı |
| `Alan Farkı`: tutar, para birimi, müşteri kodu, tarih ya da `erp_reference` farklı | Raporlandı |
| `ERP Kaydı Yok`: serviste `Gönderildi` ya da sonrası, ERP'de kayıt yok | Raporlandı |
| `Cevap Alınamadı`: ERP bu fatura için cevap vermedi, karşılaştırılmadı | Raporlandı; cevap alınamadıkça her çalışmada yeniden yazılır ve operasyon ekranının Raporlanan bulgular bölümünde görünür |
| `ERP Karar Vermedi`: takılı fatura `NoDecisionAfterMinutes`'tan uzun aynı durumda, ERP'ye soruldu ve cevap faturayı ilerletmiyor (`none`, ya da `İşleme Alındı` faturada `received`) | Raporlandı; ERP sessiz kaldıkça pencere içinde her çalışmada, eski faturada sırası geldiğinde yeniden yazılır, karar gelince sonraki çalışma `Takılı Fatura` olarak düzeltir |

- **Aynı anda tek çalışma:** PostgreSQL advisory lock. Zamanlanmış çalışma, elle başlatma ve servisin ikinci kopyası
  aynı kilidi kullanır; kilit başkasındaysa `POST` `409` alır, zamanlanmış tur atlanır. Kilit bağlantıya bağlıdır:
  kopya çökerse veritabanı bırakır.
- **Event'le çakışma:** bir fatura düzeltilirken satırının lock'u (`SELECT … FOR UPDATE`) tutulur; event aynı lock'u
  alır, resend ise aynı satırı güncellediği için lock tutulurken bekler. Lock alındıktan sonra fatura planın gördüğü
  durumda değilse o fatura bırakılır.
- Düzeltilmeyenler hangi tarafın doğru olduğunu bilmeyi gerektirir; bu yüzden yalnızca raporlanır.
- **ERP'ye tek tek sorulan faturalar:** pencerenin dışındaki faturalar (çalışma başına en çok `MaxErpLookupsPerRun`, en uzun süredir sorulmayan önce; hiç sorulmamışsa oluşturulma zamanı sayılır) ile pencere içindeki takılı faturaların ve ERP'de iptal görünmeyen `İptal Edildi` faturaların kararı. Bir çalışmanın sorgu sayısı geçmişle büyümez; bedeli, eski faturanın hemen değil sırası gelince sorulmasıdır: bir tur, eski fatura sayısı / `MaxErpLookupsPerRun` çalışma sürer (saatte bir çalışmayla 100.000 faturada yaklaşık 10 saat; günde 240.000'den fazla fatura pencereden eskiye geçerse tur bitmez). İki tarafta da iptal edildiği görülmüş fatura yeniden sorulmaz. Her sorgu
  loga (`Reconciliation asked the ERP run=… invoice=… answer=…`) ve faturaya (`erp_checked_at`, `erp_check_result`) yazılır;
  çalışma başına özet: `Reconciliation ERP lookups run=… asked=… notFound=… unanswered=…`. ERP'nin "yok" dediği
  `Başarısız` ya da `İptal Edildi` fatura `NotFoundRecheckHours` boyunca yeniden sorulmaz; fatura bu arada değişirse (`updated_at` cevaptan
  yeniyse, örn. resend) ilk çalışmada yine sorulur. Eski `Gönderildi` fatura için "yok" `ERP Kaydı Yok` demektir ve sırası her geldiğinde raporlanır.
- **Düzeltmesi hata veren fatura:** düzeltmenin transaction'ı geri alınır, fatura değişmez, kalan düzeltmeler sürer. Fatura aynı
  türde, `Raporlandı` olarak ve ayrıntısı "Düzeltme uygulanamadı: <neden>" diye kaydedilir; bir sonraki çalışma yeniden dener.

## Ayarlar

[`appsettings.json`](../invoice-service/src/InvoiceService.Api/appsettings.json): her değerin yanında ne işe yaradığı ve
neden o değerde olduğu yazılı. Hepsi zorunludur; eksik ya da kurala aykırıysa servis açılmaz ve nedenini yazar.
Değişiklikten sonra `docker compose up -d --build invoice-service`. Docker'da ERP adresi `appsettings.Docker.json`'dadır.
`ErpWebhooks:Secret` dosyada boştur: compose ikisine de (`Webhooks:Secret` dahil) `.env`'deki `ERP_WEBHOOK_SECRET`'ı verir. `Cors:AllowedOrigins` operasyon ekranının
adresidir (`http://localhost:5100`); ekran başka bir adresten açılacaksa buraya eklenir. `Keycloak:BaseUrl`, `Keycloak:Realm` ve
`Keycloak:Audience`: token'ları veren Keycloak ve token'ın taşıması gereken `aud`; Docker'da adres `http://keycloak:8080`'dir.
`Keycloak:ClockSkewSeconds` 30: süresi dolan token'ın kabul edilmeye devam ettiği süre.

Mutabakat ayarları: `IntervalMinutes` 60, `LookbackHours` 24, `StuckAfterMinutes` 2, `UnknownEventAfterMinutes` 60,
`NoDecisionAfterMinutes` 30 (`StuckAfterMinutes`'tan küçük olamaz), `NotFoundRecheckHours` 24, `MaxErpLookupsPerRun` 10000. Metrik ayarı:
`Metrics:DatabaseReadSeconds` 15 ([İzleme](izleme.md#i̇zleme)).
Testler bunları `Reconciliation__…` ortam değişkenleriyle değiştirir (örn. aralığı 1 dk'ya çeker; `docker-compose.yml`'de geçişi var).

## Yedekleme

`invoice-db-backup` servisi veritabanının tam yedeğini (`pg_dump`) 5 dakikada bir `./backups/invoice-db` klasörüne alır, en yeni 36
dosyayı tutar (`docker-compose.yml`: `BACKUP_INTERVAL_SECONDS`, `BACKUP_KEEP_FILES`, `INVOICE_BACKUP_DIR`). Klasör veritabanı volume'ünden ayrıdır, git'e girmez, aynı
makinededir. Yarım yedek son yedek sayılmaz; fatura yokken yedek alınmaz; eski dosya yalnız yeni yedek başarılı olunca silinir.

Geri dönüş tek betiktir, ne zaman çalıştırılacağı [FELAKET-KITAPCIGI.md](FELAKET-KITAPCIGI.md)'de:

```bash
scripts/restore-invoice-db.sh
```

Betik servisleri durdurur, veritabanını boş kurar, yedeği yükler, `invoice-migrate`'i çalıştırır ([`after-restore.sql`](../scripts/after-restore.sql) ile) numara sayacını
ileri atlatır ve bekleyen faturaları gönderilmeden önce ERP'ye sorulacak hale getirir, servisleri açar. Yedek ERP'nin gerisinde kaldığı için bu iki adım ERP'de çift
fatura oluşmasını önler.

Yedek aynı makinededir, makine kaybına karşı korumaz. Yedekten sonra alınıp ERP'ye ulaşmamış fatura ve iptal isteği geri gelmez; `Serviste Yok` kayıtları yalnız raporlanır.

## İkinci instance

`docker-compose.yml`'de aynı veritabanını kullanan ikinci bir instance var (`invoice-service-2`, port `5091`, profil
`iki-kopya`); düz `docker compose up` onu başlatmaz:

```bash
docker compose --profile iki-kopya up -d --build invoice-service-2
```

`--build` gerekir: `docker compose up -d --build` profildeki bu servisi derlemez; eski imajla açılan kopya güncel kodu ve ayarları
taşımaz.
