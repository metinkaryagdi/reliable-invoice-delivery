# Fatura Entegrasyonu Staj Projesi

Bu proje, sipariş sisteminden gelen faturaları bir ERP'ye gönderen bir fatura servisidir. ERP ne kadar sorun çıkarırsa
çıkarsın **hiçbir fatura kaybolmaz ve hiçbir fatura ERP'de iki kez kaydedilmez.** Proje 26 günlük bir staj sürecinde
geliştirilmiştir; her günün teslim edilen hali bir git etiketi (tag) olarak saklanır ([Günler](#günler)).

## Bu proje ne yapar?

**Sorun.** Gerçek ortamda ERP her zaman düzgün cevap vermez. Meşgul olduğunu söyleyebilir, hata verebilir, geç cevap
verebilir; hatta hata verdiği halde faturayı kaydetmiş olabilir. Sonucu bildiren webhook'ları kaybedebilir, iki kez ya
da karışık sırada gönderebilir. Bu koşullarda bir faturayı ERP'ye "bir kez ve yalnız bir kez" ulaştırmak zordur.

**Çözüm.** Bu repoda üç uygulama ve onları çevreleyen bir altyapı bulunur:

- **Invoice Service** (ana uygulama): Faturayı alır, hemen kaydeder ve cevap verir. Faturayı ERP'ye arka planda gönderir;
  hata olursa bekleyip yeniden dener. ERP'den gelen webhook'ları doğrulayıp faturaya işler. Kendi kayıtlarını düzenli
  olarak ERP'nin kayıtlarıyla karşılaştırır (**mutabakat**); düzeltebildiği farkları düzeltir, düzeltemediklerini raporlar.
- **ERP Simulator**: Gerçek bir ERP'yi taklit eder ve sistemi sınamak için **bilerek** hata üretir.
- **Operasyon Ekranı**: Operatörün faturaları izlediği ve gerektiğinde müdahale ettiği web arayüzüdür. Operatör buradan
  faturayı yeniden gönderebilir, iptal edebilir ve mutabakatı başlatabilir.

Bu uygulamaların yanında giriş ve yetkilendirme için **Keycloak**; metrikler, alarmlar ve trace'ler için **Prometheus, Grafana,
Alertmanager ve Jaeger** çalışır.

## Nasıl çalışır?

```mermaid
flowchart LR
    S["Sipariş sistemi"] -- "1. fatura (POST)" --> IS["Invoice Service<br/>fatura ve gönderim kaydı<br/>birlikte yazılır"]
    IS -- "2. arka planda gönderir,<br/>hata olursa yeniden dener" --> ERP["ERP Simulator<br/>(bilerek hatalı)"]
    ERP -- "3. imzalı webhook<br/>alındı / onaylandı / reddedildi / iptal" --> IS
    IS -- "4. mutabakat:<br/>iki tarafı karşılaştırır" --> ERP
    OP["Operasyon Ekranı"] -- "izler, müdahale eder" --> IS
    KC["Keycloak"] -. "giriş ve yetki" .-> OP
    IS -. "metrikler ve trace'ler" .-> MON["Prometheus · Grafana<br/>Alertmanager · Jaeger"]
```

1. **Kabul:** Fatura ve onun "ERP'ye gönderilecek" kaydı (Outbox) aynı veritabanı işleminde yazılır ve isteğe hemen `202`
   cevabı döner. ERP o anda çalışmıyor olsa bile fatura kaybolmaz.
2. **Gönderim:** Arka planda çalışan worker, kuyruktaki faturayı ERP'ye gönderir. ERP meşgulse bildirdiği süre kadar bekler;
   hata verirse giderek uzayan aralıklarla 10 kez dener. Bir faturayı yeniden göndermeden önce ERP'ye "Bu fatura sende var mı?"
   diye sorar; böylece çift kayıt oluşmaz.
3. **Webhook'lar:** ERP'den gelen her webhook'un imzası doğrulanır. Tekrar gelen webhook yalnızca sayılır; sırası karışmış bir
   webhook faturanın durumunu geriye alamaz.
4. **Mutabakat:** Servis ile ERP saatte bir kez ya da operatör istediğinde karşılaştırılır. Takılı kalan, kaybolan ya da iki
   tarafta farklı görünen faturalar düzeltilir veya operatöre raporlanır.

Bir fatura sırasıyla `Bekliyor` → `Gönderildi` → `İşleme Alındı` → `Onaylandı` / `Reddedildi` durumlarından geçer. Bunların
dışında iki durum daha vardır: `Başarısız` (bütün denemeler tükenmiştir, operatör faturayı yeniden gönderebilir) ve
`İptal Edildi`.

## Sistemin verdiği garantiler

Bu garantiler, [kaos otomasyonu](docs/testler.md#kaos-otomasyonu) ile yük altında ve arızalar sürerken birlikte kontrol edilir. Denenen
arızalar şunlardır: ERP'nin çökmesi, ERP'nin yavaşlaması, ağın kopması, servisin durması, webhook'ların kaybolması, veritabanının
kaybedilmesi ve ERP sürüm geçişi.

- `202` cevabı almış hiçbir fatura kaybolmaz.
- Aynı fatura ERP'de iki kez kaydedilmez.
- Bir faturanın iptali ERP'ye faturanın kendisinden önce ulaşmaz.
- Arızalar bitip kuyruk boşaldığında takılı fatura ya da iptal kalmaz ve mutabakat temiz sonuçlanır.

## Hızlı başlangıç

Gereksinimler: Docker (Compose ile birlikte) ve bir bash kabuğu (Windows'ta Git Bash).

1. Şifre dosyasını oluşturun. Repoda hiçbir şifre tutulmaz. Aşağıdaki komut, `.env.example` dosyasındaki her satıra rastgele
   bir değer yazarak `.env` dosyasını oluşturur:

   ```bash
   awk -F= '/^[A-Z_]+=$/{ cmd = ($1=="MONITORING_COOKIE_SECRET") ? "openssl rand -hex 16" : "openssl rand -hex 24"; cmd | getline v; close(cmd); print $1"="v; next } {print}' .env.example > .env
   ```

2. Bütün servisleri başlatın:

   ```bash
   docker compose up -d --build
   ```

3. Operasyon ekranını açın: http://localhost:5100. Kullanıcı adı `operator`, şifre `.env` dosyasındaki
   `TEST_OPERATOR_PASSWORD` değeridir. Yalnızca okuma yetkisi olan kullanıcı ise `izleyici`dir (`TEST_IZLEYICI_PASSWORD`).

4. Sisteme fatura gönderin. Yük testi 5 dakika boyunca saniyede 50 fatura gönderir; faturaların ilerleyişi ekranda izlenebilir:

   ```bash
   docker compose run --rm k6
   ```

Servislerin adresleri:

| Servis | Adres |
|---|---|
| Operasyon Ekranı | http://localhost:5100 |
| Invoice Service API | http://localhost:5090 (her istek bir Keycloak token'ı ister; örnek istekler [`.http` dosyasındadır](invoice-service/src/InvoiceService.Api/InvoiceService.Api.http)) |
| ERP Simulator API (Swagger) | http://localhost:5080/swagger |
| Grafana panosu | http://localhost:3000 (`admin` / `GRAFANA_ADMIN_PASSWORD`) |
| Prometheus, Alertmanager, Jaeger | http://localhost:9090, http://localhost:9093, http://localhost:16686 (Keycloak'ta `operator` ile giriş yapılır) |
| Keycloak yönetim konsolu | http://localhost:8080 (`admin` / `KEYCLOAK_ADMIN_PASSWORD`) |

Kurulumun ayrıntıları (eski volume'lerin şifresi, migration'lar, ikinci servis kopyası) [Kurulum](docs/kurulum.md#kurulum) bölümündedir.

## Klasör yapısı

| Klasör | İçerik |
|---|---|
| [`invoice-service/`](invoice-service/) | Ana uygulama (.NET 10, PostgreSQL): Domain / Application / Infrastructure / Api katmanları ve testleri |
| [`erp-simulator/`](erp-simulator/) | Bilerek hatalı davranan ERP simülatörü (.NET 10, PostgreSQL) |
| [`operations-ui/`](operations-ui/) | Operasyon ekranı (React + TypeScript, Vite, nginx) |
| [`keycloak/`](keycloak/) | Realm tanımı: roller, client'lar ve test kullanıcıları |
| [`monitoring/`](monitoring/), [`alert-receiver/`](alert-receiver/) | OpenTelemetry Collector, Prometheus, alarm kuralları ve Grafana panosu; alarmları loga yazan alıcı |
| [`load-test/`](load-test/) | k6 yük testi |
| [`chaos/`](chaos/) | Kaos otomasyonu: arızaları yük altında oluşturur ve garantileri kontrol eder |
| [`scripts/`](scripts/) | Veritabanını yedekten geri yükleyen betik ve diğer yardımcı betikler |
| [`manual-tests/`](manual-tests/) | Her günün kontrol listesi betikleri (`gunN/`) |

## Dokümanlar

| Doküman | Ne zaman okunur? |
|---|---|
| README'nin [Teknik Detaylar](docs/README.md#teknik-detaylar) bölümü | Bir uygulamanın davranışını, endpoint'lerini ve ayarlarını ayrıntılı öğrenmek için |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Kodun yapısını öğrenmek için: katmanlar, port'lar, akışlar ve tasarım kararları |
| [SECURITY-REVIEW.md](docs/SECURITY-REVIEW.md) | Güvenlik durumunu öğrenmek için: bulgular, dereceleri ve nasıl kapatıldıkları |
| [FELAKET-KITAPCIGI.md](docs/FELAKET-KITAPCIGI.md) | Fatura veritabanı kaybedildiğinde: operatörün adım adım yapacakları |
| [ERP-GECIS.md](docs/ERP-GECIS.md) | ERP'nin v1 API'sinden v2'ye geçerken: kademeli ve geri alınabilir geçişin adımları |
