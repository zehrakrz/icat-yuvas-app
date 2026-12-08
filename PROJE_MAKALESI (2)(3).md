# İcat Yuvası: İmkânı Kısıtlı Mucitler için Güvenli Görünürlük, Destek ve Gelişim Platformu

| | |
|---|---|
| **Öğrenci** | Zehra Kiraz |
| **Program** | Yapay Zekâ Operatörlüğü / Robotik ve Yapay Zekâ Programı, Bartın Meslek Yüksekokulu |
| **Ders** | Yapay Zekâ Destekli Yazılım Geliştirme Süreçleri |
| **Danışman** | Öğr. Gör. Celal DEMİR |

---

## Özet

İcat Yuvası, imkânı kısıtlı mucitlerin fikirlerini güvenle paylaşabildiği, topluluk ve uzmanlardan geri bildirim alabildiği, ihtiyaç duyduğu destekle doğru kişilerle eşleşebildiği ve ilerlemesini kanıtlayabildiği bir web platformudur. Bu makale; projenin **problem tanımını, çözüm mimarisini, hedef kitlesini ve kazanımlarını** açıklar.

---

## 1. Problem Tanımı

### 1.1 Ana problem

> İmkânı olmayan mucitlerin fikirlerini güvenle görünür kılabildiği, doğru destekle eşleşebildiği ve ilerlemesini kanıtlayabildiği bir ortam bulunmamaktadır.

### 1.2 Problemin bileşenleri

1. **Görünürlük sorunu.** Çevresi, bütçesi veya erişimi kısıtlı bir mucit fikrini genellikle yalnızca yakın çevresine anlatabilir. Fikrin değerini gösterecek geri bildirime ve onu destekleyebilecek kişilere ulaşamaz. Görünmeyen fikir gelişemez.
2. **Güven sorunu.** Mucit, fikrinin başkaları tarafından kullanılmasından ve iletişim bilgilerinin istenmeyen kişilere ulaşmasından çekinir. Güvenli bir paylaşım ortamı olmadığında fikir ya hiç paylaşılmaz ya da kontrolsüz paylaşılır.
3. **Destek açığı.** Mucidin eksiği çoğu zaman belirli bir alandadır: teknik bilgi, malzeme, prototip imkânı veya mentorluk. Bu eksiği karşılayabilecek kişi ve kurumlar vardır, ancak birbirlerini bulmaları için düzenli bir yol yoktur.
4. **Değerlendirme belirsizliği.** Topluluğun beğenisi ile uzmanın teknik değerlendirmesi birbirine karışır. Mucit fikrinin gerçekte hangi seviyede olduğunu net göremez.
5. **İlerlemeyi kanıtlayamama.** Projenin hangi aşamada olduğu ve gerçekten ilerleyip ilerlemediği belgelenemez. Destek vermek isteyen biri için güvenilir bir karar zemini oluşmaz.
6. **Yönlendirme eksikliği.** Başlangıç aşamasındaki mucit, kendine uygun destek programlarının hangileri olduğunu bilmez.

### 1.3 Sonuç

İhtiyaç duyulan şey, bu sorunları bir arada çözen ve imkânı kısıtlı mucitlerin de rahatça kullanabileceği güvenli bir platformdur.

---

## 2. Çözüm Mimarisi

### 2.1 Tasarım ilkesi

Çözüm, **sıfır güven (Zero Trust)** yaklaşımıyla tasarlanmıştır: yetki kararı her zaman sunucu ve veritabanı katmanında verilir, kullanıcı arayüzüne güvenilmez. Güvenlik, hız ve kullanıcı deneyimi temel önceliklerdir.

### 2.2 Platformun işleyişi

