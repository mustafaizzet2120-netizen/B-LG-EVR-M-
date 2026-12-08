# Bilgi Evrimi

Ortaokul (5-8. sınıf) öğrenme sitesi. Tek sunucu hem siteyi hem de API'yi sunar.

## Kurulum (Node.js 18 veya üstü gerekir)
1. Klasörde terminal açın ve `npm install` yazın.
2. `.env.example` dosyasını `.env` adıyla kopyalayın.
3. `.env` içindeki `JWT_SECRET` alanını doldurun:
   `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`
4. `npm start` yazın, tarayıcıda http://localhost:3000 adresini açın.

## Özellikler
- Gerçek hesaplar: kayıt, öğrenci girişi, veli girişi (şifreler bcrypt ile saklanır).
- Notlar, ders programı, günlük hedef/seri ve quiz sonuçları hesaba bağlı kaydedilir; başka cihazdan girince gelir.
- Yapay zekâ asistan: `.env` içine `ANTHROPIC_API_KEY` yazarsanız açılır. Sadece ortaokul dersleri için yanıt verecek şekilde sistem talimatı verilmiştir. Anahtar boşsa site yerleşik asistanla çalışır.
- Veliye e-posta: veli kayıt olurken e-posta girerse, çocuğu quiz çözünce haber gider. `.env` içine SMTP bilgilerini yazın; yazmazsanız e-postalar sadece konsola yazılır.

## Yayına alırken
- Mutlaka HTTPS kullanın (Nginx/Caddy/Cloudflare arkasında çalıştırın).
- `data/db.json` tüm hesapları tutar: düzenli yedek alın. Çok kullanıcılı büyük sitelerde SQLite/PostgreSQL gibi bir veritabanına geçin.
- `.env` dosyasını kimseyle paylaşmayın.
- Çocukların kişisel verisi tutulduğu için KVKK aydınlatma metni ve veli onayı gibi yükümlülükleri kontrol edin.
- Siteyi başka bir sitede iframe ile gösterecekseniz, bazı tarayıcılar iframe içinde oturum bilgisini engelleyebilir; en sorunsuz yol alt alan adı (ör. ders.siteniz.com) kullanmaktır.
