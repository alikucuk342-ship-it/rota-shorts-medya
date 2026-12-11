Tarih: 2026-12-11

# Üretim önerileri (haftalık analizden — dönem 02.12–08.12.2026)

Not: Bu analiz Çarşamba yerine Cuma (11.12) çalıştı. Dönem, son tamamlanan Çarşamba–Salı haftası olarak alındı: 02–08.12. YouTube'da bu dönemde 7 Short yayınlandı. Bunlardan 5'i eski formatta (U1–U4 öncesi), 1'i pipeline dışında yüklenmiş (Grönland, 07.12). Yeni formatın ilk videosu Lesotho (08.12) ise hiç izlenme almadı. Yeni formatı gösteren tek veri, dönem dışındaki Mısır (10.12): kaydırılmama %66,1. Bu tek bir video; kesin hüküm vermiyorum. TikTok verisi toplanmıyor. KONU KURALI (her video tek bir yer), doğruluk ve kaynak kuralları aynen geçerli.

- [Kesin ölçüm] U1–U3 doğru uygulandı, aynen sürsün. Lesotho ve Mısır videolarında 0,5 sn'den uzun iç sessizlik yok, yalnızca sonda ~1,9 sn kuyruk var (eski formatta 7 boşluk × 1,45 sn vardı). İlk kare doğrudan yerin haritası ve adı. Başlıkta yer adı ilk 40 karakterde. Bu kurallarda değişiklik yapma.
- [Muhtemel] Eski formatın 4.–8. saniye düşüşü bu hafta da 5 videonun 5'inde görüldü: Llívia 99→56, Angel 96→62, Büyük Set Resifi 102→70, Baykal 99→70, Etiyopya 101→80 (tutma %). Llívia'da sessizlik 3,8–5,3 sn arasında ve düşüş tam orada. U1/U2'yi geri alacak bir değişiklik yapma; kancadan sonraki 2. cümle 4,5. saniyeden önce başlamalı.
- [Muhtemel] Başlıkta ve ilk cümlede adsız açılış ("Bu şelale…", "Bu İspanyol kasabası…", "Ön kapının… kasaba") bu hafta da en düşük kaydırılmama oranlarını verdi: Angel %20,4, Llívia %38,0, Baarle %37,1. Adlı açılanlar daha yüksekte: Grönland %53,4, Mısır %66,1. "Bu ülke / bu şelale / bu kasaba" kalıbını başlıkta ve ilk cümlede kullanma, yerin adını söyle.
- [Kesin] Bu dönemde 0 yorum ve 0 paylaşım var (önceki dönem de 0 yorum). Video izleyiciye cevap verebileceği bir şey bırakmıyor. D2-soru deneyi 25–31 Aralık partisinde başlıyor (aşağıda).
- [Kesin] Konu ve seri tekrarına dikkat et. Studio'da pipeline dışından yüklenmiş videolar var: Grönland (07.12), Baarle "Tuhaf Sınırlar #3" (09.12), Fransa saat dilimleri (12.12), 56 sn'lik bir Elbrus/Mont Blanc videosu (14.12), Hazar Denizi (15.12). Sülün Adası da "Tuhaf Sınırlar #3" olarak işaretli, yani numara çakışıyor. Konu seçerken yayin-gunlugu.csv'ye ek olarak bu 5 konuyu (Grönland, Baarle-Hertog/Nassau, Fransa'nın saat dilimleri, Elbrus, Hazar) da "yapıldı" say. Tuhaf Sınırlar numarasını değiştirme ya da düzeltme; bu konu Ali'nin kararına bırakıldı.

## Yol haritasından bu partiye (2026-12-11 — ayrıntı: analiz/yol-haritasi.md)
- U1 (uygulandı, kalıcı): Sahne arası boşluk 0,35 sn (GAP_SCENE). Her videoda silencedetect=n=-35dB:d=0.5 ile kuyruk dışında sessizlik olmadığını doğrula.
- U2 (uygulandı, kalıcı): İlk sahne desk değil. İlk karede yerin haritası, yer vurgulu ve adı etiketli. Son sahne açılış kadrajına döner (loop).
- U3 (uygulandı, kalıcı): Yer adı başlığın ilk 40 karakterinde ve ilk cümlede geçer.
- U4: Kancadaki rakam/karşılaştırma en geç 3. saniyede ekranda. Üst yazısı olmayan videolarda rakamı sayaç ya da etiketle 3. saniyeden önce göster.
- D1 ve D3 deneylerinin üretim ayağı 18–24 Aralık partisiyle bitti (2 parti). Sonuç Aralık sonunda ölçülecek. 25–31 Aralık partisinde bu iki deneyi uygulama ve "D1-…" / "D3-…" kodlarını yazma. Karar çıkana kadar geçiş kuralı şöyle: süre 40–55 sn, üst kanca yazısı YOK (varsayılan tasarım).
- D2-soru deneyi (başlangıç 25.12.2026): Partideki 7 videonun 4'ünde (`D2-soru`) son cümle izleyiciye o yerle ilgili, tek kelimeyle cevaplanabilecek bir soru sorar (kalıp: "Sence hangisi daha büyük: <yer> mi, <karşılaştırılan> mı?"; iki seçenekten biri doğru cevap olmalı). Aynı soru kapanıştaki `cta` kutusunda yazılı olur. Sorunun cevabı doğrulanmış olmalı ve videonun konusu olan yerle ilgili olmalı. Diğer 3 videoda (`D2-yok`) mevcut kapanış kalır. Soru olan ve olmayan videoları günlere dönüşümlü dağıt.
- Kayıt kuralı: meta.json'a `"deney": "D2-soru"` ya da `"D2-yok"` yaz. analiz/yayin-gunlugu.csv satırının sonuna `;D2-soru` ya da `;D2-yok` ekle (6. sütun).
