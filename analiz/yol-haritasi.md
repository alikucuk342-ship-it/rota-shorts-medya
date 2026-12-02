Güncelleme: 2026-12-02

# 1 Dakika Coğrafya — Yol haritası

Bu dosyayı iki görev kullanır. **Shorts üretim görevi** (Perşembe) "Uygulanacaklar" ve "Aktif deneyler" bölümlerini uygular. **Haftalık analiz görevi** (Çarşamba) deneyleri ölçer, bu dosyayı günceller ve `oneriler.md`'yi buradan türetir. Bu dosyadaki hiçbir madde KONU KURALI'nın (her video tek bir yer), doğruluk ve kaynak kurallarının veya KANAL KİLİDİ'nin önüne geçemez.

## Hedefler (4 hafta: 2026-12-30'a kadar)
Başlangıç değerleri: 01.10–01.12.2026 dönemi, 41 Short.

| Ölçüt | Başlangıç | Hedef |
|---|---|---|
| İzlemeyi seçme (kaydırılmama) medyanı | %47,7 | %55+ |
| Ortalama izlenme yüzdesi | %44,3 | %55+ |
| Video başına izlenme medyanı | 1.281 | 2.000+ |
| En iyi video | 2.041 | 5.000+ (en az 1 video) |
| Beğeni / izlenme | %0,8 | %1,5+ |
| Yorum (dönem toplamı) | 11 | haftada 10+ |
| Abone (2 ay) | +26 | haftada +15 |

## Teşhis: neden her video ~1.300 izlenmede duruyor?
1. **Tavan etkisi [Kesin]:** 41 videonun izlenme medyanı 1.281, en iyisi 2.041. Shorts akışı her videoyu küçük bir gruba gösteriyor, bu testi geçemeyen video yayılmıyor (vidIQ'nun tarifi, YouTube'un resmî açıklaması değil). Videolar test grubundan çıkamıyor; sorun konu seçiminden çok ilk saniyeler ve tutma.
2. **Her video aynı sahneyle açılıyor [Kesin gözlem / etkisi Muhtemel]:** İlk 5–6 saniye her videoda aynı: masa, dünya haritası ve Rota. Yerin kendisi ancak 5–6. saniyede görünüyor. Akışta ilk kare tüm videolarda aynı görünüyor ve en büyük izleyici kaybı tam bu sahne bitip harita gelirken oluyor (4.–7. sn).
3. **Sahne aralarında 1,4 sn sessizlik [Kesin]:** `voiceover.py` → `GAP_SCENE = 1,4 sn`. 55 saniyelik videoda 7 boşluk var, yani yaklaşık 10 sn sessizlik ve 3 sn kuyruk; videonun yaklaşık dörtte biri sessiz (ölçüm: 25.11 ve 30.11 videoları, silencedetect). İlk boşluk 4,3–5,7 sn'de ve en büyük düşüşle çakışıyor.
4. **Video uzun, izleyici erken gidiyor [Kesin]:** Ortalama izleme süresi yaklaşık 22 sn. 30. saniyede izleyicinin yalnızca %18–39'u kalıyor; videonun ikinci yarısını çok az kişi görüyor.
5. **Yer adı başlıkta yok [Muhtemel]:** 41 video arasında başlığında yer adı olanların izlemeyi seçme ortalaması %50,3 (19 video), olmayanlarınki %43,8 (22 video).
6. **Etkileşim çağrısı zayıf [Kesin]:** 2 ayda 11 yorum, 7 paylaşım, beğeni oranı %0,8. Videolar izleyiciye bir soru bırakmıyor.
7. **İki video akışa hiç girmedi [Kesin / nedeni bilinmiyor]:** Kilimanjaro (20.11) 4 izlenme, Diomede (12.11) 75 izlenme; ikisi de herkese açık. Kilimanjaro'nun izlenmelerinin hiçbiri Shorts akışından gelmemiş.
8. **Ses [Tahmin]:** Seslendirme sentetik (piper Türkçe). Etkisi veriyle ölçülmedi.

