# Discord Sohbet Yönetimi Botu

Bu proje, Discord sunucularında temel sohbet ve kullanıcı yönetimi komutları sunan Python tabanlı bir bot örneğidir.

## Özellikler

- Bota bağlandığında giriş durumunu konsola yazdırma
- `!start` komutu ile karşılama mesajı gönderme
- `!ban @kullanici` komutu ile kullanıcı banlama
- Banlama yetkisi ve kullanıcı rütbe kontrolü
- Eksik kullanıcı veya yetki durumlarında hata mesajı gösterme

## Gereksinimler

- Python 3.8 veya üzeri
- `discord.py` kütüphanesi

Discord Developer Portal üzerinden oluşturulmuş bir bot ve bot tokenı gereklidir.

## Kurulum

1. Projeyi klonlayın veya indirin:

   ```bash
   git clone <proje-adresi>
   cd TUR_LVL3-M1L3-discord
   ```

2. Gerekli Python paketini yükleyin:

   ```bash
   pip install discord.py
   ```

3. [Discord Developer Portal](https://discord.com/developers/applications) üzerinden bir bot uygulaması oluşturun.
4. Bot sekmesinden **Reset Token** veya **Copy** ile bot tokenınızı alın.
5. `config.py` dosyasındaki değeri tokenınızla değiştirin:

   ```python
   token = "BURAYA_BOT_TOKENINIZI_YAZIN"
   ```

> Güvenlik: Bot tokeninizi kimseyle paylaşmayın ve GitHub'a yüklemeyin.

## Discord Ayarlari

Discord Developer Portal'daki bot ayarlarindan şu seçenekleri etkinleştirin:

- **Server Members Intent**
- **Message Content Intent**

Botu sunucunuza davet ederken en azından şu yetkileri verdiğinizden emin olun:

- Mesaj gönderme
- Üyeleri banlama
- Komutların çalıştığı kanalları görüntüleme

## Çalıştırma

Botu başlatmak için:

```bash
python bot.py
```

Konsolda `Giriş yapıldı: BotAdı` mesajını gördüğünüzde bot çevrimiçidir.

## Komutlar

| Komut | Açıklama |
| --- | --- |
| `!start` | Bota merhaba mesajı gönderir |
| `!ban @kullanici` | Belirtilen kullanıcıyı sunucudan banlar |

`!ban` komutunu kullanabilmek için komutu kullanan kişinin **Üyeleri Yasakla** yetkisine sahip olması gerekir. Bot, kendisinden eşit veya daha yüksek rütbeli bir kullanıcıyı banlamaz.
