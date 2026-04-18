# 📄 Bestesarmal - Detaylı Teknik Ürün Spesifikasyonu (PRD)

**Versiyon:** 1.1 (MVP)

**Hazırlayan:** Technical Product Owner (TPO)

**Platform:** iOS Özel (Apple TestFlight Kapalı Beta)

## 1. EKRAN HARİTASI VE UI/STATE GEREKSİNİMLERİ (SwiftUI Views)

Uygulamanın mimarisi gereği iOS tarafında inşa edilecek ekranlar ve bu ekranların taşıyacağı durumlar (state) aşağıdadır:

### 1.1. `SplashView` (Başlangıç ve Yönlendirme)

- **Görevi:** Uygulama açıldığında saniyelik olarak gösterilir. Cihazın `Keychain` veya `UserDefaults` alanında geçerli bir JWT (Token) olup olmadığını kontrol eder.
- **State:** `isCheckingAuth` (Boolean)
- **Aksiyon:** Token geçerliyse `FeedView`'a, geçersiz veya yoksa `LoginView`'a yönlendirir.

### 1.2. `LoginView` (Kimlik Doğrulama Ekranı)

- **Görevi:** Kullanıcıyı sisteme dahil eder.
- **UI Komponentleri:** Logo, "Apple ile Giriş Yap" (Native Sign in with Apple butonu), "Google ile Giriş Yap" butonu.
- **State:** `isLoading` (API isteği atıldığında butonları disable etmek ve spinner göstermek için).

### 1.3. `FeedView` (Ana Akış - Beste Kürsüsü)

- **Görevi:** İçeriklerin dikeyde (TikTok benzeri) tüketildiği ana ekran.
- **UI Komponentleri:** * Tam ekran `VideoPlayer` (Muted/Unmuted state ile).
  - Sağ alt köşede dikey ikon seti: Kullanıcı Avatarı, `Omuz Ver` butonu (dolu/boş state), `Şikayet Et` butonu.
  - Sol alt köşede: Kullanıcı Adı, Beste Açıklaması, Etiketler.
  - Üst Tab: "En Yeniler" ve "Popüler" geçiş butonları.
- **State:** `feedItems` (Array), `nextCursor` (String), `isFetching` (Boolean), `activeVideoIndex` (Int - ekranda oynayan videoyu bilmek için).

### 1.4. `UploadView` (Beste Yükleme Ekranı)

- **Görevi:** Kamera veya galeriden medyanın seçilip, sıkıştırılıp yüklendiği ekran.
- **UI Komponentleri:** Galeri seçici, Video önizleme, Açıklama `TextField`'ı (Max 150 karakter), Yükle Butonu.
- **State:** `selectedVideo` (Data), `uploadProgress` (Float 0.0 - 1.0), `isCompressing` (Boolean).

### 1.5. `ProfileView` (Kullanıcı Profili)

- **Görevi:** Kullanıcının kendi bilgilerini ve "Omuz" istatistiklerini gördüğü ekran.
- **UI Komponentleri:** Profil fotoğrafı, Kullanıcı Adı, "Toplam Omuz" sayacı, Biyografi `Text`, Çıkış Yap butonu.

## 2. EPIC, USER STORY VE KABUL KRİTERLERİ (Acceptance Criteria)

Aşağıdaki hikayeler, BPO'nun MVP isterlerinin tam teknik karşılıklarıdır ve BDD (Behavior-Driven Development) formatında hazırlanmıştır.

### EPIC 1: Kimlik Doğrulama ve Güvenli Oturum Yönetimi

**User Story 1.1: Apple ile Native Giriş**

> Bir kullanıcı olarak, Apple hesabım ile tek tıkla uygulamaya giriş yapmak istiyorum, böylece şifre hatırlamak veya uzun formlar doldurmak zorunda kalmam.

