Tarih: 2026-12-30

# Üretim önerileri (haftalık analizden — dönem 23.12–29.12.2026)

Not: 7 Short yayınlandı, 7'si de Shorts akışına girdi. Küba'nın 3.408 izlenmesinin çoğu haber kaynaklı aramadan geldi; akıştaki tavan (~1.400–1.550) sürüyor. Örnek küçük; her maddede güven düzeyi var. KONU KURALI (her video tek bir yer), doğruluk ve kaynak kuralları aynen geçerli.

- [Muhtemel] **En geç 4,5. saniyede yeni bir görsel olay olsun (U5); bu haftanın en güçlü bulgusu.** Uygulanan 3 videoda 8. saniye tutması 83–96, uygulanmayan 10 videoda medyan 68. Atacama'da görüntü 6,2. saniyeye kadar sabitti ve 4.–5. saniyede 17 puan kaybetti. Olay büyük olsun: ülke renklenmesi, yakınlaştırma, karşılaştırma çubuğu, yeni sahne. 3,2. saniyedeki bir etiketten sonra 6. saniyeye kadar beklemek de yetmez (Mariana'daki gibi).
- [Muhtemel] **7 videonun en az 5'i, adı Türkiye'de herkesin bildiği ülke, deniz ya da şehir olsun.** Küba %66,2, İsveç %65,5, Vietnam %59,4 kaydırılmama; Lesotho %38,1, Atacama %30,1. Az bilinen bir yer seçilirse ilk cümlede ve ilk karede tanıdık komşusuyla birlikte verilsin (Gambiya–Senegal %54,8).
- [Kesin ölçüm] **Üst kanca yazısı (U6) bu partide mutlaka olsun.** 1–7 Ocak videolarının 7'sinde de yoktu. İlk karede, üstte, 3–7 kelime. Yazı yer adını ya da iddiayı söylesin; haritadaki yer etiketi bunun yerine geçmez.
- [Kesin] **Karşılaştırma oranını ekrandaki iki sayıdan hesapla.** Viktorya videosunda anlatım "on altı katından fazla" derken ekrandaki 59.947 / 3.755 = 15,96 ediyordu. Kaynaklar farklı değer veriyorsa anlatım ve ekran aynı kaynağı kullansın ya da "yaklaşık" densin.
- [Tahmin] **Tuhaf Sınırlar'dan en çok 1 bölüm (#7), yalnızca tanıdık bir ülke adıyla açılıyorsa.** Serinin medyanı %40,1; en iyi iki bölümü Gambiya–Senegal (%54,8) ve Türkiye–Nahçıvan (%47,1). Uygun konu yoksa bu partide bölüm olmasın.

## Yol haritasından bu partiye (2026-12-30 — ayrıntı: analiz/yol-haritasi.md)
Parti: 8–14 Ocak 2027, 7 video.
- U1 (kalıcı): Sahne arası boşluk 0,35 sn (GAP_SCENE). Her videoda silencedetect=n=-35dB:d=0.5 ile kuyruk dışında sessizlik olmadığını doğrula.
- U2 (kalıcı): İlk sahne desk değil. İlk karede yerin haritası, vurgulu ve adı etiketli; yer ekranın en az üçte birinde. Son sahne açılış kadrajına döner (loop).
- U3 (kalıcı): Yer adı başlığın ilk 40 karakterinde ve ilk cümlede geçer.
- U4 (kalıcı): Kancadaki rakam ya da karşılaştırma en geç 3. saniyede etiket ya da sayaçla ekranda olur.
- U5 (kalıcı): En geç 4,5. saniyede yeni bir görsel olay olur.
- U6 (ONAYLANDI, Ali, 2026-12-23; kalıcı): 7 videonun hepsinde ilk sahnede üstte 3–7 kelimelik kanca yazısı. Dayanak: yol-haritasi.md "Ali'nin kararları" madde 8.
- Süre 40–55 sn (D1 sonuçlandı: 32–40 sn'lik kısa format ölçütü karşılamadı).
- **D8 deneyi başlıyor (Ali onayı gerekmez):** 8, 10, 12 ve 14 Ocak `D8-acik`; 9, 11 ve 13 Ocak `D8-kapali`.
  - `D8-acik`: 1. cümle yer adını ve doğrulanmış iddiayı söyler. 2. cümle tek kısa "neden/nasıl" sorusudur (ör. "Peki bu nasıl mümkün?"). Cevap 10–15. saniyede gelir; arada izleyiciyi cevaba götüren 1–2 bilgi olur. Soru yanıltıcı ya da abartılı olmaz, cevabı videoda mutlaka verilir.
  - `D8-kapali`: iddia ve açıklaması baştan birlikte (bugünkü yapı).
  - Açıklaması olan (nedeni anlatılabilen) konuları `D8-acik` günlerine koy. Tanıdık ve az bilinen yerleri iki gruba dengeli dağıt.
- D1, D2 ve D3 kodlarını yazma. D2'nin üretimi bitti: kapanışta soru sorma, mevcut kapanış kalır.
- D9 bu partide UYGULANMAZ (en erken 15–21 Ocak).
- Kayıt kuralı: meta.json'a `"deney": "D8-acik"` ya da `"D8-kapali"` yaz. analiz/yayin-gunlugu.csv satırının sonuna `;D8-acik` ya da `;D8-kapali` ekle (6. sütun).
