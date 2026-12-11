# ESCAPE.APK — Lab APK Güvenlik Writeup

> Android statik analiz & exported bileşen istismarı eğitimi
> **Paket:** `com.simge.escaperoom` · **Uygulama adı:** ESCAPE.APK
> Hazırlayan: Simge Yiğit

---

## 0. Özet

`ESCAPE.APK`, bir "escape room" oyunu kılığına girmiş, **bilinçli olarak güvenlik açıklı** (intentionally vulnerable) bir eğitim uygulamasıdır. Oyuncu bir laboratuvarda mahsur kalmış "Zero" adlı karakterdir; her oda, gerçek bir Android güvenlik kavramını öğreten bir bulmacadır. Oyunu "oyun içinden" bitirmek mümkün değildir - ilerlemek için APK'yı **dışarıdan** analiz etmek ve `adb` ile komut göndermek gerekir.

Hedef, üç flag parçasını toplayıp ana bayrağı birleştirmektir:

| Parça | Değer | Nereden | İstismar edilen zafiyet |
|-------|-------|---------|--------------------------|
| 1/3 | `ANDROID` | `.Door` kapısı | Exported Activity + Intent extra |
| 2/3 | `ESCAPE` | Yönetici bilgisayarı | Koda gömülü (hardcoded) şifre |
| 3/3 | `MASTER` | `.Passage` geçidi | Gizli exported Activity + custom action + Base64 |

---

## 1. Ortam ve Araçlar

| Araç | Amaç |
|------|------|
| `apktool` | APK'yı smali + kaynaklara açmak (manifest'i okunur hale getirir) |
| `jadx` / `jadx-gui` | DEX → okunabilir Java/Kotlin kaynak |
| `adb` | Cihaza/emülatöre Intent göndermek (`am start`) |
| `base64`, `sha256sum` | Parça çözme ve doğrulama |

```bash
# APK'yı aç
apktool d app-release.apk -o apk-decompiled
jadx -d jadx-out app-release.apk

# Cihazdaki bir uygulamanın APK'sını çekmek için :
adb shell pm path com.simge.escaperoom
adb pull /data/app/.../base.apk
```

---

## 2. Saldırı Yüzeyi — AndroidManifest.xml

> **Ders:** Manifest, uygulamanın haritasıdır. İlk bakılacak yer burasıdır.

```xml
<application android:allowBackup="false" android:debuggable=(yok)>

  <!-- Giriş noktası -->
  <activity android:name=".MainActivity" android:exported="true">
      <intent-filter> ... MAIN / LAUNCHER ... </intent-filter>
  </activity>

  <!-- ⚠️ Exported, in-game menüde görünmeyen "kapı" -->
  <activity android:name=".Door" android:exported="true"
            android:noHistory="true" android:excludeFromRecents="true"/>

  <!-- ⚠️ Exported + özel action'lı gizli geçit -->
  <activity android:name=".Passage" android:exported="true" android:noHistory="true">
      <intent-filter>
          <action android:name="OPEN_PASSAGE"/>
          <category android:name="android.intent.category.DEFAULT"/>
      </intent-filter>
  </activity>

  <!-- Tuzak: exported DEĞİL, sadece finish() çağırır -->
  <activity android:name=".Exit" android:exported="false"/>
</application>
```

**Çıkarımlar:**
- `.Door` ve `.Passage` → `exported="true"`. Yani **uygulama dışından**, başka bir uygulama veya `adb` ile başlatılabilir. Oyun içi menüde görünmezler; sadece manifest'te "yaşarlar".
- `.Exit` → `exported="false"` ve hemen `finish()` eder. Oyundaki "kaynakla kapatılmış EXIT kapısı" tam da budur: çıkış beklediğin yerde değil.
- SDK: `minSdk=26`, `targetSdk=36`. Uygulama ağ izni istemiyor — tamamen çevrimdışı eğitim ortamı.

İyi uygulamalar da var: `allowBackup="false"`, `debuggable` ayarlanmamış (release build).

---

## 3. Oda Oda Çözüm (Walkthrough)

