# 🌱 Wordbloom

İngilizce, Almanca ve Korece için aralıklı tekrar (spaced repetition) tabanlı kişisel kelime uygulaması. Tek bir HTML dosyasından oluşur, sunucu gerektirmez ve veriler bilgisayarında kalır.

## Özellikler

- **Aralıklı tekrar (FSRS):** Zorlandığın kelimeler daha sık, bildiklerin daha seyrek gelir.
- **İki yönlü çalışma:** Önce kelimenin anlamını tanırsın, öğrendikten sonra Türkçesinden yazarak cevaplarsın.
- **Akıllı cevap kontrolü:** Almancada artikel hatasını ayrıca yakalar, aksan/umlaut ve tek harflik hataları "neredeyse" sayar. Korecede harfleri jamo'lara ayırarak karşılaştırır.
- **Dile özel alanlar:**
  - İngilizce: IPA, düzensiz fiil halleri, kelime ailesi, karıştırılan kelimeler
  - Almanca: renkli artikel (der / die / das), çoğul, aldığı hâl, fiil halleri, ayrılabilen fiiller
  - Korece: okunuş, hanja kökeni, kibar ve resmî haller, düzensizlik türü
- **AI ile doldur:** Kelimeyi yaz, anlam, örnek cümle, seviye ve hafıza ipucunu Claude doldursun.
- **Oxford kelime listesi:** A1–C1 arası 4.943 kelime, Türkçe anlamlarıyla. Seviye seviye eklenip kaldırılabilir.
- **Seslendirme:** Tarayıcının yerleşik sesleriyle (en-US, de-DE, ko-KR).
- **İlerleme:** Seri, günlük tekrar grafiği, doğru hatırlama oranı, dillere göre dağılım ve inatçı kelimeler.
- **Filiz:** Kelimeler ustalaştıkça büyüyüp çiçek açan maskot.
- **Hangul'u sıfırdan öğren 한글:** 9 kısa ders (ünlüler, ünsüzler, çift ünsüzler, birleşik ünlüler, hece kurma, alt ünsüz/batchim, ilk kelimeler). Her derste sesli öğrenme kartları ve alıştırma (harf→okunuş, okunuş→harf, dinle-seç, hece birleştirme) var; yanlışlar sonda tekrar gelir.
- **Hece atölyesi:** Ünsüz + ünlü + alt ünsüz seçerek kendi heceni kur, okunuşunu gör ve dinle. Dokun-dinle harf tablosu da var.
- **İzle & dinle:** İngilizce, Almanca ve Korece için seviyeye (A1–C1) ve türe göre 66 video önerisi: çizgi filmler, ders kanalları, şarkılar, kolay haberler, belgeseller.
- **Günlük hedef:** Ana sayfada hedef halkası; hedefi Ayarlar'dan değiştirebilirsin.
- **Rozetler:** Seri, kelime sayısı, ustalık, Hangul ve oyun rozetleri.
- **Eşleştir:** Kendi kelimelerinle zamana karşı eşleştirme oyunu; hatasız en iyi süren kaydedilir.

## Kullanım

Canlı sürüm: https://sahika-aleyna-yener.github.io/Wordbloom/


1. `index.html` dosyasını indir ve bilgisayarında bir klasöre koy.
2. **Chrome** veya **Edge** ile aç.
3. Ana sayfadaki **Klasör seç** ile bir yedek klasörü seç. Her değişiklik oraya otomatik yedeklenir ve her gün için ayrı bir kopya tutulur.
4. AI özellikleri için **Ayarlar → Yapay zeka** bölümüne bir Anthropic API anahtarı gir.

### Klavye kısayolları

| Tuş | İşlev |
| --- | --- |
| `Boşluk` | Cevabı göster |
| `1` `2` `3` `4` | Tekrar / Zor / İyi / Kolay |
| `Enter` | Yazılı cevabı kontrol et |

## Veriler nerede?

- Kelimeler ve ilerleme tarayıcının IndexedDB veritabanında saklanır.
- Yedek klasörü seçildiyse `wordbloom-yedek.json` ve `gunluk-yedekler/` klasörüne de yazılır.
- API anahtarı yalnızca tarayıcıda tutulur, yedek dosyalarına yazılmaz.
- Ayarlar'dan JSON olarak dışa/içe aktarabilir, CSV ile kelime listesi ekleyebilirsin.

## Teknik

Tek dosya: HTML + CSS + JavaScript. Framework veya derleme adımı yok.
