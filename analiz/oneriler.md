Tarih: 2026-12-02

# Üretim önerileri (haftalık analizden — dönem 25.11–01.12.2026)

Not: Veri az (YouTube'da 7 Short; tutma grafiği 6 videoda hazır, Van Gölü'nde henüz işlenmedi; Panama Kanalı videosu yalnızca 215 izlenme aldığı için grafiği güvenilir değil). TikTok verisi toplanmıyor. Öneriler birden fazla videoda görülen desenlere dayanıyor; [Tahmin] olanlar test olarak uygulanmalı. Mevcut kurallar (KONU KURALI: her video tek bir yer; doğruluk ve kaynak kuralları) aynen geçerli.

- [Muhtemel] Kancadan sonra sessiz bekleme yapma. Ölçülen 6 videonun 6'sında 2. cümle ile 3. cümle arasında yaklaşık 1,1–1,2 saniyelik bir boşluk var (2. cümle 4,3–5,4 sn'de bitiyor, 3. cümle 5,4–6,6 sn'de başlıyor). Haftanın en büyük tek düşüşü 6 videonun 5'inde tam bu aralıkta (4.–7. saniye; güvenilir 4 videoda 19–27 puan). Cümleler arası boşluk en fazla 0,3 sn olsun. Kanıt cümlesi ("Gerçek boyutuyla taşıyınca…" gibi) en geç 4,5. saniyede başlasın; rakam ve harita görseli de o anda ekranda olsun.
- [Muhtemel] Yerin adını ilk cümlede ve başlıkta söyle; "…sanırsın" ile açma. İlk cümlesi bilinen bir yeri adıyla söyleyen videolar (Brezilya %56,6, Van Gölü %52,3, Türkiye–Nahçıvan %46,9) izlemeyi seçme oranında, "bir ülke / bir gemi / …sanırsın" diye adsız açılan videolardan (Çin %41,9, İtalya %42,1, Panama %29,0) daha yüksek. Kiribati (%51,1) bu desene uymayan tek video. Başlık için, yer adı geçen alternatif başlığı seç (ör. "İtalya'nın içinde iki ülke var" > "Bir ülkenin içinde başka ülke olabilir mi?"). Yanılgı/soru kancası kalabilir; yer adı ilk 2 saniyede geçsin yeter.
- [Muhtemel] "Üstelik…" cümlesini 12–15. saniyeye taşı. Geçen haftanın bu önerisi uygulanmadı: "Üstelik" cümlesi 6 videoda 18–35. saniyede geliyor (Van Gölü 18, Panama 21, diğer 4 video 27–35. saniye); Nahçıvan videosunda ilk 37 saniyede hiç yok. 10.–20. saniye arasındaki kayıp hâlâ 12–52 puan (ölçülen 6 videonun 4'ünde 24 puan veya daha fazla). Metnin en şaşırtıcı ikinci bilgisini 3. ya da 4. cümleye al. Bu bilgi aynı yer hakkında ve doğrulanmış olmalı. Tanım/büyüklük rakamları bundan sonra gelsin.
- [Tahmin] Türkiye referansı testine devam et, ama ilk 10 saniyede kullan. Bu hafta Brezilya ("Türkiye'nin 11 katı") ve Van Gölü ("İstanbul ilinin üçte ikisi") testi uyguladı. Ancak karşılaştırma 13–16. saniyede geldiği için etkisi ölçülemedi. Gelecek hafta 2 videoda Türkiye'yle karşılaştırmayı 2. veya 3. cümleye koy, diğerlerinde kullanma. Rakamlar doğrulanmış olmalı.
- Değiştirme: Video süresi (50–58 sn), yayın saati (18:00), "#shorts" etiketi aynen devam.

## Yol haritasından bu partiye (2026-12-02 — ayrıntı: analiz/yol-haritasi.md)
- U1 [Kesin ölçüm] Sahne arası sessizliği kısalt: scripts/voiceover.py GAP_SCENE 1,40 → 0,35 sn. Şu an 55 sn'lik videoda ~10 sn sessizlik var; ilk boşluk (4,3–5,7 sn) en büyük izleyici kaybıyla çakışıyor. Test videosunda senkron ve loop'u kontrol et, GUNLUK.md'yi güncelle, koda commit et.
- U2 [Muhtemel] Yerle aç: ilk sahne desk OLMASIN; ilk kare yerin haritası (yer vurgulu + adı etiketli), kancanın görseli ilk 2 sn'de başlasın. desk + Rota yalnızca kapanışta; son sahne açılış kadrajına döner (ilk kare = son kare).
- U3 [Muhtemel] Başlığın ilk 40 karakterinde ve ilk cümlede yer adı (41 videoda: adlı başlık %50,3, adsız %43,8 kaydırılmama).
- U4 Kanıt (rakam/görsel) en geç 3. saniyede ekranda.
- D1 deneyi: 7 videonun 4'ü 32–40 sn (70–90 kelime, 3–4 bilgi; meta.json "deney":"D1-kisa"), 3'ü 48–55 sn ("D1-uzun"); günlere dönüşümlü. yayin-gunlugu.csv satırının sonuna ;<deney kodu> ekle.
