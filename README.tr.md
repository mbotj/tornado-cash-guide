# Tornado Cash verileri nasıl okunur?

[Tornado Cash verileri nasıl okunur?](data-guide/README.tr.md)

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md)

Cüzdan bağlamadan işlem makbuzlarını, TORN transfer hacmini ve DAO oylamalarını inceleyin.

**[Tornado Cash verileri nasıl okunur? ↗](https://tornadocash.vip/guides/tr/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)** · [Telegram](https://t.me/SBWBOT) · [@duyuesheng](https://t.me/duyuesheng)

## Tornado Cash veri merkezi

Bu bağımsız topluluk rehberi resmî değildir. Herkese açık verileri cüzdan bağlamadan inceleyebilirsiniz.

- [Panelim](https://tornadocash.vip/center/tr/dashboard/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) bölümünde görmek istediğiniz başlıkları seçin. Örnek verilerle denemek için [Deneme modu](https://tornadocash.vip/center/tr/demo/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) bölümünü açın.
- [TORN fiyatı](https://tornadocash.vip/center/tr/price/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) ve [Ağ geçmişi](https://tornadocash.vip/center/tr/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) bölümlerinde aynı tarihleri karşılaştırın. Fiyat değişimi tek başına etkinlikteki değişimi açıklamaz.
- [Teklif takibi](https://tornadocash.vip/center/tr/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) sayfasında teklif numarasını kontrol edin. [Oylama takvimi](https://tornadocash.vip/center/tr/calendar/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) bölümünden son tarihi kaydedin. Süre uzatılırsa takvim kaydını güncelleyin.
- Duyurular için [Topluluk haberleri](https://tornadocash.vip/center/tr/news/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) bölümüne bakın. Veriler eski görünüyorsa [Hizmet durumu](https://tornadocash.vip/center/tr/status/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) sayfasında gecikme ve düzelme zamanlarını kontrol edin.
- [Alan adı kontrolü](https://tornadocash.vip/center/tr/security/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) bölümüne yalnızca herkese açık alan adını girin. [Sözleşme dizini](https://tornadocash.vip/center/tr/contracts/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) sayfasında ağı ve adresin tamamını karşılaştırın. Eşleşme güvenliği garanti etmez.

### Rakamları yorumlama

[Protokol raporları](https://tornadocash.vip/center/tr/reports/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide) bölümündeki tarihleri kontrol edin. Dönemler yaklaşık olarak son 1, 7 ve 30 günü kapsar. Kısmi veriler daha kısa bir döneme ait olabilir. Eksik değer, sonucun bilinmediği anlamına gelir.

Örneğin toplam sayaç 1.200’den 1.218’e çıkarsa 18 yatırma işlemi yapılmıştır. Bir kişi birden fazla işlem yapabilir. Rakamlar protokolün farklı arayüzlerindeki etkinliği kapsar ve çekim sayısı tahminleri içerir. Siteyi kaç kişinin kullandığını göstermez.

## [İşlem sorgulama](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

İşlemin yapıldığı ağı seçin. Makbuz yoksa işlem bekliyor olabilir veya yanlış ağı seçmiş olabilirsiniz. Blok numarasını aynı ağın blok gezgininde doğrulayın.

## [TORN transfer hacmi](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide#torn-flow)

A, B’ye 10 TORN gönderir. B aynı tutarı C’ye aktarır. İki transferin toplam hacmi 20 TORN olur. B’nin bakiyesi değişmez.

### Hesaplama örneği

| | A | B | C |
|---|---:|---:|---:|
| A → B | −10 | +10 | 0 |
| B → C | 0 | −10 | +10 |
| Δ TORN | −10 | 0 | +10 |

Bu iki transferde üç adres yer alır. Üçünü de aynı kişi yönetebilir. Adres sayısından siteyi kaç kişinin kullandığı anlaşılamaz.

## [DAO teklifleri](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Oylama bittiğinde teklif numarasını ve son tarihi kontrol edin. Uygulama kaydına ayrıca bakın. Kabul edilen teklif henüz uygulanmamış olabilir.

## [Tanılama](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Grafik düz görünüyorsa etkinlik olmadığı sonucuna varmadan önce son güncelleme saatini ve blok yüksekliğini kontrol edin.

> Bağımsız topluluk rehberi. Kurtarma ifadenizi, özel anahtarınızı veya Tornado Note bilginizi asla paylaşmayın.

## İki paneldeki toplamlar neden farklı?

Aynı ağı ve UTC zaman aralığını karşılaştırın. Son 24 saat ile bugünün başlangıcından bu yana geçen süre farklıdır. Son eşitlenen bloğu kontrol edin. Eksik veriyi sıfır saymayın.

[Ağ geçmişi ↗](https://tornadocash.vip/center/tr/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)
