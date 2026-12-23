Tarih: 2026-12-23

# Üretim önerileri (haftalık analizden — dönem 16.12–22.12.2026)

Not: 7 Short yayınlandı, 7'si de Shorts akışına girdi. Haftalık izlenme 8.015 (önceki hafta 5.551), ama hiçbir video ~1.370 izlenmeyi aşmadı. Örnek küçük; her maddede güven düzeyi var. KONU KURALI (her video tek bir yer), doğruluk ve kaynak kuralları aynen geçerli.

- [Muhtemel] **Az bilinen yeri tanıdık bir adla birlikte aç.** Yer adı izleyiciye yabancıysa, ilk cümlede ve başlığın ilk 40 karakterinde yer adının yanında tanıdık bir ülke, kıta ya da deniz adı da geçsin; ilk karede bu tanıdık yer etiketli görünsün. Dayanak: Point Nemo %29,4, Point Roberts %35,8, Sülün Adası %42,0 kaydırılmama; Bolivya %58,6, Agulhas ("Afrika'da…") %56,0, Cebelitarık (Avrupa–Afrika) %54,7.
- [Muhtemel] **1–7 Ocak partisinde yeni Tuhaf Sınırlar bölümü olmasın.** Serinin 5 bölümünün kaydırılmama medyanı %38,1; en iyisi Türkiye'yi içeren Nahçıvan (%47,1). #6 Gambiya 27.12'de yayınlanacak; seri onun sonucuna göre sürer. Sonraki bölüm numarası **#7**.
- [Muhtemel] **Konuların çoğu herkesin bildiği yerlerden seçilsin.** 7 videonun en az 5'i, adı Türkiye'de yaygın bilinen ülke, kıta, deniz ya da şehir olsun. Bilinen bir yer hakkında şaşırtıcı bilgi, bilinmeyen bir yerden daha iyi durdurdu.
- [Kesin ölçüm / etkisi Tahmin] **U5'i her videoda uygula.** 6 videonun 6'sında 4.–8. saniyede 32–40 puan kayıp var. 26–31.12 partisinde İsveç videosunda ilk etiketten sonra 7,6. saniyeye kadar yeni görsel yok. En geç 4,5. saniyede yeni bir etiket, çubuk, renklenme ya da yakınlaştırma olsun. Eski yazının kaybolması yeni olay sayılmaz.
- [Tahmin] **Yer ilk karede büyük olsun.** Point Roberts ilk karede haritanın küçük bir köşesi, Point Nemo boş okyanusta bir nokta; ikisi haftanın en çok kaydırılan videoları. Yer ya da onu gösteren şekil ekranın en az üçte birini kaplasın.

## Yol haritasından bu partiye (2026-12-23 — ayrıntı: analiz/yol-haritasi.md)
- U1 (kalıcı): Sahne arası boşluk 0,35 sn (GAP_SCENE). Her videoda silencedetect=n=-35dB:d=0.5 ile kuyruk dışında sessizlik olmadığını doğrula.
- U2 (kalıcı): İlk sahne desk değil. İlk karede yerin haritası, vurgulu ve adı etiketli; yer ekranın en az üçte birinde. Son sahne açılış kadrajına döner (loop).
- U3 (kalıcı): Yer adı başlığın ilk 40 karakterinde ve ilk cümlede geçer.
- U4 (büyük ölçüde uygulandı): Kancadaki rakam ya da karşılaştırma en geç 3. saniyede etiket ya da sayaçla ekranda olur.
- U5 (kısmen uygulandı): En geç 4,5. saniyede yeni bir görsel olay olur.
- U6 (ALİ ONAYI BEKLİYOR): Üst kanca yazısı deneyi kazandı, ama kalıcı kullanımı onaya bağlı. Yalnızca yol-haritasi.md "Ali'nin kararları" madde 8'de Ali'nin notuyla "onaylandı" yazıyorsa bu partinin 7 videosunun hepsinde ilk sahnede 3–7 kelimelik üst yazı kullan. Yazmıyorsa üst yazı YOK (varsayılan tasarım).
- D1 (üretimi bitti, karar 2026-12-30) ve D3 (sonuçlandı): "D1-…" ve "D3-…" kodlarını yazma. Süre 40–55 sn.
- D2-soru deneyi, 2. ve son parti (1–7 Ocak 2027, 7 video): 2, 4 ve 6 Ocak `D2-soru`; 1, 3, 5 ve 7 Ocak `D2-yok`. `D2-soru` videolarında son cümle o yerle ilgili, iki seçenekli ve cevabı doğrulanmış bir soru sorar; aynı soru kapanıştaki `cta` kutusunda yazılı olur. `D2-yok` videolarında mevcut kapanış kalır.
- D8 bu partide UYGULANMAZ (8–14 Ocak partisi için sırada).
- Kayıt kuralı: meta.json'a `"deney": "D2-soru"` ya da `"D2-yok"` yaz. analiz/yayin-gunlugu.csv satırının sonuna `;D2-soru` ya da `;D2-yok` ekle (6. sütun).
