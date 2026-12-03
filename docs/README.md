# Teknik Detaylar

Bu klasördeki dokümanlar her uygulamanın davranışını, endpoint'lerini ve ayarlarını ayrıntılı olarak anlatır. Baştan sona okunması gerekmez;
bir konuya bakmak istediğinizde aşağıdaki listeden ilgili başlığa gidebilirsiniz.

- [Kurulum](kurulum.md#kurulum)
- [ERP Simulator](erp-simulator.md#erp-simulator): [endpoint'ler](erp-simulator.md#endpointler), [davranışlar](erp-simulator.md#davranışlar), [hız sınırı](erp-simulator.md#hız-sınırı), [webhook'lar](erp-simulator.md#webhooklar)
- [Invoice Service](invoice-service.md#invoice-service): [veri](invoice-service.md#veri), [endpoint'ler](invoice-service.md#endpointler), [kimlik doğrulama](invoice-service.md#kimlik-doğrulama), [Outbox Worker](invoice-service.md#outbox-worker), [ERP webhook'ları](invoice-service.md#erp-webhookları), [mutabakat](invoice-service.md#mutabakat), [yedekleme](invoice-service.md#yedekleme)
- [Operasyon Ekranı](operasyon-ekrani.md#operasyon-ekranı)
- [İzleme](izleme.md#i̇zleme): [metrikler](izleme.md#metrikler), [alarmlar](izleme.md#alarmlar), [trace'ler](izleme.md#i̇zler)
- [Testler](testler.md#testler): [entegrasyon testleri](testler.md#entegrasyon-testleri), [yük testi](testler.md#yük-testi), [kaos otomasyonu](testler.md#kaos-otomasyonu)
- [Günler](gunler.md#günler)

Ayrı dokümanlar:

- [ARCHITECTURE.md](ARCHITECTURE.md): kodun yapısı, katmanlar, port'lar, akışlar ve tasarım kararları
- [SECURITY-REVIEW.md](SECURITY-REVIEW.md): güvenlik bulguları, dereceleri ve nasıl kapatıldıkları
- [FELAKET-KITAPCIGI.md](FELAKET-KITAPCIGI.md): fatura veritabanı kaybedildiğinde operatörün adım adım yapacakları
- [ERP-GECIS.md](ERP-GECIS.md): ERP'nin v1 API'sinden v2'ye kademeli ve geri alınabilir geçiş
- [results/](results/): bu dokümanlardaki ölçümlerin komutları ve sonuçları
