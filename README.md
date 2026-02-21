# TestMaker Akademi - Öğrenci Masaüstü Uygulaması

TestMaker Akademi platformunun öğrenciler için geliştirilmiş resmi masaüstü uygulamasıdır. Bu uygulama, web tabanlı deneyimi yerel bir uygulama konforunda sunar.

![TestMaker Logo](assets/icon.png)

## ✨ Özellikler

- **Cross-Platform Desteği:** Windows, macOS ve Linux işletim sistemleri ile tam uyumlu.
- **Premium Arayüz:** macOS için geliştirilmiş yerleşik başlık çubuğu ve modern tasarım.
- **Hızlı Erişim:** Doğrudan masaüstünden tek tıkla akademi paneline bağlantı.
- **Dış Bağlantı Yönetimi:** Linkler sistem tarayıcısında güvenle açılır.

## 🚀 Kurulum

Uygulamanın güncel sürümlerini [Releases](https://github.com/kovancilartr/Testoloji-Akademi-StudentDesktop/releases) sayfasından indirebilirsiniz.

### İşletim Sistemine Göre Kurulum:

- **macOS:** `.dmg` dosyasını indirin, açın ve uygulamayı Uygulamalar klasörüne sürükleyin.
  - *Not:* Eğer "uygulama hasarlı" uyarısı alırsanız terminalde şunu çalıştırın: `xattr -cr /Applications/TestMaker-Student.app`
- **Windows:** `.exe` dosyasını indirin ve kurulum talimatlarını takip edin.
- **Linux:** `.deb` dosyasını paket yöneticinizle kurun veya `.AppImage` dosyasını doğrudan çalıştırın.

## 🛠️ Geliştiriciler İçin

Projeyi yerelde çalıştırmak veya kendi build'inizi almak isterseniz:

1. Depoyu klonlayın.
2. Bağımlılıkları yükleyin:
   ```bash
   npm install
   ```
3. Uygulamayı başlatın:
   ```bash
   npm start
   ```

### Derleme (Build) Komutları:

```bash
npm run build:mac    # macOS için (.dmg)
npm run build:win    # Windows için (.exe)
npm run build:linux  # Linux için (.deb ve .AppImage)
```

## 🌐 Bağlantı

Bu uygulama doğrudan [akademi.kovancilar.com.tr](https://akademi.kovancilar.com.tr) adresine bağlanmaktadır.

---
**Yalçın Kovancılar** tarafından geliştirilmiştir.
