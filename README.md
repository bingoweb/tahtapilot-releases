<p align="center">
  <img src="assets/tahtapilot-simge.png" width="110" alt="TahtaPilot">
</p>

<h1 align="center">TahtaPilot</h1>

<p align="center">Telefonundaki dosyayı akıllı tahtada aç.</p>

<!-- AUTO:LATEST -->
<p align="center"><b>Son sürüm: 0.63.1 (Arya)</b> · 26 Aralık 2026 · <a href="../../releases/download/v0.63.1/tahtapilot_0.63.1_amd64.deb">Tahta paketini indir</a></p>
<!-- /AUTO:LATEST -->

## Nereden çıktı?

Merhaba, ben Taylan. Şahin Sevin İlkokulu'nda öğretmenim.

Derse hazırlandığım çalışma kâğıdı, sunum ya da kısa bir video çoğu zaman telefonumda oluyor. Ama ders tahtada işleniyor. Dosyayı tahtaya geçirmek için ya USB belleğe atıyordum ya tahtada bir hesaba giriş yapıyordum ya da dosyayı kendime e-postayla gönderiyordum. Her seferinde dersin ilk birkaç dakikası buna gidiyordu.

TahtaPilot'u bu yüzden yazmaya başladım. İstediğim şey basitti: telefondaki dosyayı seçeyim, birkaç saniye sonra tahtada açılsın.

## Nasıl kullanılıyor?

İlk seferde telefonu tahtaya bir kez tanıtıyorsun. Tahtanın menüsünden "Telefonla bağlan"ı açıyorsun, ekrana gelen karekodu telefonun kamerasıyla okutuyorsun, telefonuna bir ad veriyorsun ve tahtada çıkan dört haneli kodu telefona giriyorsun. Bu kadar.

Sonrasında telefonda "Gönder"e dokunup dosyanı seçiyorsun, dosya tahtada kendiliğinden açılıyor. Sayfayı çevirmek, yakınlaştırmak, videoyu durdurmak ya da kapatmak için tahtanın yanına gitmen gerekmiyor, hepsini telefondan yapabiliyorsun.

Sonraki derslerde kod okutman gerekmiyor, telefon hatırlanıyor ve tek dokunuşla bağlanıyor.

Bunları yaparken:

- herhangi bir hesap açmıyorsun, şifre girmiyorsun,
- telefona uygulama kurmuyorsun, her şey tarayıcıda çalışıyor (Android ve iPhone),
- okulun kablosuz ağına bağlanmıyorsun, telefonun kendi internetini kullanıyorsun,
- tahtada da bir ayar yapmıyorsun, paketi bir kez kurman yeterli.

Fotoğraflar gönderilmeden önce telefonda küçültülüyor, büyük videolar da çoğu telefonda küçültülerek gidiyor. Aynı belgeyi aynı gün tekrar gönderirsen çoğu zaman yeniden yüklenmiyor. Yani mobil veriyi de idareli kullanıyor.

## Ne gönderebiliyorum?

PDF, Word, PowerPoint ve Excel dosyaları, fotoğraflar ve resimler, video ve ses dosyaları. Bir web adresini de gönderebiliyorsun, tahtanın tarayıcısında açılıyor. Hepsi tahtanın kendi programlarında açılıyor. Büyük bir video, tamamının gelmesi beklenmeden oynamaya başlayabiliyor.

## Şu an ne durumda?

Proje hâlâ geliştirme aşamasında. Kendi sınıfımdaki tahtada deneyerek ilerliyorum.

<!-- AUTO:STATUS -->
Bitenler:

- tahtanın güvenli şekilde sunucuya bağlanması,
- okul logosunun ve okula özel görünümün tahtada ve telefonda gösterilmesi,
- telefonu tahtaya QR kodla bir kez tanıtma; telefonun ertesi gün de hatırlanması,
- tahtayı telefondan yönetme (sayfa çevirme, yakınlaştırma, videoyu durdurma),
- tahtanın yeni sürümleri kendi kendine, şifre sormadan kurması,
- PDF, Word, PowerPoint, Excel, fotoğraf, video ve ses dosyalarının tahtada açılması,
- telefondan dosya, fotoğraf ve web adresi gönderme,
- son gönderilenleri telefondan yeniden açma,
- büyük videoların telefonda küçültülerek gönderilmesi.

Üzerinde çalıştıklarım:

- gerçek sınıflarda, farklı telefonlarla deneme,
- Android telefonlarda başka bir uygulamadaki dosyayı "Paylaş" menüsünden doğrudan tahtaya gönderme (hazır, telefonlarda deniyorum),
- Windows yüklü tahtalar.
<!-- /AUTO:STATUS -->

Sonrası için aklımda olanlar: okuldaki tahtaları tek yerden görebileceğin bir yönetim ekranı.

## Ekran görüntüleri

Arayüzler bittikçe buraya ekleyeceğim.

<!-- AUTO:SCREENSHOTS -->
<!-- /AUTO:SCREENSHOTS -->

## Gizlilik

Öğrencilere ait hiçbir bilgi (ad, numara, fotoğraf, not) saklanmıyor, tahtanın dışına da çıkmıyor. Gönderdiğin dosyalar aktarım için en fazla 8 saat tutulup siliniyor, tahtada da 7 gün sonra kendiliğinden siliniyor. Dosya adları sunucuya gönderilmiyor; yalnızca kendi telefonundaki son gönderilenler listesinde en fazla 7 gün duruyor. Hesap açmıyorsun. Telefonuna verdiğin ad, hangi telefonun bağlı olduğu anlaşılsın diye saklanıyor; gerçek adını yazman gerekmiyor.

## Kurulum

Tahtaya tek bir dosya kuruyorsun: `tahtapilot_<sürüm>_amd64.deb`. Uygulama, arka plan hizmeti ve otomatik güncelleme bu pakette. [Sürümler](../../releases) sayfasında yanında başka dosyalar da göreceksin; onlar sunucunun ve güncellemenin kendi dosyaları, tahtaya kurulmuyor.

1. Tahtada öğretmen oturumunu aç ve sayfanın başındaki **Tahta paketini indir** bağlantısına dokun (ya da Sürümler sayfasından en üstteki `tahtapilot_…_amd64.deb` dosyasını indir).
2. İndirilenler klasöründeki dosyaya çift tıkla. Pardus Paket Yükleyici açılıyor, kurma düğmesine bas.
3. Yönetici parolasını yalnızca bu ilk kurulumda soruyor. Gereken her şeyi Pardus depolarından kendisi indiriyor.
4. Kurulum bitince tahtayı bir kez yeniden başlat. Öğretmen oturumu açıldığında TahtaPilot kendiliğinden çalışıyor; "Telefonla bağlan" tahtanın menüsünde duruyor.

Sonraki güncellemeleri tahta kendisi kuruyor. Yeni bir sürüm çıktığında tahta bunu birkaç saniye içinde fark ediyor ve kimseye bir şey sormadan, şifre istemeden kendini güncelliyor.

## Sürümler

<!-- AUTO:HISTORY -->
| Sürüm | Tarih | Yenilikler |
| --- | --- | --- |
| 0.63.1 | 26 Aralık 2026 | Dolu tahtada yeni dosyaya yer açılıyor; Belleği dolu telefonda ekran takılmıyor; Bozuk bir paket güncellemeleri durdurmuyor · [Ayrıntılar](../../releases/tag/v0.63.1) |
| 0.63.0 | 26 Aralık 2026 | Tahta ekranı gerçek bir panel gibi görünüyor · [Ayrıntılar](../../releases/tag/v0.63.0) |
| 0.62.4 | 25 Aralık 2026 | Bağlantı koparken yapılan değişiklik yarım kalmıyor · [Ayrıntılar](../../releases/tag/v0.62.4) |
| 0.62.3 | 25 Aralık 2026 | Bilgisayar programında tahta listesi düzenlenebiliyor · [Ayrıntılar](../../releases/tag/v0.62.3) |
| 0.62.2 | 25 Aralık 2026 | Windows tahtada her web adresi doğru açılıyor; Pardus tahtada yalnız işe yarayan ayarlar görünüyor; Windows tahtanın olayları doğru anlatılıyor · [Ayrıntılar](../../releases/tag/v0.62.2) |
<!-- /AUTO:HISTORY -->

## Kullanım

TahtaPilot ücretsiz. İsteyen her öğretmen ve okul kurup kullanabilir. Ayrıntılar [LICENSE.md](LICENSE.md) dosyasında.

Bir sorun yaşarsan ya da bir fikrin olursa sayfanın üstündeki "Issues" bölümünden yazabilirsin.

<p>
  <img src="assets/gelistirici.gif" width="300" alt="Taylan Soylu">
</p>

<img src="assets/okul-logosu.png" width="80" alt="Şahin Sevin İlkokulu">
