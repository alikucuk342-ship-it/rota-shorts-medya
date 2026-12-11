Güncelleme: 2026-12-11

# 1 Dakika Coğrafya — Yol haritası

Bu dosyayı iki görev kullanır. **Shorts üretim görevi** (Perşembe) "Uygulanacaklar" ve "Aktif deneyler" bölümlerini uygular. **Haftalık analiz görevi** (Çarşamba) deneyleri ölçer, bu dosyayı günceller ve `oneriler.md`'yi buradan türetir. Bu dosyadaki hiçbir madde KONU KURALI'nın (her video tek bir yer), doğruluk ve kaynak kurallarının veya KANAL KİLİDİ'nin önüne geçemez.

## Hedefler (4 hafta: 2026-12-30'a kadar)
Başlangıç değerleri: 01.10–01.12.2026 dönemi, 41 Short. "Şimdi" değerleri: son 28 gün (11.11–08.12.2026), bu dönemde 150'den fazla izlenme alan 26 Short'un video bazlı medyanı (Studio Advanced mode, 2026-12-11).

| Ölçüt | Başlangıç | Şimdi (2026-12-11) | Hedef |
|---|---|---|---|
| İzlemeyi seçme (kaydırılmama) medyanı | %47,7 | %45,1 (02–08.12 haftası: %40,7) | %55+ |
| Ortalama izlenme yüzdesi | %44,3 | %39,2 (hafta: %35,8) | %55+ |
| Video başına izlenme medyanı | 1.281 | 1.156 (hafta: 1.156) | 2.000+ |
| En iyi video | 2.041 | 1.478 (28 gün içinde) | 5.000+ (en az 1 video) |
| Beğeni / izlenme | %0,8 | %0,59 medyan, %0,74 toplam | %1,5+ |
| Yorum (dönem toplamı) | 11 | 28 günde 3, son hafta 0 | haftada 10+ |
| Abone (2 ay) | +26 | 28 günde +17, son hafta +5 | haftada +15 |

Not: Yeni formatın (U1–U3 + D1/D3) ilk ölçülebilir videosu Mısır (10.12): kaydırılmama %66,1, ort. izlenme %44,9, 1.281 izlenme (1 gün). Bu tek bir video olduğu için hedef tablosuna katılmadı.

