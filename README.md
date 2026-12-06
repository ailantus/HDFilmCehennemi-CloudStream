# HDFilmCehennemi-CloudStream

**Sadece `https://www.hdfilmcehennemi.nl/`** kullanan minimal CloudStream 3 eklenti deposu.

- Tek eklenti: `HDFilmCehennemi`
- Tek provider / tek site: `mainUrl = "https://www.hdfilmcehennemi.nl"`
- `settings.gradle.kts` içinde **yalnızca** `include("HDFilmCehennemi")` vardır; başka film sitesi/eklenti dahil edilmez.
- Kaynak, `keyiflerolsun/Kekik-cloudstream` repo'daki `HDFilmCehennemi` eklentisinden türetilmiştir (GPL-3.0, `LICENSE`).

## Ne yapar?

CloudStream için `MainAPI` eklentisi. `https://www.hdfilmcehennemi.nl` üzerinden:

- `getMainPage` → ana sayfa / kategoriler
- `search` / `quickSearch` → `/search?q=...` (`X-Requested-With: fetch`)
- `load` → film/dizi bilgisi; dizi için sezon/bölüm listesi
- `loadLinks` → oynatma linkleri (`ExtractorLink`) + altyazı (`SubtitleFile`)

"Film çekme" kısmı `HDFilmCehennemi.kt` içindeki `loadLinks(...)` ve `invokeLocalSource(...)` fonksiyonlarıdır:

1. Film/dizi sayfasındaki `div.alternative-links button.alternative-link` elemanlarından `data-video` alınır.
2. `${mainUrl}/video/{id}/` AJAX isteği yapılır (`X-Requested-With`, `Content-Type`, `Referer`).
3. Dönen `data-src` çıkarılır; `?rapidrame_id=` içeriyorsa `${mainUrl}/playerr/...` olarak yeniden yazılır.
4. Player sayfasındaki `sources:` script'i bulunur; `getAndUnpack(...)` ile packed JS çözülür.
5. `file_link="..."` alınır; `base64Decode(...)` ile **gerçek `m3u8`/video URL'i** üretilir; `ExtractorLinkType` `INFER_TYPE`.
6. `tracks: [...]` içindeki `kind == "captions"` altyazılar `subtitleCallback(SubtitleFile(...))` ile verilir.

Bu repo **tek provider/site** olarak kalır. Ancak site, kendi player sayfasından (`${mainUrl}/playerr/...` vb.) çıkan **video CDN/stream URL'lerini** oynatma için kullanır; bu repo başka *film sitesi* eklemez, DRM kırmaz.

## Kurulum (CloudStream)

### Hazır `.cs3` ile

1. `./gradlew make makePluginsJson` ile derleyin (bkz. aşağı).
2. `HDFilmCehennemi/build/HDFilmCehennemi.cs3` dosyasını CloudStream'de manuel eklenti olarak yükleyin.
3. Sadece **HDFilmCehennemi** eklentisini etkinleştirin; başka kaynak eklemeyin.

### Depo olarak

`repo.json` + `build/plugins.json` yayınlayın. `ailantus` / `REPO` (ve `setRepo(...)` içindeki `ailantus/HDFilmCehennemi-CloudStream`) yerlerini kendi GitHub kullanıcı/depo adınızla değiştirin. CI kullanıyorsanız `GITHUB_REPOSITORY` ortam değişkeni kullanılır.

## Derleme

Gereksinimler: **JDK 17**, **Android SDK**, `ANDROID_HOME`/`ANDROID_SDK_ROOT`.

```bash
./gradlew make            # HDFilmCehennemi/build/HDFilmCehennemi.cs3
./gradlew makePluginsJson # build/plugins.json
```

Notlar:

- Proje, mevcut CloudStream `pre-release` API'siyle derlenecek şekilde `-Xskip-metadata-version-check`, `-Xno-call-assertions`, `-Xno-param-assertions`, `-Xno-receiver-assertions` ve `JvmTarget.JVM_11` kullanır; eski `rating` / `toRatingInt` / `ExtractorLink` uyarıları `@file:Suppress("DEPRECATION", "DEPRECATION_ERROR")` ile susturulmuştur. (Kaynak `keyiflerolsun/Kekik-cloudstream` `HDFilmCehennemi` eklentisinden türetilmiştir.)
- **Kotlin daemon sorunu:** Çalışma dizini/üst klasör adı **ASCII olmayan karakter** içeriyorsa (örn. `Varsayılan`, `Belgeler`, `ı`, `ş`, `ğ`) veya **boşluk** içeriyorsa Kotlin derleyici daemon'u kaynak yollarını bozabilir. Bu durumda projeyi ASCII bir yola kopyalayın veya `-Dkotlin.daemon.enabled=false -Dkotlin.incremental=false` kullanın. Bu derleme ortamında proje `/tmp/opencode/HDFilmCehennemi-CloudStream` altında ASCII yola kopyalanarak `BUILD SUCCESSFUL` doğrulanmıştır.
- `version` (`HDFilmCehennemi/build.gradle.kts`) değişince artırın ki CloudStream güncellesin.
- `mainUrl` `https://www.hdfilmcehennemi.nl` olarak ayarlıdır (sonda `/` ile aynı site).
- Başka site eklemek isterseniz `settings.gradle.kts`'e yeni modül eklemeyin; bu proje "sadece bu site" için hazırlanmıştır.

## Dosya yapısı

```
HDFilmCehennemi-CloudStream/
  build.gradle.kts
  settings.gradle.kts          # include("HDFilmCehennemi") tek satır
  gradle.properties
  repo.json
  LICENSE                      # GPL-3.0
  gradlew / gradlew.bat / gradle/wrapper/...
  HDFilmCehennemi/
    build.gradle.kts
    src/main/AndroidManifest.xml
    src/main/kotlin/com/keyiflerolsun/
      HDFilmCehennemi.kt        # MainAPI + loadLinks
      HDFilmCehennemiPlugin.kt  # @CloudstreamPlugin + registerMainAPI
```

## Telif / DRM

Kaynak kod GPL-3.0'tır. `https://www.hdfilmcehennemi.nl` ve sitenin kullandığı video barındırma/CDN'lerin kendi kuralları ve telif durumu ayrıca geçerlidir. Bu eklenti **DRM (Widevine/FairPlay vb.) kırmaz**; yalnızca CloudStream'e `ExtractorLink` verir. Telifli içeriği indirmek/yeniden dağıtmak kullanıcının sorumluluğundadır.