## Uygulanacaklar (deney değil, kalıcı düzeltme — 7–13 Aralık partisinden itibaren)
- **U1 – Sessizliği kısalt:** `rota-shorts-kod/scripts/voiceover.py` içinde `GAP_SCENE` 1,4 sn'den **0,35 sn**'ye düşsün. Sahne geçişi görsel olarak kalsın (whoosh/pop efekti boşluğu doldurur). Kuyruk (TOTAL_S = ses + 1,5 sn) aynı kalsın. GUNLUK.md'deki "1,4 sn sessizlik tasarım gereğidir" notunu güncelle. İlk videoda silencedetect ile 0,5 sn'den uzun sessizlik olmadığını doğrula.
- **U2 – Yerle aç:** İlk sahne `desk` OLMASIN. İlk kare doğrudan yerin kendisi olsun: harita o yere odaklı, yer vurgulu ve adı etiketli, kancadaki iddianın görseli ilk 2 sn içinde başlasın (taşıma, sayaç, çizgi). `desk` + Rota yalnızca kapanışta kalabilir. Loop kuralı korunur: son sahne açılış kadrajına (aynı görünüm ve etiket) döner, böylece ilk ve son kare aynı olur.
- **U3 – Yer adı ilk cümlede ve başlıkta:** Başlığın ilk 40 karakterinde yer adı geçsin. İlk cümle "…sanırsın", "bir ülke", "bir gemi" gibi adsız açılmasın.
- **U4 – Kanıt 3 sn içinde:** Kancadaki rakam veya karşılaştırma en geç 3. saniyede ekranda olsun.

## Aktif deneyler
Her videonun `meta.json`'ına `"deney": "<kod>"` alanı yazılır. `analiz/yayin-gunlugu.csv` satırının sonuna `;<kod>` eklenir (6. sütun; deney yoksa `-`). Analiz görevi sonuçları bu koda göre gruplar.

| Kod | Deney | Kurulum | Başlangıç | Karar ölçütü |
|---|---|---|---|---|
| D1-kisa | Kısa format | Partideki 7 videonun 4'ü **32–40 sn** (3–4 bilgi, 70–90 kelime); 3'ü 48–55 sn (`D1-uzun`). Kısa ve uzun videolar günlere dönüşümlü dağılsın. | 7–13 Ara | Kısa grubun izlemeyi seçme ve ort. izlenme % medyanı uzun gruptan 5 puan iyiyse kısa format varsayılan olur. 2 parti (14 video) sonra karar. |
| D3-yazi | Üst kanca yazısı (Ali onayladı, 2026-12-02) | Partideki 4 videoda (`D3-yazi`) ilk sahnede ekranın üst bölümünde (xy≈[540, 300], anchor middle, size 64–80, ink renk, kırmızı vurgulu tek kelime olabilir) 3–7 kelimelik kanca yazısı olsun; yazı ilk karede görünür ve ilk sahne boyunca kalır. Loop için kapanış sahnesi (açılış kadrajına dönen) aynı yazıyı taşır. Yazı soru ya da iddia olabilir ("Brezilya > ABD?", "Türkiye'nin sınırı 17 km"); rakamlar anlatımla birebir aynı olur. Diğer 3 videoda yazı olmaz (`D3-yok`). D1 ile çapraz dağıt: kısa+yazı 2, kısa+yok 2, uzun+yazı 2, uzun+yok 1. Yazı Rota'ya, haritadaki etiketlere veya altyazıya değmemeli (kontrol karesinde bak). | 7–13 Ara | Yazılı grubun izlemeyi seçme medyanı yazısız gruptan 4+ puan iyiyse kalıcı olur. 2 parti (14 video) sonra karar. |
| D2-soru | Yorum sorusu | Son cümle izleyiciye o yerle ilgili cevaplanabilir bir soru sorsun ("Sence hangisi daha büyük: …?"). Kapanışta `cta` kutusunda soru yazılsın. Partinin yarısında uygula (`D2-soru`), diğer yarısında mevcut paylaşım çağrısı (`D2-yok`). | 21–27 Ara (D1 bitince) | Soru olan videolarda yorum/izlenme oranı belirgin şekilde yüksekse (en az 2 kat) kalıcı olur. |