- **Kabul Kriterleri (Acceptance Criteria):**
  - **GIVEN (DURUM):** Kullanıcı `LoginView` ekranındayken.
  - **WHEN (EYLEM):** "Apple ile Giriş Yap" butonuna tıkladığında.
  - **THEN (SONUÇ 1):** iOS Native Apple Login pop-up'ı açılmalıdır.
  - **THEN (SONUÇ 2):** Başarılı doğrulama sonrası dönen `identityToken` FastAPI `POST /api/v1/auth/apple` uç noktasına gönderilmelidir.
  - **THEN (SONUÇ 3):** Backend'den dönen özel `JWT`, iOS `Keychain`'e güvenli bir şekilde kaydedilmeli ve kullanıcı `FeedView`'a yönlendirilmelidir.
  - **THEN (SONUÇ 4 - HATA):** Eğer API 500 dönerse veya internet yoksa, ekranda "Sunucuya ulaşılamadı, lütfen tekrar deneyin" uyarısı (Toast/Alert) çıkmalıdır.

### EPIC 2: Beste Kürsüsü ve Video Performansı

**User Story 2.1: Kesintisiz Video Kaydırma (Infinite Scroll Pagination)**

> Bir kullanıcı olarak, ana sayfada videoları yukarı kaydırdıkça yeni bestelerin kesintisiz ve bekleme yapmadan gelmesini istiyorum.

- **Kabul Kriterleri:**
  - **GIVEN:** Kullanıcı `FeedView` ekranındaysa ve ilk 10 videoyu API'den çekmişse.
  - **WHEN:** Ekranda gösterilen dizinin 7. (sondan 3.) videosuna kaydırdığında (scroll ettiğinde).
  - **THEN (SONUÇ 1):** Uygulama arka planda sessizce `GET /api/v1/chants/feed?cursor=XYZ` isteğini atmalıdır.
  - **THEN (SONUÇ 2):** Yeni gelen videolar mevcut `feedItems` dizisinin sonuna eklenmelidir.
  - **THEN (SONUÇ 3):** Yalnızca ekranda tam olarak odaklanmış (`activeVideoIndex`) video otomatik olarak (auto-play) oynamalı, diğerleri duraklatılmış (paused) halde beklemelidir.

**User Story 2.2: Omuz Ver (Optimistic UI Beğeni)**

> Bir kullanıcı olarak, beğendiğim bir besteye "Omuz Ver" butonuna basarak destek olmak ve bu butonun anında dolduğunu görmek istiyorum.

- **Kabul Kriterleri:**
  - **GIVEN:** Kullanıcı bir beste izliyorsa ve bu besteye henüz omuz vermemişse (Buton boş).
  - **WHEN:** "Omuz Ver" butonuna tıkladığında.
  - **THEN (SONUÇ 1):** API cevabı beklenmeden buton *anında* dolu duruma geçmeli ve sayıyı lokalde 1 artırmalıdır (Optimistic UI).
  - **THEN (SONUÇ 2):** Arka planda `POST /api/v1/chants/{id}/shoulder` isteği atılmalıdır.
  - **THEN (SONUÇ 3 - HATA YÖNETİMİ):** Eğer API isteği başarısız olursa (örneğin timeout), buton tekrar boş duruma dönmeli, sayı 1 azaltılmalı ve kullanıcıya "İşlem başarısız oldu" uyarısı verilmelidir.
  - **THEN (SONUÇ 4 - DEBOUNCE):** Kullanıcı butona saniyede 5 kez bassa bile, Swift tarafında 500ms *debounce* uygulanmalı, sunucuya sadece tek bir nihai karar iletilmelidir (spam koruması).

### EPIC 3: Video Yükleme ve Limit Yönetimi

**User Story 3.1: İstemci Tarafında Video Sıkıştırma ve Yükleme**

> Bir içerik üreticisi olarak, telefonumdaki bir videoyu seçip platforma yüklemek istiyorum.

- **Kabul Kriterleri:**
  - **GIVEN:** Kullanıcı `UploadView` ekranında galeriden bir video seçtiğinde.
  - **WHEN:** "Yükle" butonuna tıkladığında.
  - **THEN (SONUÇ 1 - VALİDASYON):** Video uzunluğu 60 saniyeden uzunsa yükleme başlamamalı ve kullanıcıya "Maksimum 60 saniyelik video yükleyebilirsiniz" hatası verilmelidir.
  - **THEN (SONUÇ 2 - KOMPRESYON):** Uygulama, Swift `AVFoundation` kullanarak videoyu cihazda 720p (veya max 50MB) olacak şekilde sıkıştırmalıdır.
  - **THEN (SONUÇ 3 - PRE-SIGNED URL):** FastAPI'den alınan S3 linkine `PUT` isteği ile dosya yüklenmeli, ekranda `uploadProgress` güncellenerek gerçek zamanlı bir ilerleme çubuğu (progress bar) gösterilmelidir.
  - **THEN (SONUÇ 4 - SENKRONİZASYON):** S3 yüklemesi %100 olduğunda, `POST /api/v1/chants` ile açıklama ve video linki veritabanına yazılmalıdır.

