# 🔐 Android Application Security 101 - ESCAPE.APK Lab

![ESCAPE.APK oyun ekranı](screenshots/escape-apk-oyun-ekrani.png)

---

## 📖 Hakkında

Bu repo, Android uygulama güvenliğine başlamak isteyenler için hazırlanmıştır. İçinde **ders notu**, öğrendiklerinizi denemeniz için bir **lab uygulaması** ve lab'ın adım adım **çözümü (writeup)** bulunur. Önce notları okumanız, sonra lab'ı kendi başınıza çözmeye çalışmanız, takıldığınız yerde de writeup'a bakmanız öneririm.

### 📘 Ders Notu: *Android Application Security 101*

[`ders-notu/`](ders-notu/) klasöründeki not beş bölümden oluşur. Her bölüm bir öncekinin üzerine kuruludur. Terminal kullanmaya dair temel bir aşinalık dışında ön bilgi gerekmez.

**1. Neden Android Uygulama Güvenliği?** Telefonların bugün cüzdanımız, kimliğimiz ve anahtarımız haline geldiğinden yola çıkar. Mobil saldırıların üç ana kaynağını anlatır: kullanıcının kandırılıp cihazına zararlı uygulama kurdurulması, uygulamanın kendi geliştirme hataları ve mobil uygulamanın konuştuğu sunucu (API) tarafındaki zafiyetler. Bir uygulama hacklendiğinde neler olabileceği, bunun ne kadar kritik olduğu ve bir mobil güvenlik uzmanının günlük işinde neler yaptığı da bu bölümde ele alınır.

**2. Android Mimarisi ve Uygulamaların Çalışma Şekli:** Android yazılım yığınını katman katman inceler ve her uygulamanın kendi "odasında" çalışmasını sağlayan sandbox modelini açıklar. Java/Kotlin kodunun nasıl derlendiğini adım adım anlatır: DEX'e dönüştürme, R8 ile küçültme ve karartma, kaynakların derlenmesi, native kod, paketleme ve imzalama, cihazda `dex2oat` ile derleme. Dalvik, ART, JIT ve AOT kavramlarını karşılaştırır. Ardından dört temel bileşeni (Activity, Service, Broadcast Receiver, Content Provider) tanıtır ve Activity yaşam döngüsüne odaklanır. Yaşam döngüsünün güvenlik açısından neden önemli olduğunu da gösterir: root ve emülatör kontrollerinin nerede yapıldığı, oturum yönetimi, kaydedilen durum verisi, akış atlatma, task hijacking ve tapjacking.

**3. APK, Kaynak Kod, apktool ve jadx:** Elimizdeki bir uygulamanın kaynak koduna nasıl ulaşabileceğimizi anlatır. `apktool`, binary manifest'i ve kaynakları okunur XML'e, DEX'i de smali'ye çevirir. `jadx` ise DEX'i doğrudan okunabilir Java koduna dönüştürür. Bölüm iki aracın kurulumunu, kullanımını ve aralarındaki farkları gösterir. Bu araçlarla neler bulunabileceğini de listeler: koda gömülü gizli bilgiler, sunucu adresleri ve API uç noktaları, manifest'teki riskli yapılandırmalar, SSL pinning, güvensiz veri depolama ve kriptografi, WebView kullanımı, log'lar.

**4. APK Dosyasının İç Yapısı:** APK'nın aslında bir ZIP arşivi olduğunu gösterir ve içindeki her parçayı tek tek açıklar: `AndroidManifest.xml`, `classes.dex`, `resources.arsc`, `res/`, `assets/`, `lib/` ve imza bilgilerini taşıyan `META-INF/`. Bir güvenlik araştırmacısının bakması gereken ilk yer olan manifest burada ayrıntılı incelenir: paket adı, SDK sürümleri, izinler ve `protectionLevel`, `allowBackup`/`debuggable`/`usesCleartextTraffic` gibi güvenlik bayrakları ve **`exported`** bileşenler. Bölüm APK, AAB ve split APK farkıyla kapanır.

