# İzleme

İki uygulama metriklerini (`System.Diagnostics.Metrics`, meter `InvoiceService` ve `ErpSimulator`) ve izlerini OpenTelemetry ile
üretir ve OTLP ile gönderir: metrikleri metrik Collector'ına (`otel-collector-metrics`, 5 saniyede bir,
`OTEL_METRIC_EXPORT_INTERVAL`), izleri iz Collector'ına (`otel-collector`). İkisi ayrı süreç ve ayrı bellek sınırıdır: izlerin yükü
metrikleri etkilemez. Metrik Collector'ı metrikleri Prometheus biçiminde sunar; Prometheus oradan 5 saniyede bir toplar (iz
Collector'ının kendi metriklerini de) ve alarm kurallarını değerlendirir, tetiklenen alarmı Alertmanager webhook ile `alert-receiver`'a
gönderir, alıcı her alarmı bir log satırı olarak yazar. Grafana panoyu Prometheus'tan gösterir. İz Collector'ı izleri örnekleyip
Jaeger'a iletir ([İzler](#i̇zler)). Hepsi `docker compose up -d --build` ile ayağa kalkar; ayarlar, kurallar ve pano
[`monitoring/`](../monitoring/) altında dosyadır.

| Dosya | İçerik |
|---|---|
| [`monitoring/otel-collector-metrics/config.yaml`](../monitoring/otel-collector-metrics/config.yaml) | Metrik Collector'ı: OTLP alımı, metriklerin Prometheus'a sunulması (`metric_expiration` 15 sn: metrik göndermeyen servisin değerleri 15 sn sonra kalkar), bellek sınırı (`memory_limiter`; container sınırı `docker-compose.yml`'da `mem_limit`); değişiklikten sonra `docker compose restart otel-collector-metrics` |
| [`monitoring/otel-collector/config.yaml`](../monitoring/otel-collector/config.yaml) | İz Collector'ı: OTLP alımı, izlerin örneklenip Jaeger'a iletilmesi, bellek sınırı (`memory_limiter`; container sınırı `mem_limit`), kendi metrikleri `:8888`; değişiklikten sonra `docker compose restart otel-collector` |
| [`monitoring/prometheus/prometheus.yml`](../monitoring/prometheus/prometheus.yml) | Toplama aralığı (5 sn), hedefler (metrik Collector'ı, `honor_labels` ile `job` servisin adıdır; iz Collector'ının kendi metrikleri, `job=otel-collector`), Alertmanager adresi |
| [`monitoring/prometheus/alert-rules.yml`](../monitoring/prometheus/alert-rules.yml) | Yedi alarmın eşiği, süresi ve açıklaması; değişiklikten sonra `docker compose restart prometheus` |
| [`monitoring/alertmanager/alertmanager.yml`](../monitoring/alertmanager/alertmanager.yml) | Bütün alarmlar alıcıya; çözülen alarm da bildirilir |
| [`monitoring/grafana/`](../monitoring/grafana/) | Veri kaynağı ve pano provisioning'i, pano (`dashboards/fatura-servisi.json`) |
| [`monitoring/izleme-girisi/`](../monitoring/izleme-girisi/) | Prometheus, Alertmanager ve Jaeger'ın önündeki nginx: her istek `oauth2-proxy`'ye sorulur (Keycloak'ın `izleme-girisi` client'ı, yalnız `fatura-operatoru`), araçların `Access-Control-*` başlıkları silinir. oauth2-proxy'nin ayarları `docker-compose.yml`'da. Script'ler bu client'tan alınmış token'ı `Bearer` ile gönderir (`manual-tests/gun21/_common.ps1`, `Get-AuthCodeTokens`) |

## Metrikler

Adlar Prometheus'ta görünen haliyledir (OpenTelemetry adı noktalıdır: `erp.send.attempts` → `erp_send_attempts_total`).

| Metrik | Tür | Ne ölçer |
|---|---|---|
| `invoices_created_total` | counter | Oluşturulan fatura (fatura ve Outbox kaydı yazıldığında) |
| `erp_send_attempts_total{result}` | counter | ERP'ye gönderim denemeleri; `result`: `accepted`, `busy` (429), `server_error` (5xx), `timeout`, `unreachable`, `already_exists` (sorulunca ERP'de bulundu, POST yapılmadı). Daha önce denenmiş faturada ERP'ye sorulan soru cevapsız kalırsa deneme `timeout` / `unreachable` sayılır |
| `erp_send_duration_seconds` | histogram | ERP'ye fatura POST'unun süresi (sıra beklemesi hariç) |
| `erp_send_pace_wait_seconds` | histogram | Hız sınırında POST'un sırasını beklediği süre |
| `outbox_queued` | gauge | Kuyruktaki fatura (`erp_outbox` `Bekliyor`); özetteki `queuedCount` ile aynı sorgu |
| `outbox_oldest_wait_seconds` | gauge | Kuyruktaki en eski faturanın bekleme süresi; kuyruk boşken 0 |
| `invoices_by_status{status}` | gauge | Durum başına fatura |
| `invoices_stuck` | gauge | Takılı fatura (özetteki tanım) |
| `erp_webhooks_received_total{result}` | counter | Gelen haberler; `result`: `processed` (İşlendi), `waiting` (Bekliyor), `ignored` (Yok Sayıldı), `401`, `503`. Tekrar gelen haber ilk gelişinde sayılır |
| `reconciliation_runs_total{status}` | counter | Biten mutabakat çalışmaları; `status`: `Tamamlandı`, `Başarısız` |
| `reconciliation_duration_seconds` | histogram | Mutabakat çalışmalarının süresi |
| `reconciliation_findings_total{type}` | counter | Mutabakat bulguları, türe göre |
| `reconciliation_last_completed_time_seconds` | gauge | En son `Tamamlandı` çalışmanın bitiş zamanı (Unix saniye); hiç tamamlanan yoksa değer yok |
| `erp_simulator_invoice_requests_total{behavior}` | counter | Simülatörde davranış seçilen fatura istekleri, davranışa göre |
| `erp_simulator_rate_limited_total` | counter | Simülatörde hız sınırından 429 alan istekler (davranış seçilmeden) |

