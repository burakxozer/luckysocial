# Lucky Social V1.2.1 — Kurulum (bozer)

**Durum:** Projeye özel kaynak kodu. Gerçek Supabase, Google, Meta, Upload-Post ve iPhone bildirimleri bu ortamdan kurulmadı/test edilmedi. Aşağıdaki kurulum gereklidir. Üretim öncesi küçük test videoları kullan. V1.1 tasarım ve logo korunmuştur. Bu paket yeni, boş Supabase projesi içindir.

- Site: https://burakxozer.github.io/luckysocial/
- Supabase: https://ximmegiajkljqcefpkaq.supabase.co (eu-central-1)
- Drive klasörü: https://drive.google.com/drive/folders/1DxIKmL4Im1_5dkHs2_cHSrN6M3Zcdoi8
- OAuth callback (Google ve Instagram): `https://ximmegiajkljqcefpkaq.supabase.co/functions/v1/lucky-api?action=callback`
- HTML public publishable key dahil; hiçbir gizli anahtar dahil değildir.

## V1.2.1 güncellemesi

V1.2 schema.sql başarıyla çalıştırıldıysa tekrar çalıştırma. Sunucu işlevleri ve SQL dosyaları değişmedi. Yeni tanıtım sayfası, ayrı giriş/kayıt akışı ve özgün bildirim logosu ön yüz güncellemesidir. GitHub Pages'e 2. bölümdeki dosyaları (assets/ dahil) yükle. Kurulu PWA yeni service worker'ı aldıktan sonra bildirim ikonu güncellenir; işletim sistemi görünümü değiştirebilir. Gerçek bildirim testi henüz yapılmadı.

## 1. Supabase / yönetici hesabı — GitHub'dan önce

1. https://supabase.com/dashboard/project/ximmegiajkljqcefpkaq → Authentication → Providers/Sign In → Email açık, **Allow new users to sign up geçici olarak kapalı**, Confirm email kapalı; minimum şifre uzunluğu 8. Authentication → URL Configuration → Site URL ve Redirect URLs: `https://burakxozer.github.io/luckysocial/`.
2. SQL Editor → New query → `supabase/schema.sql` TAMAMINI çalıştır. Tablolar, RLS, kullanıcı profili trigger'ı, yayın ve bildirim kuyrukları oluşur.
3. Authentication → Users → Add user → Create new user. Email: `bozer@users.luckysocial.example.com` (uygulama içi teknik adres, gerçek e-posta değil). Kendin güçlü bir şifre belirle; Auto Confirm User seç. Bu işlemi kamuya açmadan önce yap. Üye olma ekranından bozer adı rezerve edilir, ancak asıl koruma sunucu rolüdür.
4. Oluşan kullanıcının UUID'sini kopyala. `supabase/02-admin.sql` içindeki `REPLACE_WITH_BOZER_AUTH_USER_UUID` yerine yalnız o UUID'yi yaz ve SQL Editor'da çalıştır. Sonuç `bozer | admin` olmalı. Normal üyeler `member` olur. Admin kullanıcıları görür; özel video/token/şifreleri göremez. Role client tarafından atanamaz. Bir hesabı silip yeniden oluşturmak yönetici rolünü otomatik geri vermez.
5. Artık Allow new users to sign up aç. Confirm email kapalı kalmalı. Kullanıcılar sadece kullanıcı adı + şifre girer (3–24 Latin harf, rakam ve alt çizgi, küçük harfe çevrilir; şifre 8+). Teknik email eşlemesi Supabase Auth'un gerçek email/password altyapısına dayanır; email doğrulama ve email ile parola kurtarma yoktur. Şifre unutulursa proje sahibi Auth Dashboard üzerinden kimliği doğruladıktan sonra reset işlemini yönetmelidir. Kamuya açık üyelikte kötüye kullanım önlemleri (CAPTCHA, rate limit, kayıt denetimi) ayrıca değerlendirilmelidir.

## 2. GitHub Pages

`luckysocial` reposunun köküne yalnız şu dosyaları yükle: `index.html`, `app.js`, `style.css`, `config.js`, `manifest.webmanifest`, `sw.js`, `assets/` klasörünün tamamı. GitHub → Settings → Pages → Deploy from a branch → main / root. Bu paketteki `supabase/` ve `tools/` yerel kurulum içindir, Pages'e koymana gerek yok. Gizli anahtarları kesinlikle commit etme. Statik HTML'deki OG etiketleri ve logo yeni adrese göre ayarlı.

## 3. Google Cloud: Drive, Picker, YouTube

