# PT Track Gizlilik Politikası

**Son güncelleme:** 21 Aralık 2026

PT Track, kişisel antrenörlerin üye, ders paketi, haftalık ders planı ve tahsilat kayıtlarını yönetmesine yardımcı olur. Bu politika, uygulamanın hangi verileri neden işlediğini ve kullanıcıların bu veriler üzerindeki haklarını açıklar.

## İşlenen veriler

- **Hesap verileri:** E-posta adresi, Firebase kullanıcı kimliği ve isteğe bağlı profil adı.
- **Antrenör tarafından girilen üye verileri:** Üye adı, isteğe bağlı telefon numarası, salon/online bilgisi, başlangıç tarihi, kalan ders bakiyesi, paket tutarı, tahsilat tutarı, işlem geçmişi ve serbest metin notları.
- **Haftalık ders planı:** Antrenörün Plan ekranında girdiği ders tarihi, saati ve isteğe bağlı süresi; dersin durumu (planlandı, yapıldı, gelmedi, geç iptal), haftanın kesinleştirilip kesinleştirilmediği ve bu ders için paketten ders düşülüp düşülmediği. Plan kayıtları üyeye kayıt kimliğiyle bağlanır; üye adı veya telefon numarası bu kayıtlarda ayrıca tutulmaz.
- **Yerel tercihler:** Tema, onboarding durumu, değerlendirme istemi sayaçları, günlük hatırlatma tercihi, Plan ekranının kullanılıp kullanılmadığı ve haftalık planın hangi haftalar için gönderildiği.
- **Oturum bilgisi** giriş ekranındaki “Bu cihazda oturumumu açık tut” seçeneği açıkken mobil cihazın güvenli deposuna veya web tarayıcısının yerel depolama alanına kaydedilir. Bu seçenek mobil uygulamada varsayılan olarak açıktır. Kapatılırsa oturum bilgisi yalnızca bellekte tutulur.
- **Kullanım bilgisi:** Uygulamayı en son kullandığınız zaman, uygulamayı kullandığınız gün sayısı, uygulama sürümü ve platform (iOS/Android). Bu bilgi hesabınızla ilişkilidir; uygulamayı iyileştirmek, destek vermek ve hangi sürümlerin kullanıldığını görmek için tutulur. Üye verisi, konum, cihaz kimliği veya reklam kimliği içermez.

Uygulama kredi kartı veya banka hesabı bilgisi istemez ve saklamaz. PT Track reklam, reklam takibi veya üçüncü taraf davranış analitiği kullanmaz. Kullanım bilgisi yalnızca PT Track'in kendi Firebase veritabanında tutulur ve üçüncü taraflarla paylaşılmaz.

Serbest metin notlarına sağlık veya sakatlık bilgisi yazılabilir. Antrenörler yalnızca hizmet için gerekli verileri girmeli; üyelerini uygun şekilde bilgilendirmekten ve gerekli hukuki dayanağı sağlamaktan sorumludur.

## Verilerin kullanım amaçları

Veriler; hesabı doğrulamak, cihazlar arasında senkronizasyon sağlamak, üye ve ders bakiyelerini göstermek, haftalık ders planını yönetmek, ödemeleri takip etmek, rapor üretmek ve uygulamanın güvenli çalışmasını sağlamak için kullanılır. Kullanıcı günlük hatırlatmaları açıkça etkinleştirirse cihazda içerik olarak üye adı, kişi sayısı veya tutar göstermeyen genel ders ve tahsilat hatırlatmaları planlanır; Plan ekranını kullanan antrenörlere aynı koşulla pazar akşamı yine üye bilgisi içermeyen bir haftalık plan hatırlatması planlanır.

## Hizmet sağlayıcılar ve veri aktarımı

Hesap ve uygulama verileri Google Firebase Authentication ve Cloud Firestore üzerinden işlenir. Uygulama güncellemeleri Expo altyapısı üzerinden sağlanabilir. Bu sağlayıcılar verileri kendi güvenlik ve gizlilik koşulları kapsamında, uygulama işlevlerini sunmak amacıyla işler. Üye kartındaki ve Plan ekranındaki WhatsApp butonları yalnızca antrenör dokunduğunda, üyenin telefon numarası ve hazır mesajla WhatsApp'ı açar; Plan ekranındaki mesaj üyenin adını ve o haftanın ders gün ve saatlerini içerebilir. Mesaj, antrenör WhatsApp'ta göndermedikçe iletilmez; PT Track WhatsApp'a otomatik veri göndermez.

## Güvenlik

- Parolalar Firebase Authentication tarafından işlenir; PT Track parolanın düz metin kopyasını saklamaz.
- Ağ iletişimi şifreli bağlantılar üzerinden yapılır.
- Firestore erişimi, oturum açmış kullanıcının yalnızca kendi kayıtlarına erişebilmesini hedefleyen güvenlik kurallarıyla sınırlandırılır.

Hiçbir elektronik sistem mutlak güvenlik garantisi veremez. Bir güvenlik sorunu fark edilirse aşağıdaki iletişim adresine bildirilmelidir.

## Saklama ve silme

Bulut verileri hesap açık olduğu sürece veya kullanıcı silene kadar tutulur. Kullanıcı, uygulamadaki **Hesabı Kalıcı Olarak Sil** seçeneğiyle hesabının, ilişkili üye kayıtlarının, haftalık plan kayıtlarının ve kullanım bilgisinin silinmesini başlatabilir. Bir üye kalıcı olarak silindiğinde o üyeye ait plan kayıtları da silinir. Silme tamamlandığında PT Track'e ait yerel hesap verileri ve planlanmış bildirimler de temizlenir. Hizmet sağlayıcıların güvenlik kayıtları veya yedekleri, kendi sınırlı saklama süreleri boyunca mevcut olabilir.

## Kullanıcı hakları

Kullanıcılar yürürlükteki mevzuat kapsamında verilerine erişme, düzeltme, silme, işlemeyi kısıtlama ve veri taşınabilirliği talebinde bulunabilir. Üyelerine ait verileri PT Track'e giren antrenörler, bu kişilerin taleplerini de kendi yasal yükümlülükleri kapsamında ele almalıdır.

## Çocukların gizliliği

PT Track profesyonel antrenörler için tasarlanmıştır ve 13 yaşından küçük çocukların doğrudan kullanımına yönelik değildir.

## İletişim

Gizlilik veya veri talepleri için: **omernacar.lab@gmail.com**