- **Veritabanından okunanlar** (`outbox_*`, `invoices_by_status`, `invoices_stuck`, `reconciliation_last_completed_time_seconds`):
  Invoice Service bunları okur (özet API'sinin tek snapshot sorgusu ve son tamamlanan çalışma), bellekte tutar ve sonraki okumadan
  önce `Metrics:DatabaseReadSeconds` (15) saniye bekler; her gönderim son okumayı taşır, veritabanına gitmez. Her okuma loga yazılır:
  `Metrics read from the database queued=… oldestQueuedSeconds=… stuck=… lastCompletedRun=…`. Okuma hata verirse bu metriklerin
  değeri olmaz (eski değer gösterilmez).
- Sayaçların her etiket değeri açılışta 0 ile başlar (örn. `result="401"` hiç 401 gelmeden de vardır).

## Pano

Grafana'da tek pano: **Fatura Servisi** (ana sayfa; 5 saniyede bir yenilenir). Saniyedeki gönderim (son 1 dakikanın ortalaması),
gönderim sonuçlarının dağılımı, ERP cevap süresi p50 / p95, kuyruk uzunluğu ve en eski bekleme, takılı fatura, haber sonuçları,
son başarılı mutabakattan beri geçen süre, mutabakat çalışmaları, çalışma süresi ve bulgular. İki servis kopyası çalışırken
veritabanından okunan değerler `max()`, sayaçlar `sum()` ile alınır.

## Alarmlar

| Alarm | Koşul ([`alert-rules.yml`](../monitoring/prometheus/alert-rules.yml)) |
|---|---|
| `KuyruktaUzunBekleyenFatura` | Kuyruktaki en eski faturanın bekleme süresi 5 dakika boyunca 15 dakikanın üzerinde |
| `TakiliFaturaCok` | Takılı fatura 10 dakika boyunca 50'nin üzerinde |
| `ErpyeUlasilamiyor` | Son 5 dakikadaki gönderim denemelerinin yarısından fazlası `timeout` ya da `unreachable` |
| `BasariliMutabakatYok` | En son `Tamamlandı` çalışma 2 saatten eski |
| `CokSayida401` | Son 5 dakikada 20'den fazla haber 401 |
| `MetrikToplanamiyor` | Invoice Service'in ya da ERP Simulator'ın metrikleri Prometheus'ta 1 dakika boyunca yok; servis başına ayrı alarm. Servis durduktan sonra bildirim yaklaşık 1,5-2 dakikada gelir (metrik Collector'ının 15 sn'si, değerlendirme aralığı, `for` ve Alertmanager'ın beklemesi). İz Collector'ının reddi bunu tetiklemez |
| `CollectorIzReddediyor` | İz Collector'ı son 5 dakikada gelen span'leri reddetti (bellek sınırı, `otelcol_receiver_refused_spans_total`); yalnız ret sayacına bakar, servisin durmasıyla karışmaz. Son retten 4-5 dakika sonra çözülür |