**User Story 3.2: Haftalık Yükleme Limiti (Kota)**

> Bir kullanıcı olarak, haftalık yükleme limitim dolduğunda sistemin beni engellemesini ve sınırımı bilmemi istiyorum.

- **Kabul Kriterleri:**
  - **GIVEN:** Kullanıcının `upload_limit` değeri 1 ve `current_usage` değeri 1 ise.
  - **WHEN:** Kullanıcı `UploadView` ekranını açmaya çalıştığında veya yeni bir yükleme isteği attığında.
  - **THEN (SONUÇ 1):** Backend, yeni yükleme isteğine `HTTP 403 Forbidden` ve özel bir hata kodu (örn: `ERROR_QUOTA_EXCEEDED`) dönmelidir.
  - **THEN (SONUÇ 2):** Swift uygulaması bu hatayı yakalayıp kullanıcıya "Haftalık beste yükleme limitinizi doldurdunuz. Limitler her Pazartesi sıfırlanır." pop-up'ını göstermelidir.

### EPIC 4: Oto-Moderasyon Sistemi

**User Story 4.1: Şikayet Mekanizması ve Gizleme**

> Bir kullanıcı olarak, uygunsuz bulduğum bir besteyi şikayet edebilmek istiyorum.

- **Kabul Kriterleri:**
  - **GIVEN:** Kullanıcı akışta bir video izlerken "Şikayet Et" butonuna tıkladığında.
  - **WHEN:** Çıkan onay kutusunda "Evet, Şikayet Et" seçeneğini seçtiğinde.
  - **THEN (SONUÇ 1):** API'ye `POST /api/v1/chants/{id}/report` isteği atılmalıdır. Kullanıcıya "Şikayetiniz alındı" uyarısı verilip video anında ekrandan kaydırılmalıdır (lokal listeden silinmelidir).
  - **THEN (SONUÇ 2 - BACKEND KURALI):** Eğer bu istek sonucunda veritabanında o besteye ait `report_count` değeri 10'a ulaşırsa, bir veritabanı tetikleyicisi (trigger) veya FastAPI mantığı, o bestenin `status` kolonunu anında `hidden` olarak güncellemelidir.

## 3. GLOBAL TEKNİK KURALLAR (Technical Constraints)

1. **JWT Expiration & Refresh:** Token'ın ömrü 7 gün olmalıdır. Token süresi dolduğunda (API 401 Unauthorized döndüğünde), Swift uygulaması kullanıcıyı sessizce `LoginView` ekranına atmalı ve oturumu temizlemelidir (MVP için Refresh Token karmaşasına girilmeyecektir).
2. **API Yanıt Formatı:** API'den dönecek tüm başarılı cevaplar ve hatalar standart bir JSON zarfında (envelope) dönmelidir.
  - *Başarılı:* `{ "success": true, "data": { ... } }`
  - *Hata:* `{ "success": false, "error": { "code": "ERR_CODE", "message": "Kullanıcı dostu mesaj" } }`
3. **App Store Gereksinimleri (Kritik):** Apple App Store İnceleme yönergeleri gereği, eğer uygulamada kullanıcı üretimi içerik (UGC - User Generated Content) varsa; "Kullanıcıyı Engelle" (Block User) ve "İçeriği Şikayet Et" (Report Content) zorunludur. MVP'de Şikayet Et mevcuttur. "Kullanıcıyı Engelle" özelliği ise uygulamanın reddedilmemesi için Swift tarafında lokal olarak (o kullanıcının ID'sini cihazda blok listesine alıp Feed'de filtreleyerek) geçici bir çözümle MVP'ye dahil edilmelidir.
4. 