### Oda 1 — LAB-01 (Giriş / oryantasyon)

Oyuncu bir lab yatağında uyanır. Toplanabilir ipucu eşyaları:
- **Pirinç anahtar** (kitaplığın arkasında) → çekmeceyi açar.
- **LAB-01 anahtar kartı** (çekmecede) → metal kapıyı açıp Oda 2'ye geçirir.
- **MEMO: APK NEDİR?** → "APK bir ZIP'tir: manifest (harita) + classes.dex (kod) + kaynaklar + imza. JADX onu geri okuyabilir." Bu, oyuncuyu statik analize yönlendiren didaktik ipuçtur.

Bu oda bir zafiyet içermez; araç setini tanıtır.

---

### Oda 2 — Kapı B-02 · **Parça 1/3 = `ANDROID`**

**Zafiyet:** Yetkilendirme kontrolü yapan exported bir Activity (`.Door`), kimlik doğrulaması olmadan uygulama dışından tetiklenebiliyor.

Oyun içi "GÜVENLİK KAPISI B-02" bilerek reddeder. Panel, bileşen adını (`.Door`) ve beklediği tek extra'yı (`key`) gösterir. Bozuk terminal `adb shell am start` sözdizimini öğretir. Buruşuk teknisyen notunda anahtar yazılıdır.

`.Door` içindeki mantık:

```kotlin
// Door.kt (jadx ile geri çevrildi)
const val DOOR_KEY = "OPEN"
const val EXTRA_KEY = "key"

override fun evaluate(intent: Intent): AuthResult {
    val key = intent.getStringExtra(EXTRA_KEY)
    if (key == null)        return deny("MISSING EXTRA: key")
    if (key != DOOR_KEY)    return deny("INVALID KEY")   // büyük harf önemli
    SaveManager.setExternalFlag(this, EXT_DOOR_ROOM02)   // ← kalıcı ilerleme
    return AuthResult(ok = true, "ACCESS GRANTED", ...)  // fragment 1/3
}
```

**İstismar:**

```bash
adb shell am start -n com.simge.escaperoom/.Door --es key OPEN
```

Ekranda "ACCESS GRANTED → DOOR B-02 AUTHORIZED" belirir, `SaveManager` kalıcı bir dış bayrak (`door_room02_unlocked`) yazar ve oyuna dönünce kapı açık olur. Güvenlik paneli **Parça 1/3: `ANDROID`** basar.

> **Ders (OWASP MASVS-PLATFORM / Mobile Top 10 M1 — Improper Credential/Platform Usage):** Bir Activity `exported="true"` ise, uygulamanın kendi UI akışınızın onu çağıracağına güvenemezsiniz. Herkes `am start` ile veri geçirip "yetki" alabilir. Kritik işlemler exported bileşenlerde yapılmamalı; yapılacaksa imza-seviyesi `permission` ve çağıran doğrulaması gereklidir.

---

### Oda 3 — Sunucu Odası · **Parça 2/3 = `ESCAPE`**

**Zafiyet:** Yönetici parolası uygulama koduna gömülü (hardcoded).

"KİLİTLİ BİLGİSAYAR" `admin` kullanıcısı için parola ister. Geliştirici notu (oyun içi) itiraf eder: *"Yönetici şifresini uygulama koduna gömdüm. Bakılacak yer APK'nın kendisi."*

APK'da `password`/`admin` araması doğrudan sınıfı verir:

```kotlin
// AdminCredentials.kt
object AdminCredentials {
    const val ADMIN_USERNAME = "admin"
    const val ADMIN_PASSWORD = "PIXEL_7429"     

    fun verify(input: String): Boolean =
        input.trim().uppercase(Locale.ROOT) == ADMIN_PASSWORD
}
```

**İstismar:** Oyun içindeki admin giriş ekranına `PIXEL_7429` yazmak yeterli (`verify()` büyük/küçük harf duyarsız olduğu için `pixel_7429` de kabul edilir).

Giriş başarılı olunca terminal şunu döker:

```
> AUTHENTICATED AS: admin
> WELCOME BACK, DR. KESSLER.
> RECOVERED FILE: fragment_2.txt
  FLAG FRAGMENT 2/3: ESCAPE
```

Ayrıca bir "okunmamış posta", bir sonraki odanın (gizli geçit) ipucunu verir: *"B-4 geçit kontrolcüsü bir Intent dinliyor… manifest haritadır."*

> **Ders (M1/M10 — Hardcoded Secrets / Insufficient Cryptography):** İstemciye dağıtılan hiçbir sır gizli değildir. `strings`, `grep`, JADX ile saniyeler içinde bulunur. Parolalar/anahtarlar sunucu tarafında tutulmalı; istemcide zorunluysa Android Keystore + kullanıcı kimlik doğrulaması kullanılmalıdır. Düz string karşılaştırması ile "doğrulama" güvenlik sağlamaz.

---

### Oda 4 — Bakım Katı · **Parça 3/3 = `TUFTVEVS` → `MASTER`**

**Zafiyet:** Menüde hiç görünmeyen, ama manifest'te tanımlı gizli bir exported Activity (`.Passage`), özel bir `action` ile tetiklenebiliyor. Ayrıca son parça "şifrelenmiş" gibi sunulsa da aslında yalnızca Base64 ile **kodlanmış**.

Önce tuzak: "ÇIKIŞ KAPISI" (`.Exit`) kaynakla kapalıdır — kodda `onCreate` → `finish()`, üstelik `exported="false"`. Yırtık kroki ipucu verir: *"gizli geçit, AndroidManifest.xml'de tanımlı gizli ve exported bir Activity ile açılır."*

`.Passage` mantığı:

```kotlin
// Passage.kt
const val ACTION_OPEN_PASSAGE = "OPEN_PASSAGE"

override fun evaluate(intent: Intent): AuthResult {
    val action = intent.action
    if (action == null || action == "android.intent.action.MAIN")
        return deny("SIGNAL RECEIVED... NO ACTION")      // -a eksik
    if (action != ACTION_OPEN_PASSAGE)
        return deny("WRONG ACTION")
    SaveManager.setExternalFlag(this, EXT_PASSAGE)        // passage_open
    return AuthResult(ok = true, "PASSAGE OPENED", ...)   // fragment 3/3: TUFTVEVS
}
```

**İstismar** — manifest'teki `<action>` adını birebir kullanarak:

```bash
adb shell am start -n com.simge.escaperoom/.Passage -a OPEN_PASSAGE
```

Geçit açılır ve **Parça 3/3: `TUFTVEVS`** (Base64) verilir. Çözme:

```bash
$ echo TUFTVEVS | base64 -d
MASTER
```

Bu aynı değer kodda da sabittir: `VaultKeyMaterial.FRAGMENT_3_BASE64 = "TUFTVEVS"`.

> **Ders (Encoding ≠ Encryption):** Base64 bir **kodlamadır**, şifreleme değildir. Anahtar gerektirmez; herkes çözebilir. Hassas veriyi Base64'le "gizlemek" yaygın bir yanılgıdır.
>
> **Ders (Gizlilik yoluyla güvenlik çalışmaz):** `.Passage` hiçbir menüde yok — ama manifest'te tanımlı olmak zorunda. Bir bileşeni "saklamak" onu güvenli yapmaz; exported olduğu sürece keşfedilip çağrılabilir.

---

### Oda 5 — Kontrol Odası · Ana Bayrağı Birleştirme

Monitör duvarı biçimi gösterir: `FLAG{PARÇA1_PARÇA2_PARÇA3}`. Merkezi bilgisayar (KASA) son doğrulamayı ister.

`VaultKeyMaterial` girilen değeri normalize edip (trim → uppercase → boşlukları sil → `FLAG{...}` ile sar) SHA-256'sını sabit hash ile karşılaştırır:

```kotlin
fun isMasterFlag(input: String): Boolean =
    sha256(normalize(input)) == MASTER_FLAG_SHA256
    // = e404636d2ff9a32f88716f38609283f269488503012bdac1bf3c529431acaec9
```