Her alarmın açıklamasında sorun ve operasyon ekibinin ilk yapacağı iş yazar. Bildirimler alıcının logunda:
`docker compose logs -f alert-receiver` (`Alert status=firing alertname=… summary="…" description="…"`; koşul kalkınca
`status=resolved`).

## İzler

HTTP istekleri, HttpClient çağrıları ve veritabanı sorguları (Npgsql) kendiliğinden izlenir; aşağıdaki span'leri uygulamalar
kendisi açar. Bir faturanın yolculuğu, worker kaydı kuyruktan ilk aldığında başlayan tek trace'tir; oluşturma isteği kendi
trace'idir:

| Adım | Span |
|---|---|
| Faturanın oluşturulması (ayrı trace) | `POST /api/v1/invoices/` (Invoice Service), `invoice.number` |
| Kuyrukta bekleme (faturanın trace'inin ilk span'i) | `outbox.queue_wait`: başlangıcı faturanın oluşturulma anı, bitişi kaydın kuyruktan ilk alınması (geriye tarihli), `outbox.queue_wait_seconds` |
| Worker'ın kaydı alması | `outbox.claimed` (her denemede; `outbox.queue_wait_seconds`: kaydın zamanı geldikten alınmasına kadar) |
| Her gönderim denemesi | `outbox.attempt`: `outbox.attempt` (deneme numarası), `outbox.outcome` (`Sent` / `Retry` / `Failed`), `outbox.wait_seconds` (sonraki denemeye kadar), `outbox.check`, `erp.http_status`; başarısız deneme hata olarak işaretlenir |
| Hız sınırında bekleme | `erp.pace_wait` |
| Simülatördeki işlem | `POST /api/v1/invoices/` (ERP Simulator), `simulator.outcome` (seçilen davranış) |
| Simülatörden gelen haberler | `webhook.send` (ERP Simulator) → `POST /api/v1/erp-webhooks` (Invoice Service), `erp_event.status`; haber uygulanınca span'e olay eklenir: `erp event stored` ya da fatura Gönderildi olunca deneme span'inde `erp event applied-after-send` |
| Mutabakatın düzeltmesi | `reconciliation.fix`: `reconciliation.finding_type`, `reconciliation.fix` (düzeltme türü), `invoice.status` (faturanın yeni durumu) |
| Operatörün yeniden gönderimi | `invoice.resend`: `operator.action` (`Resend` / `BulkResend`); ardından denemeler 1'den başlar |