| Adım | Ne olur |
|---|---|
| **Paylaşım** | Mucit projesini çok adımlı formla paylaşır (ad, amaç, kategori, aşama, destek ihtiyacı, görünürlük). |
| **Keşif ve değerlendirme** | Projeler keşif sayfasında filtrelenir; topluluk oy verir, uzmanlar yorum yapar. Topluluk oyu ile uzman görüşü ayrı gösterilir. |
| **Gizlilik** | Her proje herkese açık veya gizli olarak paylaşılır. Gizli detaylar ayrı saklanır ve yalnız sahibine açıktır. |
| **Kontrollü iletişim** | Gizli bilgiler ve iletişim bilgisi, iki taraf onaylamadan açılmaz. |
| **Yetkiye göre veri** | Veritabanı her kullanıcıya yalnızca kendi yetkisi olan veriyi gösterir (satır bazlı güvenlik). Arayüz atlansa bile başkasının verisine ulaşılamaz. |
| **İhtiyaç ve eşleşme** | Mucit ihtiyacını (teknik destek, malzeme, mentorluk vb.) ekler. Destekçi istek gönderir, mucit kabul ederse mesajlaşma açılır. |
| **Yapay zekâ desteği** | Yapay zekâ proje anlatımını iyileştirir, eksikleri gösterir ve uygun destek programlarını önerir. |
| **Gelişim karnesi** | Mucit aşamalarını ve kanıtlarını (fotoğraf, rapor) ekler. Uzman doğrularsa "Doğrulanmış ilerleme" rozeti verilir. |

### 2.3 Katmanlı yapı

```mermaid
flowchart TD
    U[Kullanıcı Tarayıcısı] --> N[Next.js: sayfalar ve Server Actions]
    N --> V[Doğrulama: Zod, hız sınırı, bot koruması]
    V --> D[Yetki kontrolü: oturum ve rol]
    D --> S[(Supabase: veritabanı, giriş, dosya depolama, RLS)]
    N --> A[Yapay zekâ katmanı: kota, önbellek, güvenlik filtresi]
    A --> M[Dil modeli]
```

| Katman | Görev | Teknoloji |
|---|---|---|
| Arayüz | Kullanıcının gördüğü site, mobil uyumlu, erişilebilir | Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| Uygulama | Sayfalar, iş kuralları, form işlemleri | Next.js (App Router, Server Actions) |
| Doğrulama ve koruma | Girdi kontrolü, hız sınırı, bot koruması | Zod, Upstash Redis, Cloudflare Turnstile |
| Veri | Veritabanı, kimlik doğrulama, dosya depolama | Supabase (PostgreSQL, Auth, Storage) |
| Yapay zekâ | Açıklama iyileştirme, destek programı önerisi | Vercel AI SDK |

### 2.4 Güvenlik

- Her tabloda satır bazlı güvenlik (RLS) açıktır; varsayılan davranış reddetmektir.
- Yetki kararı oturumun sunucuda doğrulanmasıyla verilir. Kullanıcı kendi rolünü değiştiremez.
- Tüm girdiler sunucuda doğrulanır; ham HTML kabul edilmez.
- Yüklenen dosyalar özel depoda tutulur; dosya türü içeriğine bakılarak doğrulanır, boyut sınırlanır, konum bilgisi temizlenir.
- Giriş, oylama ve mesajlaşmada hız sınırı ve bot koruması uygulanır.
- Yapay zekâya kullanıcı metni "veri" olarak verilir; gizli proje içeriği açık onay olmadan gönderilmez.
- Hesap silme ve veri dışa aktarma, KVKK uyumu için planlanmıştır.

### 2.5 Hız ve kullanıcı deneyimi

- Hedefler: LCP < 2,5 sn, INP < 200 ms, CLS < 0,1.
- Listelerde sayfalama ve veritabanı indeksleri, sık okunan verilerde önbellek kullanılır.
- Her ekranda yükleme, boş ve hata durumu tasarlanır; arayüz klavye ve ekran okuyucu ile kullanılabilir.
- Yapay zekâ maliyeti; kısa özet gönderimi, çıktı sınırı, önbellek ve kullanıcı başı kota ile düşük tutulur.

