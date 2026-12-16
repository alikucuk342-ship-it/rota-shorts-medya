Tarih: 2026-12-16

# Üretim önerileri (haftalık analizden — dönem 09.12–15.12.2026)

Not: Bu dönemde YouTube'da 6 Short yayınlandı. Bunların 3'ü pipeline'dan (Mısır, Maldivler, Hudson), 3'ü pipeline dışından (Baarle, Elbrus 56 sn, Hazar). Kaydırılmama oranı belirgin yükseldi: kanal toplamı %41,5'ten %52,0'a. İzlenme tavanı (~1.300) ise değişmedi. Kısa formattaki Maldivler akışta yayılmadı (73 izlenme). Örnek küçük; her maddede güven düzeyi var. TikTok verisi toplanmıyor. KONU KURALI (her video tek bir yer), doğruluk ve kaynak kuralları aynen geçerli.

- [Muhtemel] **4. saniyede görüntü değişsin (U5).** 4 videonun 4'ünde tutma 4. saniyeden 8. saniyeye 24–33 puan düşüyor: Mısır 102'den 78'e, Hudson 105'ten 75'e, Baarle 101'den 71'e, Elbrus 104'ten 71'e. Yeni format bu düşüşü azaltmadı. İkinci cümle başlarken (en geç 4,5. saniyede) ekranda yeni bir görsel olay olsun: yakınlaştırma, karşılaştırma çubuğu ya da yeni bir etiket. 0–6. saniye arasında aynı sabit kare kalmasın. Maldivler'de 0–6. saniye arasındaki kareler aynıydı.
- [Kesin, tek video] **Rakam 3. saniyeden önce ekranda olsun (U4).** Üst yazısız Maldivler'de kancadaki "1,5 metre" ilk 6 saniyede yalnızca altyazıda geçti. Hudson'da ise "Türkiye'den büyük!" etiketi 3,5. saniyede, alan çubukları 6. saniyede ekrandaydı. Kancada rakam varsa bu rakam etiket ya da sayaç olarak en geç 3. saniyede görünsün.
- [Tahmin] **Yer ilk karede büyük görünsün.** Maldivler'in ilk karesinde ekranın çoğu boş bej, adalar küçük noktalar. Video akışta yayılmadı. Yerin şekli ilk karede ekranın en az üçte birini kaplasın; küçük ada ve şehirlerde harita yakınlaştırılsın.
- [Tahmin, 1 video] **Türkiye karşılaştırması 2. cümlede kalsın.** Haftanın en iyi iki videosu, yer adıyla açılan ve rakam/karşılaştırma kancası kullanan pipeline videoları oldu: Mısır %65,7 ve Hudson %55,7 kaydırılmama. Hudson'da Türkiye karşılaştırması 2,1. saniyede geliyor. Karşılaştırma doğal ve doğrulanmış olduğunda ikinci cümleye konsun; zorlama karşılaştırma yapılmasın.
- [Muhtemel] **Başlıkta yer adı kuralı (U3) sürsün.** Haftanın en düşük iki kaydırılmama oranı, başlığı yer adıyla başlamayan pipeline dışı videolarda: "Ön kapının evin ülkesini belirlediği kasaba mı?" %37,8 ve "Avrupa'nın en yüksek dağı Mont Blanc değil mi?" %43,1.

## Yol haritasından bu partiye (2026-12-16 — ayrıntı: analiz/yol-haritasi.md)
- U1 (uygulandı, kalıcı): Sahne arası boşluk 0,35 sn (GAP_SCENE). Her videoda silencedetect=n=-35dB:d=0.5 ile kuyruk dışında sessizlik olmadığını doğrula.
- U2 (uygulandı, kalıcı): İlk sahne desk değil. İlk karede yerin haritası olur, yer vurgulu ve adı etiketli. Yer ekranın en az üçte birini kaplar. Son sahne açılış kadrajına döner (loop).
- U3 (uygulandı, kalıcı): Yer adı başlığın ilk 40 karakterinde ve ilk cümlede geçer.
- U4 (kısmen uygulandı): Kancadaki rakam ya da karşılaştırma en geç 3. saniyede ekranda olur. Üst yazısı olmayan videolarda rakam etiket ya da sayaçla gösterilir.
- U5 (yeni): En geç 4,5. saniyede yeni bir görsel olay olur (yakınlaştırma, çubuk ya da etiket).
- D1 ve D3: Üretim bitti, ölçüm sürüyor (karar 2026-12-30). 25–31 Aralık partisinde bu iki deneyi uygulama ve "D1-…" / "D3-…" kodlarını yazma. Geçiş kuralı: süre 40–55 sn, üst kanca yazısı YOK (varsayılan tasarım).
- **TARİH DEĞİŞİKLİĞİ (Ali onayı, 2026-12-16): Bu parti 6 video ve 26–31.12.2026 tarihlerini kapsar.** 25.12 dolu: `youtube-bekleyen/2026-12-25/` klasöründe Lesotho yeniden yüklemesi var. O klasöre ve hafta.json'daki 25.12 satırına dokunma. Aynı güne ikinci video koyma. parti-hazir.json'daki `tarihler` 26–31.12, `video_sayisi` 6 olur.
- D2-soru deneyi (başlangıç 26.12.2026, bu parti): Partideki 6 videonun 4'ünde (`D2-soru`) son cümle izleyiciye o yerle ilgili, tek kelimeyle cevaplanabilecek bir soru sorar (kalıp: "Sence hangisi daha büyük: <yer> mi, <karşılaştırılan> mı?"; iki seçenekten biri doğru cevap olmalı). Aynı soru kapanıştaki `cta` kutusunda yazılı olur. Sorunun cevabı doğrulanmış olmalı ve videonun konusu olan yerle ilgili olmalı. Diğer 2 videoda (`D2-yok`) mevcut kapanış kalır. Soru olan ve olmayan videoları günlere dönüşümlü dağıt.
- Kayıt kuralı: meta.json'a `"deney": "D2-soru"` ya da `"D2-yok"` yaz. analiz/yayin-gunlugu.csv satırının sonuna `;D2-soru` ya da `;D2-yok` ekle (6. sütun).
- Konu ve seri: Pipeline dışından yayınlanan Grönland, Baarle, Elbrus (56 sn) ve Hazar Denizi "yapıldı" sayılır. Fransa saat dilimleri gizlide. Tuhaf Sınırlar'ın bir sonraki bölümü **#6** olacak.