## Teşhis: neden her video ~1.300 izlenmede duruyor?
1. **Tavan etkisi [Kesin]:** 41 videonun izlenme medyanı 1.281, en iyisi 2.041. Shorts akışı her videoyu küçük bir gruba gösteriyor, bu testi geçemeyen video yayılmıyor (vidIQ'nun tarifi, YouTube'un resmî açıklaması değil). Videolar test grubundan çıkamıyor; sorun konu seçiminden çok ilk saniyeler ve tutma.
2. **Her video aynı sahneyle açılıyor [Kesin gözlem / etkisi Muhtemel]:** İlk 5–6 saniye her videoda aynı: masa, dünya haritası ve Rota. Yerin kendisi ancak 5–6. saniyede görünüyor. Akışta ilk kare tüm videolarda aynı görünüyor ve en büyük izleyici kaybı tam bu sahne bitip harita gelirken oluyor (4.–7. sn).
3. **Sahne aralarında 1,4 sn sessizlik [Kesin]:** `voiceover.py` → `GAP_SCENE = 1,4 sn`. 55 saniyelik videoda 7 boşluk var, yani yaklaşık 10 sn sessizlik ve 3 sn kuyruk; videonun yaklaşık dörtte biri sessiz (ölçüm: 25.11 ve 30.11 videoları, silencedetect). İlk boşluk 4,3–5,7 sn'de ve en büyük düşüşle çakışıyor.
4. **Video uzun, izleyici erken gidiyor [Kesin]:** Ortalama izleme süresi yaklaşık 22 sn. 30. saniyede izleyicinin yalnızca %18–39'u kalıyor; videonun ikinci yarısını çok az kişi görüyor.
5. **Yer adı başlıkta yok [Muhtemel]:** 41 video arasında başlığında yer adı olanların izlemeyi seçme ortalaması %50,3 (19 video), olmayanlarınki %43,8 (22 video).
6. **Etkileşim çağrısı zayıf [Kesin]:** 2 ayda 11 yorum, 7 paylaşım, beğeni oranı %0,8. Videolar izleyiciye bir soru bırakmıyor.
7. **İki video akışa hiç girmedi [Kesin / nedeni bilinmiyor]:** Kilimanjaro (20.11) 4 izlenme, Diomede (12.11) 75 izlenme; ikisi de herkese açık. Kilimanjaro'nun izlenmelerinin hiçbiri Shorts akışından gelmemiş.
8. **Ses [Tahmin]:** Seslendirme sentetik (piper Türkçe). Etkisi veriyle ölçülmedi.
9. **Üçüncü video akışa girmedi: Lesotho [Kesin / nedeni bilinmiyor] (2026-12-11):** Lesotho (r-ZgFz-m3dA, D1-kisa+D3-yazi) 08.12 18:00'de herkese açık yayınlandı. 11.12 sabahına kadar 0 izlenme aldı (Studio'nun "tipik" aralığı ~1.000). Görüntüde sorun yok: ilk karede harita ve yazı var, sessizlik yok. Bu durum Kilimanjaro (20.11) ve Diomede (12.11) ile birlikte 3. kez yaşanıyor. Kilimanjaro ile ortak yanı: Afrika, yükselti/dağ konusu [Tahmin]. Ayrıca Lesotho, Studio'ya göre planlanandan 1 gün geç yayınlandı (aşağıda 10. madde).
10. **Yayın takvimi kayıyor, araya pipeline dışı videolar giriyor [Kesin] (2026-12-11):** yuklenenler.csv'de 7–13.12 tarihli 7 videonun Studio'daki tarihleri farklı: Lesotho 08.12, Mısır 10.12, Maldivler 11.12, Hudson 13.12, Bolivya 16.12, Sülün 17.12. Aralarda pipeline'da kaydı olmayan 5 video var: Grönland (07.12, yObp6J2Blbw), Baarle "Tuhaf Sınırlar #3" (09.12, W3_xCVByafY), Fransa saat dilimleri (12.12, hINYWi8upVY), 56 sn'lik Elbrus/Mont Blanc (14.12, hX1rJ7A4BFU), Hazar Denizi (15.12, n0HLlwvjCSk; repoda "006-hazar … Metricool" commit'i var). Pipeline'ın Elbrus videosu (W8G1BNnPpho, D1-kisa+D3-yazi, 35 sn) Studio'da açılmıyor ("Oops, something went wrong"); silinmiş olabilir. Sonuçlar: (a) D1/D3 örneklemi 7'den 5–6'ya düşüyor, (b) Elbrus konusu tekrar ediyor, (c) "Tuhaf Sınırlar #3" iki videoda kullanılmış. Analiz, Studio'daki gerçek yayın tarihlerini esas alır.
11. **Etkileşim sıfıra yakın [Kesin] (2026-12-11):** 02–08.12 haftasında 6.684 izlenmede 0 yorum ve 0 paylaşım var. Son 28 günde toplam 3 yorum ve 6 paylaşım. D2-soru deneyi bu yüzden öne alındı.

## Uygulanacaklar (deney değil, kalıcı düzeltme — 7–13 Aralık partisinden itibaren)
- **U1 – Sessizliği kısalt:** `GAP_SCENE` 0,35 sn. **Uygulandı, 2026-12-11** (doğrulama: Lesotho ve Mısır mp4'lerinde `silencedetect=n=-35dB:d=0.5` yalnızca sondaki ~1,9 sn kuyruğu buluyor; eski Llívia videosunda 1,45 sn'lik 7 boşluk vardı). Kalıcı kural.
- **U2 – Yerle aç:** İlk sahne `desk` değil; ilk karede yerin haritası, yer vurgulu ve adı etiketli. **Uygulandı, 2026-12-11** (Lesotho ve Mısır'da 0. sn karesi kontrol edildi). Loop kuralı korunur.
- **U3 – Yer adı ilk cümlede ve başlıkta:** **Uygulandı, 2026-12-11** (7–13 partisinin 7 başlığının hepsinde yer adı ilk 40 karakterde). Kalıcı kural.
- **U4 – Kanıt 3 sn içinde:** D3-yazi videolarında üst yazı sayesinde uygulanıyor (rakam 0. sn'de ekranda). Lesotho'da sayaç 1.400 m'ye 4,2. sn'de ulaşıyor. D3-yok videoları (Maldivler, Hudson, Sülün) henüz ölçülmedi. **Kısmen uygulandı**, madde aynen sürüyor.

## Aktif deneyler
Her videonun `meta.json`'ına `"deney": "<kod>"` alanı yazılır. `analiz/yayin-gunlugu.csv` satırının sonuna `;<kod>` eklenir (6. sütun; deney yoksa `-`). Analiz görevi sonuçları bu koda göre ve Studio'daki gerçek yayın tarihine göre gruplar.

| Kod | Deney | Kurulum | Başlangıç | Karar ölçütü | Durum (2026-12-11) |
|---|---|---|---|---|---|
| D1-kisa | Kısa format | 7–13 ve 18–24 Ara partilerinde 7 videonun 4'ü **32–40 sn** (`D1-kisa`), 3'ü 48–55 sn (`D1-uzun`). | 7–13 Ara | Kısa grubun kaydırılmama ve ort. izlenme % medyanı uzun gruptan 5 puan iyiyse kısa format varsayılan olur. | **Üretim tamamlandı (2 parti), ölçüm sürüyor.** Ölçülebilen veri: D1-uzun 1 video (Mısır %66,1 / %44,9). D1-kisa: Lesotho 0 izlenme, Elbrus Studio'da yok, Maldivler 11.12'de yayınlanıyor. **Devam**; karar 18–24 partisi verisi gelince (en erken 2026-12-30). |
| D3-yazi | Üst kanca yazısı (Ali onayladı, 2026-12-02) | 7–13 ve 18–24 Ara partilerinde 4 videoda ilk sahnede üstte 3–7 kelimelik kanca yazısı (`D3-yazi`), 3'ünde yok (`D3-yok`); D1 ile çapraz. | 7–13 Ara | Yazılı grubun kaydırılmama medyanı yazısız gruptan 4+ puan iyiyse kalıcı olur. | **Üretim tamamlandı (2 parti), ölçüm sürüyor.** D3-yazi: Mısır %66,1 (Lesotho 0 izlenme). D3-yok: henüz yayınlanan yok. **Devam.** |
| D2-soru | Yorum sorusu | 25–31 Ara partisinde 7 videonun 4'ünde (`D2-soru`) son cümle izleyiciye o yerle ilgili, iki seçenekli ve cevabı doğrulanmış bir soru sorar; soru kapanıştaki `cta` kutusunda yazılı olur. 3 videoda mevcut kapanış (`D2-yok`). Günlere dönüşümlü dağıtılır. Bu partide D1/D3 uygulanmaz: süre 40–55 sn, üst yazı yok. | **25–31 Ara** (D1/D3 üretimi bittiği için başlatıldı, 2026-12-11) | Soru olan videolarda yorum/izlenme oranı en az 2 kat yüksekse kalıcı olur. 2 parti (25–31 Ara ve 1–7 Oca) sonra karar. | Başlıyor. |

Aynı anda en fazla 2 deney üretimde uygulanır. D1 ve D3'ün üretimi bitti; ikisinin ölçümü D2 ile paralel sürer (her video kendi koduyla ayrılır). Bir videoda birden çok deney varsa kodları `+` ile birleştir.

## Sıradaki adımlar (deney kuyruğu)
- **D4 – Seri ve bağlantı:** Tuhaf Sınırlar ve "Harita yalan söylüyor" gibi seriler sürsün. Her seri bölümünün "Related video" alanı bir önceki bölüme bağlansın (Studio'da elle yapılır ya da yükleme betiğine eklenir; Ali'nin kararı).
- **D6 – Pipeline dışı video karşılaştırması (yalnızca izleme, deney değil):** Grönland (07.12) bu hafta en iyi tutmayı gösterdi: 7. sn %91, 30. sn %46, ort. izlenme %51,0, süre 1:04. Kaynağı ve kurgusu pipeline'da yok. Ali kaynağını söylerse açılış yapısı U2 ile karşılaştırılır.
- **D7 – Ses A/B (onaylandı, Ali 2026-12-11):** Ocak 2027'nin ikinci yarısında başlar (D1/D3 kararı verilmiş ve en fazla 1 deney aktif olmalı). Mevcut piper sesi ile Ali'nin kendi sesi ya da daha doğal bir TTS karşılaştırılır. Kurulumu o tarihte yazılır.
- **D5 – Konu türü:** "Gerçek boyut / harita yanılgısı" videolarının ortalama izlenme yüzdesi daha yüksek mi? (Haritan sana yalan söylüyor %57,5, Okuldaki harita %55,4, Endonezya %58,6; Brezilya %41,3, Yeni Zelanda %43,5.) Veri karışık: kalıcı karar yok; analiz her hafta bakar.

## Ali'nin kararları
Ali, 2026-12-11 tarihli sohbette aşağıdaki önerilerin hepsini onayladı ve uygulanmasını istedi.

1. ~~D3 üst kanca metni~~: **onaylandı (Ali, 2026-12-02)**, 7–13 Aralık partisinden itibaren deneniyor. GUNLUK.md'deki "ortalanmış dev başlık YOK" kuralına yalnızca D3-yazi videoları için istisna.
2. **Ses kalitesi: onaylandı (Ali, 2026-12-11).** Ses A/B denemesi şimdi değil, **Ocak 2027'nin ikinci yarısında** yapılacak (D1/D3 kararı ve D2 bittikten sonra). Aday: Ali'nin kendi sesi ile daha doğal bir Türkçe TTS. Haftalık 7 kayıt yükü Ali'nin kararı. Deney kuyruğunda D7 olarak duruyor.
3. **Feed'e girmeyen videolar:** Kilimanjaro (biDn-ExomTs), Diomede (cR5DO5r3kP0) ve Lesotho (r-ZgFz-m3dA). **Lesotho kararı onaylandı (Ali, 2026-12-11):** 2026-12-11 kontrolünde herkese açık, uyarı yok, "made for kids" değil. **2026-12-15'e kadar beklenir.** O tarihte hâlâ 0 izlenme varsa video gizliye alınır ve boş bir güne tek seferlik yeniden yüklenir (yeniden yükleme yuklenenler.csv'ye yazılır, deney kodu aynı kalır). Ali bu arada telefonda Shorts olarak oynayıp oynamadığına bakar. Analiz görevi 2026-12-16 çalışmasında durumu raporlar.
4. **Related video bağlantısı: onaylandı (Ali, 2026-12-11).** Yalnızca seri bölümleri için Studio'da elle yapılacak, yükleme betiği değişmeyecek. **Engel (2026-12-11):** Studio bu özellik için kanalın tek seferlik doğrulamasını istiyor ("One-time verification needed"). Doğrulamayı Ali yapacak (Studio > Settings > Channel > Feature eligibility). **Durum (2026-12-11, 2. kontrol):** Ali doğrulama yaptığını söyledi, ama 1 Dakika Coğrafya kanalında (UC7KYN5uI2vpJOZEcf4BWcXg) "3. Advanced features" hâlâ "Eligible" durumunda, "Enabled" değil. Ayarı açmak için şu üçünden biri gerekiyor: video doğrulaması, geçerli kimlik ya da kanal geçmişi. Doğrulama büyük ihtimalle başka bir kanalda (ör. Top Kapışması) yapıldı. Ali, 1 Dakika Coğrafya seçiliyken "Access features" adımını tamamlamalı. Tamamlanınca bağlantılar eklenecek. Doğrulamadan sonra bağlanacaklar: Llívia #2 (KeayC3OX7fE) → Nahçıvan #1 (u14o60B1fQQ); Baarle #3 (W3_xCVByafY) → Llívia #2; Sülün #4 (oX-5yNwNY98) → Baarle #3; Point Roberts #5 (sNaeTF67Fzg) → Sülün #4.
5. **Pipeline dışı yüklemeler: onaylandı (Ali, 2026-12-11), 2026-12-30'daki deney kararına kadar durduruldu.** 2026-12-11'de Studio'da henüz yayınlanmamış 3 ek video **gizliye alındı (silinmedi, geri alınabilir)**: Fransa saat dilimleri (hINYWi8upVY, 12.12), Elbrus/Mont Blanc 56 sn (hX1rJ7A4BFU, 14.12), Hazar Denizi (n0HLlwvjCSk, 15.12). Bu yüzden 12, 14 ve 15 Aralık'ta yayın yok. Yayınlanmış olanlar (Grönland 07.12, Baarle 09.12) yerinde kaldı. **Metricool artık kullanılmıyor (Ali, 2026-12-11).** Bu konuda ayrıca bir işlem gerekmiyor. Devam kararı verilirse her ek video yayin-gunlugu.csv'ye kaynağıyla ve deney `-` olarak yazılır, aynı güne ikinci video konmaz.
6. **Pipeline'ın Elbrus videosu (W8G1BNnPpho): onaylandı (Ali, 2026-12-11), yeniden yüklenmeyecek.** Doğru kanalda da Studio'da açılmıyor (silinmiş ya da hiç yüklenmemiş). Video D1-kisa+D3-yazi örnekleminden düşer. Elbrus konusu "yapıldı" sayılır (ek video gizliye alındığı için konu yayında değil; ileride üretim hattından yeniden ele alınabilir).
7. **Tuhaf Sınırlar numarası: onaylandı ve uygulandı (2026-12-11).** Sülün Adası'nın (oX-5yNwNY98) Studio açıklaması "Tuhaf Sınırlar #3" yerine **"#4"** olarak düzeltildi. Seri sırası: #1 Nahçıvan, #2 Llívia, #3 Baarle, #4 Sülün, #5 Point Roberts. Bir sonraki bölüm **#6**.

## Deney geçmişi
| Tarih | Kod | Sonuç | Karar |
|---|---|---|---|
| 2026-11-18 | Yanılgı kancası öne | Uygulandı (6/7). Kaydırılmama %45,8'den %48,1'e çıktı, ama en kötü iki video da yanılgıydı. | Etiket tek başına belirleyici değil; U3 ile birleştirildi |
| 2026-11-18 | Türkiye referansı (2 video) | Karşılaştırma 13–16. sn'de geldi, ölçülemedi | 2. veya 3. cümlede tekrar dene (oneriler.md) |
| 2026-11-18 | 4. sn'de kanıt, 12–15. sn ikinci kanca | Uygulanmadı | U2/U4 ve oneriler.md ile sürüyor |
| 2026-12-11 | U1–U3 (kalıcı düzeltme) | 7–13 Ara partisinde uygulandı (silencedetect ve kare kontrolü). Tek ölçülebilir video Mısır: kaydırılmama %66,1 (kanal rekoru; 28 günlük medyan %45,1) | Kalıcı kural; etki 18–24 partisiyle teyit edilecek |

## Kaynaklar (araştırma, 2026-12-02)
Bu kaynakların hepsi üçüncü taraf: rakamları kaynaksız, YouTube'un resmî kuralı değil. Kanalın kendi verisi önceliklidir.
- vidIQ, "How Does the YouTube Shorts Algorithm Work in 2026?": küçük grupla test edip genişletme, kaydırılmama metriği, 13 ve 60 sn uzunlukların öne çıktığı analiz.
- vidIQ, "How to Get More Views on YouTube Shorts": 15–35 sn test, loop, altyazı.
- OpusClip, "Ideal YouTube Shorts Length & Format for Retention": 3. saniyeden sonra %70+ kalma hedefi, 2–4 sn'de bir kesme.
- YouTube Blog, "Related videos traffic guide": Related video bağlantısı, son 5 saniyede çağrı.