Aynı anda en fazla 2 deney (şu an D1 ve D3) çalışır. Bir videoda birden çok deney varsa kodları `+` ile birleştir (ör. `D1-kisa+D3-yazi`).

## Sıradaki adımlar (deney kuyruğu)
- **D4 – Seri ve bağlantı:** Tuhaf Sınırlar ve "Harita yalan söylüyor" gibi seriler sürsün. Her seri bölümünün "Related video" alanı bir önceki bölüme bağlansın (Studio'da elle yapılır ya da yükleme betiğine eklenir; Ali'nin kararı).
- **D5 – Konu türü:** "Gerçek boyut / harita yanılgısı" videolarının ortalama izlenme yüzdesi daha yüksek mi? (Haritan sana yalan söylüyor %57,5, Okuldaki harita %55,4, Endonezya %58,6; Brezilya %41,3, Yeni Zelanda %43,5.) Veri karışık: kalıcı karar yok; analiz her hafta bakar.

## Ali'nin kararları (bekleyen)
1. ~~D3 üst kanca metni~~ — **onaylandı (Ali, 2026-12-02)**, 7–13 Aralık partisinden itibaren deneniyor. GUNLUK.md'deki "ortalanmış dev başlık YOK" kuralına yalnızca D3-yazi videoları için istisna.
2. **Ses kalitesi:** Seslendirmeyi bir video için dinleyip değerlendir. İstersen daha doğal bir Türkçe ses ya da kendi sesin A/B denenebilir.
3. **Feed'e girmeyen videolar:** Kilimanjaro (biDn-ExomTs) ve Diomede (cR5DO5r3kP0) Studio'da herkese açık, kısıtlama/telif uyarısı görünmüyor (2026-12-02 kontrolü). Neden bilinmiyor. Analiz görevi bu durumun tekrar edip etmediğini izler; tekrar ederse ortak özellik aranır.
4. **Related video bağlantısı:** Yükleme betiğine (tools/youtube_yukle.py) eklensin mi, yoksa Studio'da elle mi yapılacak?

## Deney geçmişi
| Tarih | Kod | Sonuç | Karar |
|---|---|---|---|
| 2026-11-18 | Yanılgı kancası öne | Uygulandı (6/7). Kaydırılmama %45,8'den %48,1'e çıktı, ama en kötü iki video da yanılgıydı. | Etiket tek başına belirleyici değil; U3 ile birleştirildi |
| 2026-11-18 | Türkiye referansı (2 video) | Karşılaştırma 13–16. sn'de geldi, ölçülemedi | 2. veya 3. cümlede tekrar dene (oneriler.md) |
| 2026-11-18 | 4. sn'de kanıt, 12–15. sn ikinci kanca | Uygulanmadı | U2/U4 ve oneriler.md ile sürüyor |

## Kaynaklar (araştırma, 2026-12-02)
Bu kaynakların hepsi üçüncü taraf: rakamları kaynaksız, YouTube'un resmî kuralı değil. Kanalın kendi verisi önceliklidir.
- vidIQ, "How Does the YouTube Shorts Algorithm Work in 2026?": küçük grupla test edip genişletme, kaydırılmama metriği, 13 ve 60 sn uzunlukların öne çıktığı analiz.
- vidIQ, "How to Get More Views on YouTube Shorts": 15–35 sn test, loop, altyazı.
- OpusClip, "Ideal YouTube Shorts Length & Format for Retention": 3. saniyeden sonra %70+ kalma hedefi, 2–4 sn'de bir kesme.
- YouTube Blog, "Related videos traffic guide": Related video bağlantısı, son 5 saniyede çağrı.
