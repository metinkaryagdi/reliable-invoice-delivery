# ERP Simulator

.NET 10, ASP.NET Core Minimal API, kendi PostgreSQL veritabanı (`erp-db`).

## Endpoint'ler

| Endpoint | Davranış |
|---|---|
| `POST /api/v1/invoices` | Body: `invoiceNumber`, `customerCode`, `amount`, `currency`, `invoiceDate`. Saniyede en fazla 20 istek kabul edilir ([Hız sınırı](#hız-sınırı)); kabul edilen istek seçilen davranışa göre cevap verir (aşağıda) ve cevabı 50–200 ms sonra döner. Eksik/geçersiz alan `400`; tutarda virgülden sonra en fazla iki basamak. |
| `GET /api/v1/invoices/{invoiceNumber}` | `200` + `registered`, `erpReference` (ilk kayıt), `recordCount`, `records[]`, `decision` (`none` / `received` / `approved` / `rejected`; fatura iptal edildiyse `cancelled`), `reason` (yalnızca `rejected`), `decided_at`, `cancelReference` ve `cancelled_at` (fatura iptal edildiyse). Karar ilk kaydın event'lerinden türetilir; event'i hiç gönderilmemiş olsa bile zamanı gelince görünür. Kayıt yoksa `404`. Hata üretmez. |
| `POST /api/v1/invoices/{invoiceNumber}/cancel` | Faturayı iptal eder; kaydedilen iptal `invoice.cancelled` planlar, iptalden sonraya planlı karar ve haberler `Skipped` olur ([Webhook'lar](#webhooklar)). Kayıtlı olmayan fatura `404`, reddedilmiş fatura `409`. Bir fatura bir kez iptal edilir: aynı iptal tekrar gelirse yeni kayıt açılmaz, `202` + ilk iptalin referansı döner (`cancellations` tablosunda fatura numarası unique). Bu üç durumda davranış seçilmez. Yeni bir iptal fatura POST'uyla aynı hız sınırından ve aynı davranışlardan geçer (`Success`, `Busy`, `ServerError`, `SaveThenError`, `LateResponse`); cevap `202` + `cancelReference` (`IPT-00000001`). |
| `GET /api/v1/invoices?from=…&to=…&page=1&pageSize=100` | `receivedAt`'i `[from, to)` içinde kalan kayıtlar, `(receivedAt, id)` sıralı ve sayfalı: `{page, pageSize, totalCount, items[]}`; iptal edilen kayıtta `cancelReference` da gelir. `from` ve `to` zorunlu, `from < to`; `pageSize` en çok 500 (üstü `400`). Çift kayıtlar ayrı satırdır. |

```json
POST /api/v1/invoices
{ "invoiceNumber": "INV-2026-0001", "customerCode": "C-001", "amount": 1250.50, "currency": "TRY", "invoiceDate": "2026-09-29" }

202 Accepted
{ "erpReference": "ERP-00000001", "invoiceNumber": "INV-2026-0001", "receivedAt": "2026-09-29T07:00:00+00:00" }
```

## Yeni sürüm (`/api/v2`)

`POST`, `GET` (tek fatura ve liste) ve `POST …/cancel`, v1 ile aynı kayıtlar üzerinde, aynı hız sınırı ve davranışlarla çalışır. Farklar:

- **Tutar:** kuruş cinsinden tam sayı olarak alınır ve verilir (`amountKurus`); ondalık değer `400`.
- **Aynı numara:** ikinci kez gönderilirse yeni kayıt açılmaz, `202` ile mevcut kayıt döner; içerik farklı olsa da. Numara v1 ile alınmış olabilir. Davranış seçilmez.
- **Haberler:** v2 ile alınan faturanın haberleri yeni biçimdedir ([Webhook'lar](#webhooklar)).

**v1'i kapatma:** `Simulator:V1Enabled=false` iken v1'in her ucu `410` döner (`API version closed`), hız sınırından düşmez. Aldığı faturaların haberleri gönderilmeye devam eder. Sırası: [ERP-GECIS.md](ERP-GECIS.md).

## Davranışlar

Geçerli POST için aşağıdaki davranışlardan biri seed'li rastgele seçimle seçilir (aynı seed + aynı istek sırası = aynı
dizi; yeniden başlayınca dizi baştan başlar). Oranlar gerçek yüzdedir:

| Davranış | Varsayılan oran | Cevap | Fatura kaydedilir mi |
|---|---|---|---|
| `Success` | %60 | `202` + ERP referansı | Evet |
| `Busy` | %15 | `429` + `Retry-After` (5–30 sn; saniye ya da HTTP-date, `RetryAfterFormat`) | Hayır |
| `ServerError` | %10 | `500` | Hayır |
| `SaveThenError` | %5 | `500` | Evet |
| `LateResponse` | %10 | 30 sn bekleyip `202` | Evet (önce kayıt, sonra gecikme) |

Çift kayıt varsayılan olarak engellenmez: kaydeden bir davranış seçilirse aynı fatura numarası tekrar kaydedilebilir.
`IdempotentInvoices` açılırsa aynı numara ikinci kez kaydedilmez (aşağıda).

## Hız sınırı

- `POST /api/v1/invoices` için bütün istemcilere ortak tek bir token bucket vardır (`RateLimit:PermitsPerSecond`, 20). Bucket her
  saat saniyesinin başında yeniden dolar; bu yüzden hiçbir saniyede 20'den fazla istek kabul edilmez. Sınırı aşan istek davranış
  seçilmeden `429` + `Retry-After: 1` alır ve kaydedilmez.
- İki 429 logda ayrı yazılır: hız sınırı `Invoice request rejected status=429 reason=rateLimited`, `Busy` davranışı
  `ERP request #… behavior=Busy status=429 reason=busy`.
- Kabul edilen her istek 50–200 ms (rastgele, `Simulator:ProcessingMin/MaxMilliseconds`) işlenir: davranış uygulanır, kayıt ve log
  satırı isteğin geldiği anda yazılır, cevap bu süre dolunca döner. Log satırında `processing=<ms>ms` yazar. Süre seed'li davranış
  dizisini değiştirmez.

## Webhook'lar

Kaydedilen her fatura için iki event planlanır ve faturayla aynı transaction'da `webhook_deliveries` tablosuna yazılır:
önce `invoice.received` (kayıttan 2–10 sn sonra), sonra `invoice.approved` (%80) ya da `invoice.rejected` (%20, `reason`
ile; 2–20 sn sonra). Arka plandaki gönderici zamanı gelen event'i Invoice Service'in `POST /api/v1/erp-webhooks`
adresine gönderir. Biçim faturanın alındığı sürüme bağlıdır (faturanın `api_version` kolonu): v2 ile iptal edilen v1 faturasının haberi v1 biçimindedir.

```json
{ "schema": "erp.invoice-event.v2", "id": "evt-…", "type": "invoice.rejected", "occurredAt": "2026-11-06T07:00:00+00:00",
  "invoice": { "number": "FTR-000001", "erpReference": "ERP-00000001" }, "reason": "Vergi numarası geçersiz" }
```


- Body: `event_id`, `event_type`, `invoice_number`, `erp_reference`, `occurred_at`, `invoice.rejected`'de `reason`.
- İmza: `X-Erp-Signature` = `HMAC-SHA256(secret, "{X-Erp-Timestamp}.{raw body}")`, küçük harfli hex; timestamp Unix saniye.
- 5 sn içinde 2xx gelmezse aynı event, bir önceki gönderimin başlangıcından 5, 10, 20, 40 ve 80 sn sonra en fazla 5 kez
  daha gönderilir (retry); sonra `Failed`.
- Bilerek çıkarılan sorunlar (oranlar birbirinden bağımsız): çift gönderim (duplicate, %10), sıra karışması (order mix, %15),
  kayıp karar (lost decision, %5), sahte event (fake, %5, yanlış secret), eski event (replay, %5, 10 dk önceki timestamp).
  Fake ve replay 4xx ile reddedilince tekrar gönderilmez.
- Event'ler, planlandıkları isteğin W3C traceparent'ını saklar (`trace_parent`) ve gönderilirken `traceparent` header'ıyla
  taşır: event faturanın trace'inde görünür ([İzler](izleme.md#i̇zler)).
- **İptal:** iptal kaydıyla aynı transaction'da aynı fatura numarasının iptalden sonraya planlı event'leri `Skipped` olur ve
  `invoice.cancelled` planlanır (2–10 sn sonra). Bu event imzalıdır; çift gönderim ve kayıp karar oranlarından geçer. Sıra
  karışması çekilirse ve gelecek bir onay varsa, iptalden hemen önce verilmiş yeni bir `invoice.approved` iptal haberinden sonra
  gönderilir. Planlanmış red hiçbir durumda gönderilmez; iptal kaybolduysa sıra karışması uygulanmaz.

## Ayarlar

[`appsettings.json`](../erp-simulator/src/ErpSimulator.Api/appsettings.json) ve
[`appsettings.Docker.json`](../erp-simulator/src/ErpSimulator.Api/appsettings.Docker.json): her değerin yanında ne işe
yaradığı ve neden o değerde olduğu yazılı. Hepsi zorunludur, kodda varsayılan yoktur; eksik ya da kurala aykırıysa
uygulama açılmaz ve nedenini yazar (ör. oranların toplamı 100 değilse gelen toplam). Değişiklikten sonra
`docker compose restart erp-simulator`.

- **`IdempotentInvoices`** (varsayılan `false`): `true` iken aynı fatura numarasıyla gelen istekler sırayla işlenir ve
  numara kayıtlıysa yeniden kaydedilmez: içerik aynıysa mevcut referansla `202` (`behavior=Duplicate`), farklıysa `409`.
  Kontrol ve kayıt, numaradan üretilen PostgreSQL advisory lock'u altında yapılır; unique index eklenmedi, çünkü eski
  çift kayıtlar silinmez ve ayar geri kapatılabilir.
- `Success` 100, hata oranlarının hepsi 0 ise ERP Simulator kusursuz bir ERP gibi davranır.
- `RateLimit:PermitsPerSecond` (20) ve `Simulator:ProcessingMinMilliseconds` / `ProcessingMaxMilliseconds` (50 / 200): hız sınırı ve
  işlem süresi ([Hız sınırı](#hız-sınırı)).

Tek seferlik değişiklik ortam değişkeniyle de yapılabilir (toplam yine 100 olmalı):

```powershell
$env:Simulator__Rates__Success=0; $env:Simulator__Rates__Busy=100; $env:Simulator__Rates__ServerError=0; $env:Simulator__Rates__SaveThenError=0; $env:Simulator__Rates__LateResponse=0; docker compose up -d --force-recreate erp-simulator
```
