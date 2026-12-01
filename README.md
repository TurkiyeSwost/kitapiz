📚 Kitapiz – Kitap Tavsiye Sitesi

Kullanıcıların uzun araştırma yapmadan kendilerine uygun kitabı bulabilmesini amaçlayan, yapay zekâ destekli bir kitap keşif platformu.

Proje durumu: Geliştirme aşamasında. Şu anda gereksinim analizi (Faz 01) ve teknoloji/mimari tasarımı (Faz 02) tamamlanmıştır. Aşağıda listelenen özellikler planlanan özelliklerdir; tamamlandıkça bu dosya güncellenecektir.

🎯 Projenin Amacı

Kitap seçmek isteyen birçok kişi, hangi kitabın kendisine uygun olduğunu bulmak için listeler ve yorumlar arasında zaman kaybediyor. Kitapiz, kullanıcının ne tür bir kitap istediğini birkaç seçimle ya da tek bir cümleyle anlatmasını ve uygun kitapları neden önerildiğini açıklayan gerekçelerle almasını sağlamayı hedefler.

Kitaplar yalnızca türe göre değil, okuma deneyimine göre de sınıflandırılır:

Eksen	Değerler
Okuma yoğunluğu	basit · orta · yoğun
Dil düzeyi	sade · orta · ağır
Konu	romantik, felsefe, psikoloji, kişisel gelişim, klasik, bilim kurgu ve diğerleri
✨ Planlanan Özellikler
Kitap listeleme, arama (kitap adı ve yazar) ve filtreleme
Yoğunluk, dil düzeyi ve konuya göre birlikte çalışan filtreler
Kitap detay sayfası ve benzer kitap önerileri
Yapay zekâ chatbot: kullanıcının doğal dilde yazdığı isteğe göre, yalnızca sitedeki kitaplar arasından öneri yapma ve öneri gerekçesini açıklama
Yapay zekâ servisi kullanılamadığında kural tabanlı yedek öneri sistemi
Kullanıcı kayıt/giriş, profil ve okuma tercihleri
Favori kitaplar ve kişiselleştirilmiş öneriler
Puanlama ve yorum sistemi
Yönetim paneli (kitap, kullanıcı ve yorum yönetimi)
🛠️ Kullanılan Teknolojiler
Alan	Teknoloji
Sürüm kontrolü	Git, GitHub
Frontend + Backend	Next.js (React), JavaScript
Stil	Tailwind CSS
Veritabanı	PostgreSQL (Neon), Prisma ORM
Yapay zekâ servisi	Google Gemini API
Barındırma	Vercel

Teknoloji seçimi tamamlanmıştır; kurulum Faz 03'te yapılacaktır.

🚀 Kurulum

Depoyu bilgisayarınıza indirmek için:

bash
git clone https://github.com/TurkiyeSwost/kitapiz.git
cd kitapiz

Uygulamanın çalıştırılmasına ilişkin kurulum adımları (bağımlılıkların kurulması, ortam değişkenleri, veritabanı hazırlığı) proje altyapısı kurulduktan sonra (Faz 03) bu bölüme eklenecektir.

API anahtarları ve gizli bilgiler depoya yüklenmez. Gerekli ortam değişkenleri ileride .env.example dosyasında belgelenecektir.

🗺️ Geliştirme Yol Haritası

Proje 20 fazda geliştirilmektedir. Her faz ayrı bir commit ile kaydedilir.

Faz	Başlık	Durum
01	Proje Planlama ve Gereksinim Analizi	✅ Tamamlandı

02	Teknoloji Seçimi ve Mimari Tasarım	✅ Tamamlandı

03	Proje Altyapısının Kurulması	⏳ Sırada

04	UI/UX ve Tasarım Sistemi	⬜ Planlandı

05	Ana Sayfa Geliştirme	⬜ Planlandı

06	Kitap Veri Modeli ve Veritabanı	⬜ Planlandı

07	Kitap Listeleme Sistemi	⬜ Planlandı

08	Kitap Arama ve Filtreleme	⬜ Planlandı

09	Kitap Detay Sayfası	⬜ Planlandı

10	Kullanıcı Kayıt ve Giriş Sistemi	⬜ Planlandı

11	Kullanıcı Profil Sistemi	⬜ Planlandı

12	Favori Kitaplar Sistemi	⬜ Planlandı

13	Kişiselleştirilmiş Kitap Tavsiyeleri	⬜ Planlandı

14	Yapay Zekâ Destekli Öneri Sistemi	⬜ Planlandı

15	Puanlama ve Yorum Sistemi	⬜ Planlandı

16	Yönetim Paneli	⬜ Planlandı

17	Güvenlik ve Veri Koruma	⬜ Planlandı

18	Performans ve Responsive Optimizasyonu	⬜ Planlandı

19	Test, Hata Ayıklama ve Son Kontroller	⬜ Planlandı

20	Yayına Alma ve Proje Dokümantasyonu	⬜ Planlandı

👤 Geliştirici

[Miraç Gündüz] Bartın Üniversitesi – Yapay Zekâ Operatörlüğü Final Projesi