**5. ADB: Bilgisayar ile Telefonu Konuşturmak:** ADB'nin istemci, sunucu ve daemon mimarisini açıklar. Telefonda geliştirici seçeneklerini ve USB hata ayıklamayı açmayı, ADB'yi kurmayı, ilk bağlantıda çıkan sorunları gidermeyi ve kablosuz ADB'yi adım adım anlatır. `adb shell` ile cihazın içinde dolaşmayı ve kurulu bir uygulamanın APK'sını bilgisayara çekmeyi gösterir. Son olarak, lab'ın da temelini oluşturan **`am start` ile bir Activity'yi dışarıdan başlatmayı ve ona Intent verisi göndermeyi** öğretir. Bölüm bir hızlı başvuru kartıyla biter.

### 🎮 Lab: `ESCAPE.APK`

`ESCAPE.APK`, bir "escape room" oyunu kılığına girmiş, intentionally vulnerable bir eğitim uygulamasıdır. Oyuncu bir laboratuvarda mahsur kalmış "Zero" adlı karakterdir; her oda, gerçek bir Android güvenlik kavramını öğreten bir bulmacadır. Oyunu "oyun içinden" bitirmek mümkün değildir - ilerlemek için APK'yı **dışarıdan** analiz etmek ve `adb` ile komut göndermek gerekir.

### 🧩 Writeup

[`WRITEUP.md`](WRITEUP.md), lab'ın oda oda çözümünü içerir. Manifest üzerinden saldırı yüzeyinin nasıl çıkarıldığını, her flag parçasının hangi zafiyetle elde edildiğini, OWASP Mobile Top 10 eşleştirmelerini ve gerçek dünyada bu açıkların nasıl kapatılacağına dair önerileri bulabilirsiniz.

## 📂 Repo Yapısı

```
.
├── README.md
├── WRITEUP.md                     # Lab çözümü 
├── ders-notu/
│   └── siber-kita-ders-notu-4-android-security-101.pdf
├── lab/
│   └── ESCAPE.apk                 # Eğitim amaçlı, bilerek açıklı uygulama
└── screenshots/
    └── escape-apk-oyun-ekrani.png
```

## 🎯 Öğrenme Hedefleri

| Konu | Lab'daki karşılığı |
|------|--------------------|
| AndroidManifest.xml ile saldırı yüzeyi çıkarma | Gizli exported Activity'lerin keşfi |
| Exported Activity + Intent extra istismarı | `.Door` kapısı |
| Koda gömülü (hardcoded) sırlar | Yönetici bilgisayarı |
| Custom action ile gizli bileşen tetikleme | `.Passage` geçidi |
| Encoding ≠ Encryption (Base64) | Son flag parçası |

## 🛠️ Gereksinimler

- JDK 17+ (`apktool` ve `jadx` için)
- [`apktool`](https://apktool.org/), [`jadx`](https://github.com/skylot/jadx)
- `adb` (Android Platform Tools)
- Android emülatör ya da test için ayrılmış bir cihaz (**kişisel telefonunuzu kullanmayın**)

## 🚀 Başlangıç

```bash
git clone https://github.com/simge-yigit/android-security-101-escape-apk.git
cd android-security-101-escape-apk

# Uygulamayı emülatöre/cihaza kur
adb install lab/ESCAPE.apk

# Statik analize başla
apktool d lab/ESCAPE.apk -o apk-decompiled
jadx -d jadx-out lab/ESCAPE.apk
```

Hedef üç flag parçasını toplayıp `FLAG{...}` biçimindeki ana bayrağı birleştirmek.

## 🧩 Çözüm

Önce kendiniz deneyin. Takılırsanız çözüm burada: **[WRITEUP.md](WRITEUP.md)** 


