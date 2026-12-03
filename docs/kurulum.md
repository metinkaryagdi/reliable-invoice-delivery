# Kurulum

Şifreler ve secret'lar repoda değil, repo kökündeki `.env` dosyasındadır (git'e girmez). İlk kurulumda
[.env.example](../.env.example) `.env` adıyla kopyalanır ve her satıra rastgele bir değer yazılır; değeri olmayan bir satır
varken compose açılmaz.

```bash
docker compose up -d --build
```

Veritabanı şifresi volume ilk oluşturulurken yazılır. `.env`'den önce oluşturulmuş bir volume eski şifreyi (`erp` /
`invoice`) tutar; bir kez yeni şifreye çekilir (değerler `.env`'deki):

```bash
docker compose exec erp-db psql -U erp -d erp_simulator -c "ALTER USER erp PASSWORD '<ERP_DB_PASSWORD>'"
```

```bash
docker compose exec invoice-db psql -U invoice -d invoice_service -c "ALTER USER invoice PASSWORD '<INVOICE_DB_PASSWORD>'"
```

Portlar yalnızca bu bilgisayara (`127.0.0.1`) açılır; aynı ağdaki başka makineler bağlanamaz.

| Servis | Adres |
|---|---|
| ERP Simulator | http://localhost:5080 (Swagger: http://localhost:5080/swagger) |
| ERP veritabanı | `localhost:5433` — db `erp_simulator`, sahibi `erp` (`.env`'deki `ERP_DB_PASSWORD`); simülatör `erp_app` ile bağlanır (`ERP_DB_APP_PASSWORD`) |
| Invoice Service | http://localhost:5090 (Swagger: http://localhost:5090/swagger) |
| Fatura veritabanı | `localhost:5434` — db `invoice_service`, sahibi `invoice` (`.env`'deki `INVOICE_DB_PASSWORD`); servis `invoice_app` ile bağlanır (`INVOICE_DB_APP_PASSWORD`) |
| Keycloak | http://localhost:8080 (yönetim konsolu `admin`, şifre `.env`'deki `KEYCLOAK_ADMIN_PASSWORD`; realm `fatura`) |
| Operasyon Ekranı | http://localhost:5100 |
| Grafana (pano) | http://localhost:3000 (`admin`, şifre `.env`'deki `GRAFANA_ADMIN_PASSWORD`) |
| Prometheus | http://localhost:9090 (alarmlar: http://localhost:9090/alerts) |
| Alertmanager | http://localhost:9093 |
| Jaeger (izler) | http://localhost:16686 |

Prometheus, Alertmanager ve Jaeger'a Keycloak'ta giriş yapılarak ulaşılır; yalnız `fatura-operatoru` rolü geçer (önlerinde
`izleme-girisi` ve `oauth2-proxy`, [İzleme](izleme.md#i̇zleme)). Bir girişle üç adres de açılır.

Her uygulamanın yalnızca kendi veritabanının bağlantı bilgisi vardır; iki uygulama birbirine yalnızca HTTP ile ulaşır.
Şema EF Core migration'larıyla kurulur. Migration'ları uygulamalar değil, açılışta bir kez çalışıp kapanan `erp-migrate` ve
`invoice-migrate` container'ları veritabanının sahibiyle uygular; ardından uygulamanın bağlandığı kullanıcıyı (`erp_app`,
`invoice_app`) oluşturur ya da şifresini günceller ve ona yalnız satır okuma ve yazma yetkisi verir (tablo silemez, başka
veritabanına bağlanamaz). Uygulamalar bu adım bitmeden açılmaz. Compose dışında aynı adım `dotnet run --project <Api projesi> --
--migrate-only` ile çalışır (bağlantı dizesi sahibin kullanıcısıyla, `AppDatabaseUser__Password` ortamdan). Docker içinde her uygulama `appsettings.json`'ın üzerine
`appsettings.Docker.json`'ı okur (veritabanı bağlantısı ve karşı uygulamanın adresi oradadır).
