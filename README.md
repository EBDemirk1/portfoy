
Discord Proje Yönetim Botu
Discord üzerinde projelerinizi yönetmenizi sağlayan bir bottur. Kullanıcılar proje ekleyebilir, projeleri listeleyebilir, güncelleyebilir, silebilir ve projelere beceri (skill) ekleyebilir.
 Özellikler



 Kullanılan Teknolojiler



 Proje Yapısı
project/
│
├── bot.py
├── logic.py
├── config.py
├── database.db
└── README.md
Dosyalar
Dosya	Açıklama
bot.py	Discord bot komutlarının bulunduğu ana dosya
logic.py	Veritabanı işlemlerini yöneten DB_Manager sınıfı
config.py	Bot tokeni ve veritabanı ayarları
database.db	Proje verilerinin tutulduğu SQLite veritabanı



 Kurulum
1. Depoyu Klonlayın
git clone https://github.com/kullaniciadi/proje-yonetim-botu.git
cd proje-yonetim-botu
2. Gerekli Kütüphaneleri Kurun
pip install discord.py
3. Bot Ayarlarını Yapılandırın
config.py dosyasını oluşturun:
TOKEN = "DISCORD_BOT_TOKEN"
DATABASE = "database.db"
4. Botu Çalıştırın
python bot.py


 Kullanılabilir Komutlar
!start
Botu tanıtır ve kullanılabilecek komutları gösterir.
Örnek:
!start


!info
Tüm bot komutlarını listeler.
Örnek:
!info


!new_project
Yeni proje oluşturmanızı sağlar.
Bot sizden sırasıyla:

bilgilerini ister.
Örnek:
!new_project


!projects
Kullanıcının kayıtlı tüm projelerini listeler.
Örnek:
!projects


!update_projects
Var olan bir projenin bilgilerini günceller.
Güncellenebilen alanlar:

Örnek:
!update_projects


!skills
Bir projeye beceri ekler.
Örnek beceriler:

Örnek:
!skills


!delete
Seçilen projeyi veritabanından siler.
Örnek:
!delete
