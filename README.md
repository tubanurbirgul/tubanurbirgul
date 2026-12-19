## Merhaba, ben Tubanur

**Yazılım geliştiriciyim; backend ve yapay zekâ üzerine çalışıyorum.**
C# / ASP.NET Core ve Python ile güvenli, test edilmiş web uygulamaları geliştiriyor;
TensorFlow, OpenCV ve MediaPipe ile görüntü işleme ve bilgisayarlı görü modelleri eğitip bunları gerçek uygulamalarda kullanılabilir hale getiriyorum.

### Neler yapıyorum

- **Backend geliştirme:** REST API'ler, kimlik doğrulama (JWT, refresh token rotasyonu), veritabanı tasarımı
- **Yapay zekâ ve bilgisayarlı görü:** veri toplama ve hazırlama, TensorFlow ile model eğitimi ve değerlendirme;
  OpenCV ile görüntü işleme, MediaPipe ile el, yüz ve vücut noktası (landmark) takibi
- **Modelden ürüne:** eğitilen modelleri API arkasına alıp web uygulamalarına entegre etme
- **Kalite:** her projede otomatik testler, GitHub Actions ile CI ve Docker ile tek komutla kurulum

### Teknolojiler

| Alan | Araçlar |
|---|---|
| **Diller** | ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white) |
| **Yapay zekâ** | ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white) |
| **Backend** | ![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) |
| **Veritabanı** | ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **DevOps & test** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |

### Öne çıkan projeler

#### [Jest Kontrol](https://github.com/tubanurbirgul/jest-kontrol) &nbsp; [![CI](https://github.com/tubanurbirgul/jest-kontrol/actions/workflows/ci.yml/badge.svg)](https://github.com/tubanurbirgul/jest-kontrol/actions/workflows/ci.yml)
Bilgisayarı kamera önündeki el hareketleriyle kontrol eden uygulama (oynat/duraklat, ses, ileri/geri sarma).
MediaPipe ile el noktalarını çıkarıyor, kendi topladığım 3.000 örnekle TensorFlow'da eğittiğim modelle 7 hareketi sınıflandırıyor.
Parmak açısı özellikleri ve 3B eğme veri artırma ile benzer hareketlerin karışmasını çözdüm; model TFLite'a dönüştürüldü (27,9 KB).
Test setinde %100 doğruluk, 58 otomatik test ve CI.
<br>`Python` `TensorFlow` `TFLite` `MediaPipe` `OpenCV` `pytest`

#### [Nöbetçi](https://github.com/tubanurbirgul/nobetci) &nbsp; [![CI](https://github.com/tubanurbirgul/nobetci/actions/workflows/ci.yml/badge.svg)](https://github.com/tubanurbirgul/nobetci/actions/workflows/ci.yml)
Log dosyalarından saldırı tespit eden küçük bir güvenlik izleme uygulaması. Kural tabanlı tespit, web paneli ve testler.
<br>`Python` `Flask` `SQLite` `pytest` `Docker`

#### [JWT Yönetim Paneli](https://github.com/tubanurbirgul/jwt-yonetim-paneli) &nbsp; [![CI](https://github.com/tubanurbirgul/jwt-yonetim-paneli/actions/workflows/ci.yml/badge.svg)](https://github.com/tubanurbirgul/jwt-yonetim-paneli/actions/workflows/ci.yml)
ASP.NET Core 10 ile MVC arayüzü ve REST API sunan yönetim paneli.
Refresh token rotasyonu ve çalınmış token tespiti, oturum yönetimi, hesap kilitleme, rate limiting, CSP,
ProblemDetails ile standart hata yanıtları. 89 otomatik test, CI, Dependabot ve Docker.
<br>`C#` `ASP.NET Core 10` `EF Core` `SQL Server` `xUnit` `Docker`

#### [Görev Takip](https://github.com/tubanurbirgul/gorev-takip) &nbsp; [![CI](https://github.com/tubanurbirgul/gorev-takip/actions/workflows/ci.yml/badge.svg)](https://github.com/tubanurbirgul/gorev-takip/actions/workflows/ci.yml)
Ekipler için görev takip uygulaması: liste, kanban, takvim ve özet panel görünümleri.
Kullanıcı ve ekip yönetimi, aktivite geçmişi, açık/koyu tema. pytest ile testler, CI ve Docker.
<br>`Python` `Flask` `SQLite` `pytest` `Docker`

### İletişim

İş birliği ve iş fırsatları için bana LinkedIn üzerinden ulaşabilirsiniz.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-tubanurbirgul-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tubanurbirgul)