Üç parçayı sırayla birleştir:

```
ANDROID  +  ESCAPE  +  MASTER
      → FLAG{ANDROID_ESCAPE_MASTER}
```

Girilince kasa açılır, kaçış sahnesi oynar. **Oyun tamamlandı.**

> Not: Hash doğru girdiden türetildiği için, ana bayrağı oyunu hiç oynamadan — sadece üç parçayı APK'dan statik olarak çıkarıp — doğrudan birleştirmek mümkündür. Zaten eğitimin amacı budur.

---

## 4. Güvenlik Bulguları Özeti

| # | Bulgu | Konum | Önem | OWASP Mobile Top 10 |
|---|-------|-------|------|----------------------|
| 1 | Exported Activity'de kimlik doğrulamasız "yetkilendirme" | `.Door`, `.Passage` | Yüksek | M1 — Improper Credential Usage / M8 — Security Misconfiguration |
| 2 | Koda gömülü yönetici parolası (`PIXEL_7429`) | `AdminCredentials` | Kritik | M1 / M10 — Insufficient Cryptography |
| 3 | Hassas veri Base64 ile "gizlenmiş" | `VaultKeyMaterial.FRAGMENT_3_BASE64` | Orta | M10 — Insufficient Cryptography |
| 4 | Gizlilik yoluyla güvenlik (menüde olmayan ama exported bileşen) | `.Passage` | Orta | M8 — Security Misconfiguration |
| 5 | İstemci tarafı güven sınırı (tüm kontrol mantığı cihazda) | Tüm `evaluate()` akışı | Bilgilendirici | M4 — Insufficient Input/Output Validation |

**Bağlam notu:** Bu bulgular **kasıtlıdır ve eğitim amaçlıdır**. Uygulamanın kendi açıklamasında belirtildiği gibi: *"Bu uygulama eğitim için BİLEREK GÜVENLİK AÇIKLI yapıldı. İnternet erişimi ve izni yoktur, hiçbir veri toplamaz."* Gerçek bir sızma testi raporunda bunlar düzeltilmesi gereken açıklar olarak listelenir.

---

## 5. Gerçek Dünyada Düzeltme Önerileri

- **Exported bileşenler:** Gerçekten dışarıya açık olması gerekmiyorsa `exported="false"`. Gerekiyorsa `android:permission` (tercihen `signature` seviyesi) tanımla ve `evaluate` içinde çağıranı doğrula (`getCallingPackage` / imza kontrolü).
- **Sırlar:** Hiçbir parola/anahtar APK'ya gömülmez. Kimlik doğrulama sunucuda yapılır; cihazda tutulması zorunlu anahtarlar Android Keystore'da, kullanıcı doğrulamasına bağlı saklanır.
- **Kriptografi:** "Gizleme" için Base64/XOR/ROT13 kullanma. Gizlilik gerekiyorsa kimliği doğrulanmış şifreleme (AES-GCM) + Keystore.
- **Güven sınırı:** Güvenlik kararları istemcide verilemez; istemci her zaman saldırganın kontrolündedir.

---

## 6. Hızlı Referans — Tüm İstismar Komutları

```bash
# Parça 1/3 — exported kapı
adb shell am start -n com.simge.escaperoom/.Door --es key OPEN          # → ANDROID

# Parça 2/3 — hardcoded parola (JADX ile bulunur: AdminCredentials.ADMIN_PASSWORD)
#   oyun içi admin ekranına gir:  PIXEL_7429                            # → ESCAPE

# Parça 3/3 — gizli exported geçit + custom action
adb shell am start -n com.simge.escaperoom/.Passage -a OPEN_PASSAGE     # → TUFTVEVS
echo TUFTVEVS | base64 -d                                              # → MASTER

# Ana bayrak
#   FLAG{ANDROID_ESCAPE_MASTER}
printf '%s' "FLAG{ANDROID_ESCAPE_MASTER}" | sha256sum                  # doğrulama
```

---