1. https://console.cloud.google.com/ → yeni bir proje oluştur. APIs & Services → Library → Google Drive API, Google Picker API, YouTube Data API v3 etkinleştir.
2. Google Auth Platform → Branding / Audience / Data Access. App name Lucky Social, gerçek destek ve geliştirici e-postanı gir. External (kişisel Google hesabı) ve ilk test için kendi Google hesabını test kullanıcısı ekle. Scope: `https://www.googleapis.com/auth/drive.file` ve `https://www.googleapis.com/auth/youtube.force-ssl`. Drive kapsamı yalnız uygulamanın oluşturduğu veya Picker ile izin verdiğin dosyalar içindir. Geniş Drive yetkisi istenmez. YouTube kapsamı yükleme, durum sorgusu ve yayın güncellemesi için kullanılır. Production'a geçiş ve gerekli Google incelemeleri tamamlanmalıdır; Testing modunda refresh token çoğunlukla 7 gün geçerlidir. Google politikaları/izinler kullanıcı türüne göre farklı olabilir.
3. Clients → Create client → Web application. Authorized JavaScript origin `https://burakxozer.github.io` (yol yok). Authorized redirect URI `https://ximmegiajkljqcefpkaq.supabase.co/functions/v1/lucky-api?action=callback` (tam adres). Client ID ve Client Secret'i **Supabase Secrets**'a koy, bana gönderme.
4. APIs & Services → Credentials → Create API key (Picker). Application restrictions: Websites, izinli referrer `https://burakxozer.github.io/*`. API restriction: Google Picker API (gerekirse Drive API; Google'ın konsol uyarılarını takip et). Proje numarasını Cloud Dashboard'dan al (project ID değil). Bu ikisi GOOGLE_PICKER_KEY ve GOOGLE_PROJECT_NUMBER.
5. Sunucu kurulduktan sonra Lucky Social → Hesaplar → Drive bağla. `bozer` için **Klasöre erişim ver** butonu ile verdiğin klasörü Google Picker'dan seç. Kod yalnız `1DxIKmL4Im1_5dkHs2_cHSrN6M3Zcdoi8` kimliğini kabul eder; başka klasör seçilirse reddeder. Klasörde dosya ekleme iznin olmalı. Diğer kullanıcılar kendi Drive hesaplarına bağlanıp ayrı, uygulamanın oluşturduğu klasör kullanır. Klasörü herkese açık yapma. OAuth ve Picker gerçek hesapla doğrulanmalıdır. YouTube için de ayrı bağlama butonuyla doğru kanalı seç.

## 4. Meta / Instagram

https://developers.facebook.com/apps/ → uygulama oluştur, Instagram API with Instagram Login kullanım senaryosunu ayarla. Instagram Business/Creator hesap gerekir. Instagram App ID ve Secret (Facebook App ID ile karıştırma), Instagram Login OAuth Redirect URI yukarıdaki tam callback. Kendi hesabını tester/app role ekle, daveti kabul et. App Review/Advanced Access dış üyeler için gerekli olabilir. `IG_SCOPES` varsayılan `instagram_business_basic,instagram_business_content_publish`, `IG_API_VERSION` varsayılan `v27.0`; Meta panelindeki etkin kapsam/sürümü doğrula. Meta incelemesi için gerçek gizlilik politikası, veri silme talimatı/URL, uygulama bilgileri istenebilir; bunlar işletmeci bilgileriyle ayrıca hazırlanmalıdır. Instagram, videoyu geçici rastgele URL üzerinden alır; Drive dosyası herkese açık yapılmaz. OAuth canlı test zorunludur.

## 5. Edge Function secrets / deploy

Node.js varsa paket kökünde `node tools/generate-secrets.mjs` çalıştır. Çıktıdaki dört değeri kendi bilgisayarında üretip güvenli sakla; GitHub'a veya sohbete gönderme. Alternatif olarak `openssl rand -base64 32` ve `openssl rand -hex 32` ile ilk ikisini, `npx web-push generate-vapid-keys` ile VAPID çiftini oluşturabilirsin. Şifreleme anahtarını değiştirmek mevcut tokenları okunamaz yapar; VAPID anahtarını değiştirmek yeniden cihaz aboneliği gerektirebilir.

Supabase → Edge Functions → Secrets:

| Name | Value |
|---|---|
| APP_URL | https://burakxozer.github.io/luckysocial/ |
| GOOGLE_CLIENT_ID | Google OAuth Web Client ID |
| GOOGLE_CLIENT_SECRET | Google OAuth Web Client Secret |
| GOOGLE_PICKER_KEY | Google Picker API key |
| GOOGLE_PROJECT_NUMBER | Google Cloud proje numarası |
| IG_CLIENT_ID | Instagram App ID |
| IG_CLIENT_SECRET | Instagram App Secret |
| IG_API_VERSION | v27.0 (Meta panelinden doğrula) |
| TOKEN_ENCRYPTION_KEY | Yerelde üretilen base64 değer |
| CRON_SECRET | Yerelde üretilen ayrı hex değer |
| VAPID_PUBLIC_KEY | Yerelde üretilen public değer |
| VAPID_PRIVATE_KEY | Yerelde üretilen private değer |
| VAPID_SUBJECT | mailto:GERCEK-DESTEK-EPOSTAN (kendi geçerli adresinle değiştir) |
| ALLOW_AUTO_DELETE | false (ilk gerçek testlerde) |

`SUPABASE_URL` ve `SUPABASE_SERVICE_ROLE_KEY` hosted Edge ortamında otomatik sağlanır. Publishable key ile değiştirme.

Dashboard → Edge Functions → Deploy a new function → Editor: iki fonksiyon oluştur:
- `lucky-api`: `supabase/functions/lucky-api/index.ts` dosyasının tamamı.
- `lucky-push`: `supabase/functions/lucky-push/index.ts` dosyasının tamamı (npm:web-push bağımlılığı desteklenen Supabase Deno ortamında derlenir; canlı deploy ile doğrula).

Her iki fonksiyonda **Verify JWT with legacy secret kapalı**. lucky-api kullanıcı işlemlerinde kendi içinde `auth.getUser()` doğrulaması ve profil/role kontrolü yapar. OAuth callback ve süreli video URL'si dış sağlayıcıların erişebilmesi için gateway JWT gerektirmez. Cron fonksiyonları ayrı gizli anahtar kontrolü yapar. Bu iç kontrolleri kaldırma. CLI tercih edersen:
```
supabase login
supabase link --project-ref ximmegiajkljqcefpkaq
supabase functions deploy lucky-api --no-verify-jwt
supabase functions deploy lucky-push --no-verify-jwt
```

## 6. Cron (sunucu saati otomatik çalışır)

SQL Editor → `supabase/cron.sql` içeriğini aç. Tek `REPLACE_WITH_RANDOM_CRON_SECRET` yer tutucusunu yukarıda ürettiğin CRON_SECRET ile değiştir (URL hazır). Bir kez çalıştır. Supabase Cron listesinde `lucky-social-publish`, `lucky-social-maintenance`, `lucky-social-push` aktif olmalı. Yayın/push her dakika, bakım 5 dakikada bir çalışır. Edge Function Logs ve Cron geçmişinden HTTP başarı durumlarını kontrol et. Tekrardan çalıştırmak Vault kayıtlarını çoğaltabilir; anahtar rotasyonunda mevcut kaydı güncelle. Free plan duraklama, veri transferi ve Edge Function çağrı limitleri var; kesintisizlik garanti değildir. Üç Cron yaklaşık 95 bin tetikleme/30 gün; medya aktarımı ve istemci istekleri ayrıca kota kullanır.

## 7. TikTok

TikTok'un kendi Direct Post uygulama audit kuralları özel/ekip içi yükleme araçlarını kısıtlar. Bu nedenle TikTok üçüncü taraf Upload-Post adaptörüyle sağlanır. https://app.upload-post.com/manage-users → profil oluştur, TikTok'u OAuth ile bağla; https://app.upload-post.com/api-keys → key al. Lucky Social → Hesaplar → TikTok profil adı ve API anahtarı. Anahtar yalnız sunucuda AES-GCM şifreli saklanır. Sağlayıcının fiyatı, kotası, yeniden kodlaması ve saklama koşulları ayrıca geçerlidir. Direkt herkese açık yayın ve status endpoint'inin gerçek hesapla doğrulanması şart; taslağa düşme veya belirsiz sonuç `Kontrol gerekli` durumuna alınır. İlgili API planını satın almadan önce güncel koşulları kontrol et.

## 8. Telefon bildirimleri

- iPhone iOS 16.4+: Safari → siteyi aç → Paylaş → Ana Ekrana Ekle → ana ekran ikonundan uygulamayı aç → Ayarlar → Bu cihazda aç → İzin ver → Test bildirimi.
- Android: Chrome → siteyi aç → Ayarlar → Bu cihazda aç → İzin ver. Uygulamayı ana ekrana ekleyebilirsin.
- Yayın `published`, `error`, `review` durumuna geçince ve Drive temizliği hata verince SQL trigger kalıcı bildirim oluşturur; cihaz aboneliklerine push kuyruğu işlenir. Geçici retry hataları için her seferinde bildirim gönderilmez; son/inceleme gereken durumlarda gönderilir. Başarı ve hata tercihi ayrı kapatılabilir; geçmiş uygulamada görülür. Bildirimler uygulama kapalıyken çalışabilir; izin/cihaz/internet/push sağlayıcısı şarttır. Çıkış yapılırken bu cihazın aboneliği kaldırılır (ortak cihazda gizlilik); uygulamayı kapatmak çıkış değildir. Tekrar girişte cihaz bildirimini yeniden aç. Sistem yalnız yaygın tarayıcı push endpoint'lerine izin verir; desteklenmeyen tarayıcı reddedilebilir. Cihazı test ederek doğrula. Push gecikmesi, yinelenmesi veya OS tarafından engellenmesi mümkündür.

## 9. Canlı test ve otomatik silme — zorunlu

1. bozer ve bir normal test üyesi oluştur; admin paneli normal üyede görünmemeli ve API çağrısı 403 olmalı. Profil fotoğrafı, şifre değiştirme, hesap ayrımı kontrolü. Avatar 128x128 PNG'ye küçültülür; video bundan etkilenmez.
2. bozer Drive bağla ve mevcut klasörü seç. 5–10 MB test MP4'ü yükle; dosya doğru klasörde ve boyut aynı mı kontrol et. Drive'dan indir, kaynak dosyanın SHA-256 hash'iyle karşılaştır (kod yeniden kodlamaz; boyut doğrular). Dosya başına maksimum 1 GiB, 3 dk, dikey/kare MP4; 1080×1920 60fps H.264/AAC önerilir. FPS/codec sunucuda doğrulanmıyor. Google Drive 15 GB kotası Gmail/Photos ile ortak. Supabase Storage'da video yok; Edge aktarımı egress kota tüketebilir.
3. YouTube, Instagram ve TikTok'u ayrı ayrı bağla ve zararsız, herkese açık test videosu planla. Her biri için gerçek gönderi ve durum doğrulaması yap. İlk testlerde ALLOW_AUTO_DELETE=false, dosyalar kalır. Tarayıcı kapalıyken Cron çalışmalı. YouTube 4 saat, Instagram 30 dk önce hazırlanmaya başlar, TikTok planlanan saatte gönderilir. 8 MiB YouTube parçaları bir Cron döngüsünde işlenir; büyük videoları saatler önceden planla. Yayın saati saniye garantisi yok. Platformlar kendi sıkıştırmalarını uygular; büyük video stream'i Free Edge 150 sn sınırına takılabilir, gerekirse ayrı uzun ömürlü worker gerekir.
4. Push testini gerçek iPhone/Android'de dene; uygulamayı kapat, test paylaşımının başarılı/başarısız durum bildirimi geldi mi bak. Edge Logs/Cron sonuçlarını ve bildirim kuyruğunu kontrol et.
5. Tüm testler geçince Edge Secrets'ta `ALLOW_AUTO_DELETE=true` yap. Yeni planlarda silme seçeneğini aç. Seçili **tüm platformlar published**, dosya uygulama etiketi, kaydedilen klasör, Drive hesabı ve canDelete izinleri doğrulanırsa kalıcı silinir. Başarısız, iptal edilmiş, kontrol gereken veya taşınmış dosya korunur. Eski testlerde silme seçilmediği için otomatik silinmez. Klasörün kendisi ya da önceden var olan dosyalar silinmez. Kalıcı silme geri alınamaz. İlk otomatik silme testini önemsiz bir dosyayla yap. Terk edilmiş/yarım yüklemelerin otomatik temizliği yok; manuel kontrol et.

## 10. Bilinen sınırlar

- Bu sürüm canlı OAuth / yayına hazır olduğu doğrulanmış bir hizmet değildir; gerçek API ve cron kurulumları yapılmalı. Ücretsiz plan ve sağlayıcı limitleri kesintisizlik garantisi vermez. Bir video tek paylaşım planına bağlanır; yeniden planlama/iptal yalnız henüz başlamamış işler için geçerlidir. Belirsiz durumlarda çift paylaşımı önlemek için otomatik yeniden yayın yerine manuel inceleme gerekir.
- Gerçek Instagram, TikTok, YouTube, Drive, push, SQL ve Deno deploy testleri yapılmadı. Yerel tarayıcı ve TypeScript stub kontrolleri TEST-RESULTS.txt'de. Çoklu kullanıcı güvenlik testi ve yük testi canlı ortamda yapılmalıdır.