### 2.6 Geliştirme süreci

Proje, yapay zekâ destekli geliştirmeye uygun olarak **faz faz ayrı TO DO dosyalarıyla** (`FAZ_1…FAZ_7`) planlanmıştır. Her oturumda yalnızca çekirdek kurallar ve çalışılan tek faz kullanılır; böylece bağlam şişmez. Biten maddeler işaretlenir ve onay alınmadan sonraki faza geçilmez.

---

## 3. Hedef Kitle

| Kitle | İhtiyacı | Platformdan beklentisi |
|---|---|---|
| **İmkânı kısıtlı bireysel mucitler ve girişimciler** (ana kitle) | Görünürlük, geri bildirim, destek | Fikrini güvenle paylaşmak, doğru destekçiyle eşleşmek |
| **Öğrenciler ve genç mühendisler** | Fikrini geliştirecek ortam | Proje paylaşmak, ilerlemesini belgelemek, uzman yorumu almak |
| **Uzmanlar ve akademisyenler** | Katkı verebilecekleri nitelikli projeler | Teknik değerlendirme yapmak, mentorluk sunmak, ilerlemeyi doğrulamak |
| **Atölyeler, teknoparklar, yatırımcılar ve destek olmak isteyen bireyler** | Nitelikli ve doğrulanmış proje akışı | Uygun projelere ulaşmak, açık destek ihtiyaçlarını karşılamak |

---

## 4. Kazanımlar

### 4.1 Kullanıcı kazanımları

- Fikirleri görünür olur; topluluktan ve uzmanlardan geri bildirim alır.
- İhtiyaç duyduğu destek (teknik, malzeme, mentorluk) doğru kişilerle eşleşir.
- Gizli bilgileri ve iletişim bilgileri onayı olmadan açılmaz; kontrol kullanıcıda kalır.
- Yapay zekâ ile projesini daha iyi anlatır ve uygun destek programlarına yönlendirilir.
- İlerlemesini kanıtlarıyla belgeler; uzman doğrulamasıyla güvenilirlik kazanır.

### 4.2 Toplumsal kazanımlar

- Fikirlerin kaybolmadan ürüne dönüşme ihtimali artar.
- İmkânı kısıtlı mucitler için fırsat eşitsizliği azalır.
- Yenilikçilik ve girişimcilik kültürü desteklenir.
- Mucit, uzman ve destekçi arasında düzenli bir iletişim kanalı oluşur.

### 4.3 Akademik ve mesleki kazanımlar

- Modern web teknolojileriyle (Next.js, Supabase, TypeScript) uçtan uca uygulama geliştirme.
- Güvenli yazılım geliştirme: yetkilendirme, girdi doğrulama, hız sınırı, dosya güvenliği, KVKK farkındalığı.
- Yapay zekâyı hem ürün içinde (asistan) hem geliştirme sürecinde (kod asistanı) bilinçli ve maliyet kontrollü kullanma.
- Fazlara bölünmüş, denetlenebilir proje yönetimi ve dokümantasyon.

---

## 5. Sonuç

İcat Yuvası; imkânı kısıtlı mucitlerin fikirlerini güvenle görünür kıldığı, doğru destekle eşleştiği ve ilerlemesini kanıtladığı bir platform sunar. Gizlilik ve yetkilendirme tasarımın merkezindedir; topluluk oyu ile uzman görüşü ayrı tutulur; yapay zekâ kullanıcıya yol gösteren kontrollü bir yardımcı olarak çalışır. Proje, fikri olan herkesin imkânı ne olursa olsun fikrini geliştirebileceği bir ortam oluşturmayı hedefler.

---

*İlgili dosyalar: `README.md` (künye), `00_CORE.md` ve `FAZ_1…FAZ_7.md` (yol haritası).*