- **Bağlam:** zamanın koptuğu iki yerde W3C traceparent saklanır: `erp_outbox.trace_parent` (kaydın ilk alındığı denemede, ERP
  çağrılmadan önce) ve simülatörün `webhook_deliveries.trace_parent` (event planlanırken). Haber isteğinde `traceparent` header'ıyla
  gider.
- **Faturanın izini bulmak:** Jaeger'da (http://localhost:16686) Service `invoice-service`, Tags `invoice.number=FTR-000123`; iki trace
  çıkar: faturanın trace'i (`outbox.queue_wait` ile başlar) ve oluşturma isteği (`POST /api/v1/invoices/`).
- **Loglar:** iki uygulamanın her log satırının sonunda o anki `trace_id=` yazar (span dışında `trace_id=-`); bir faturanın iki
  servisteki satırları `docker compose logs invoice-service erp-simulator | Select-String trace_id=<trace_id>` ile bulunur
  (`trace_id`, faturanın `ERP send start` satırından alınır; `Invoice queued` satırı oluşturma isteğinin trace_id'sini taşır).
- **Worker'ların sorguları kaydedilmez:** iki uygulamada sampler, hiçbir istek ya da adım altında olmayan veritabanı / HTTP
  çağrısını (worker'ların kuyruk sorguları, metrik okumaları, zamanlanmış mutabakatın sorguları) kaydetmez; bu izler Collector'a
  gelmez. Elle başlatılan mutabakatın sorguları, başlatan isteğin izinde kaydedilir.
- **Örnekleme:** uygulamalar kaydettikleri izleri gönderir; hangilerinin saklanacağına Collector karar verir (tail sampling,
  [`config.yaml`](../monitoring/otel-collector/config.yaml)). Karar, trace'in ilk span'i geldikten 2 dakika sonra bütün yolculuğa
  birlikte uygulanır; faturanın trace'inde bu süre kaydın kuyruktan ilk alınmasıyla başlar:

  | Trace | Saklanır mı |
  |---|---|
  | 1. ya da 2. denemede gönderilen fatura | `sampling_percentage` kadarı (%10) |
  | En az 3 kez denenen fatura | Hepsi |
  | Gönderilmemiş fatura (Başarısız, ya da karar anında henüz gönderilmemiş) | Hepsi |
  | Oluşturma isteği (gönderim içermez) | Hepsi |
  | Fatura numarası taşımayan (faturayla ilgisi olmayan istekler) | Hiçbiri |

  Karar süresi yetmezse henüz gönderilmemiş fatura saklanır: sorunlu fatura kaybolmaz, sorunsuz oranı %10'un üstüne çıkar. Karar
  verildikten sonra gelen span'ler (geç haberler, sonraki denemeler, mutabakatın düzeltmesi) aynı karara uyar. Kaç trace'in
  saklanıp atıldığı iz Collector'ının kendi metriklerinde (Prometheus'ta `job="otel-collector"`):
  `otelcol_processor_tail_sampling_global_count_traces_sampled_total{sampled="true"|"false"}`.
- **Saklama:** Jaeger izleri bellekte tutar; varsayılan ayarıyla en fazla 100.000 trace, sınır dolunca en eskileri silinir. Jaeger
  yeniden başlayınca bütün izler gider. Collector kararını bekleyen izleri bellekte tutar; Collector yeniden başlarsa onlar da gider.
- **İz Collector'ının belleği:** `memory_limiter` heap'i 1 saniyede bir ölçer; 1.200 MiB'ı (`limit_mib` 1600 − `spike_limit_mib` 400)
  geçince gelen veriyi reddeder, altına inince yeniden kabul eder. Container'ın sınırı 2.048 MiB'tır (`mem_limit`); `limit_mib`
  bunun altında tutulur ki Collector öldürülmeden önce veri reddetsin. Biri değişirse diğeri de değişmelidir. Ret
  `CollectorIzReddediyor` alarmını tetikler; metrikler ayrı Collector'da olduğu için etkilenmez.
