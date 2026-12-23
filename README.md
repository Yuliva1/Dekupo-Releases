# Shorts Studio

Uzun yayınlarını ve videolarını (YouTube, Kick ya da kendi dosyan) otomatik
olarak **dikey 9:16 shorts** kliplerine çeviren, tamamen **bilgisayarında
çalışan** bir Windows uygulaması. Sen paylaşmadıkça videoların hiçbir yere yüklenmez.

![Klip editörü](docs/editor.jpg)

- Konuşmayı yazıya döker (Whisper), heyecanlı/komik anları bulur
- Yüz/hareket takipli kadraj, kamera-üstte oyun-altta düzen, iki kişiyi üst üste
  gösteren podcast düzeni
- **17 altyazı stili**, canlı önizlemeli galeriden: kutulu vurgu, tek dev kelime,
  renkli, etiket/bant, büyüyen kelime, kelime kelime belirme… Türkçe harfleri tam
  destekleyen fontlar uygulamayla gelir. Kendi stilini kaydet, tek tıkla kullan
- **İngilizce altyazı:** Türkçe konuşmayı İngilizce altyazıya çevirir (internetsiz)
- **Logo, resim ve emoji:** önizlemede sürükle, köşesinden büyüt
- **Gürültü temizleme:** fan, hışırtı ve uğultuyu kısar, konuşmaya dokunmaz
- **Paylaş:** YouTube'a uygulamadan yükle; TikTok sayfasını, başlığı ve videoyu
  hazır getir
- **Şablonlar:** Haber, Son dakika, Oyun, Podcast, Sinema… Tek tıkla altyazı, başlık,
  renk ve geçiş birlikte değişir. Kendi görünümünü şablon yapıp her videoda kullan
- **Başlık ve yazılar:** başlığı kendin yaz ya da konuşmadan çıkan fikirlerden birini
  alıp değiştir. 12 yazı stili; önizlemede tut taşı, köşesinden büyüt, çift tıklayıp
  yerinde yaz. İstediğin ana serbest yazı ekle
- **Filtreler ve geçişler:** 11 hazır renk, elle renk ayarı, kesiklerde yakınlaşma,
  flaş, kararma ya da titreme
- **Hız ve ses efektleri:** klibi ya da tek bir parçayı yavaşlat / hızlandır (ses
  incelmez); 12 hazır ses efekti ya da kendi seslerin
- **Klip editörü:** kesim (jump cut), sessizlikleri tek tıkla kesme, zamanla kayan
  kadraj, yakınlaştırma, bip, altyazıyı satır satır düzeltme ve zamanını sürükleyerek
  kaydırma, sağ tık menüleri, büyük önizleme, her adımı geri alma. Önizlemede ne
  görürsen videoda o çıkar; uygulama kapansa bile kaydetmediğin düzenleme kaybolmaz
- **Arka plan müziği:** konuşma olunca kendiliğinden kısılır
- **Derleme videosu:** seçtiğin klipleri tek videoda birleştir
- **Otomasyon:** OBS kayıt klasörünü izle, Kick/YouTube kanallarını takip et —
  yayını kapat, klipler hazır olsun; bitince Windows bildirimi
- Beğendiğin/beğenmediğin kliplerden öğrenir (isteğe bağlı)
- Dört tema, sekiz vurgu rengi; bütün klavye kısayolları değiştirilebilir
- İşlenirken kalan süreyi gösterir; ekran kartı olmayan bilgisayarda hızlı modeli kendisi seçer
- Türkçe ve İngilizce arayüz

| Şablonlar | Filtreler |
|---|---|
| ![Şablonlar](docs/sablonlar.jpg) | ![Renk filtreleri](docs/filtreler.jpg) |

| Klipler | Yeni video |
|---|---|
| ![Bir videonun klipleri](docs/klipler.jpg) | ![Yeni video](docs/yeni-video.jpg) |

| Kitaplık | Açık tema |
|---|---|
| ![Kitaplık](docs/kitaplik.jpg) | ![Açık temada editör](docs/acik-tema.jpg) |

## İndir

Sağdaki **Releases** bölümünden en son `ShortsStudio-Setup-x.y.z.exe`
dosyasını indir ve çalıştır. Yönetici izni gerekmez.

> İlk çalıştırmada Windows "kişisel bilgisayarınızı korudu" diyebilir
> (dosya imzasız). **Ek bilgi → Yine de çalıştır**'a bas.

## Gereksinimler

- Windows 10 / 11, 64 bit
- ~6 GB boş disk (uygulama + konuşma tanıma modeli)
- İnternet: yalnızca ilk videoda konuşma modelini indirmek için (~1,6–3 GB, bir kez)
- **Önerilen:** NVIDIA ekran kartı (GTX 1060 / RTX 2060 ve üstü). Uygulama
  kartı görürse "GPU paketini indir" önerir; işleme 5–10 kat hızlanır. Kart
  yoksa işlemcide, daha hafif bir modelle çalışır: 1 saatlik yayın güçlü bir
  işlemcide 1 saate yakın sürer. Kalan süre ekranda yazar.

## Güncellemeler

Uygulama açılışta yeni sürüm olup olmadığına bakar (Ayarlar'dan kapatılabilir)
ve tek tıkla günceller. Klipler ve ayarların korunur.

## Sorun mu var?

Ayarlar → **Sorun bildir → Tanı dosyasını kaydet**, sonra bu sayfadaki
**Issues** bölümünden sorunu anlatıp dosyayı ekle. Tanı dosyasında video,
başlık ve dosya adı bulunmaz.

## İsteğe bağlı: yapay zekâ sıralaması

[Ollama](https://ollama.com) kurup `ollama pull qwen2.5:7b` dersen, Ayarlar →
"Yapay zekâ ile yeniden sırala" ile aday anları yerel bir dil modeline
okutabilirsin. Bu da tamamen bilgisayarında çalışır.

## Lisanslar

Üçüncü taraf bileşenler ve lisansları kurulumda ve `THIRD_PARTY.txt`
dosyasında listelenir (FFmpeg GPL v3 dahil).

---

**English:** Shorts Studio turns long streams and videos into vertical 9:16
shorts with captions, entirely on your Windows PC. Download the latest
`ShortsStudio-Setup-x.y.z.exe` from **Releases**. The interface switches to
English automatically when Windows isn't Turkish (or pick it in Settings).
