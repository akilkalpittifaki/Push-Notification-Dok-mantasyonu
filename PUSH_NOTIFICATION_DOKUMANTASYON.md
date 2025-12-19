# KAP Mobil Uygulama - Push Notification Dokümantasyonu

## Proje Özeti
KAP (Kamuyu Aydınlatma Platformu) bildirimlerini takip eden mobil uygulama. Kullanıcılar hisse senetlerini takibe alıyor ve yeni KAP bildirimi geldiğinde push notification alıyor.

## Mimari

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Mobil Uygulama │────▶│  Backend        │────▶│  KAP API        │
│  (Expo/React    │     │  (Node.js)      │     │  kap.org.tr     │
│   Native)       │     │  Render.com     │     │                 │
└────────┬────────┘     └────────┬────────┘     └─────────────────┘
         │                       │
         │                       ▼
         │              ┌─────────────────┐
         │              │  Expo Push      │
         │              │  Service        │
         │              └────────┬────────┘
         │                       │
         │                       ▼
         │              ┌─────────────────┐
         └─────────────▶│  Firebase FCM   │
                        │  (Google)       │
                        └─────────────────┘
```

## Kullanılan Teknolojiler

| Teknoloji | Kullanım Alanı |
|-----------|----------------|
| **Expo / React Native** | Mobil uygulama |
| **Node.js + Express** | Backend API |
| **Render.com** | Backend hosting |
| **SQLite (better-sqlite3)** | Veritabanı |
| **Firebase Cloud Messaging (FCM)** | Android push notification |
| **Expo Push Service** | Push notification yönetimi |
| **node-cron** | Zamanlanmış görevler |

## Karşılaşılan Sorunlar ve Çözümler

### 1. DeviceNotRegistered Hatası

**Sorun:**
```
Push hata [0]: DeviceNotRegistered
```
Push token Expo sunucularında tanınmıyordu.

**Sebep:**
`getExpoPushTokenAsync()` çağrılırken yanlış `projectId` kullanılıyordu. Expo hesabı değiştirilmişti ama kod eski projectId'yi kullanıyordu.

**Çözüm:**
`notifications.ts` dosyasında projectId'yi hardcode ettik:

```typescript
async function getDevicePushToken(): Promise<string | null> {
  try {
    // Doğru projectId - nupikanka hesabı
    const projectId = '3d44bc4a-f9b6-481d-83a0-3c3264c08384';

    const tokenData = await Notifications.getExpoPushTokenAsync({
      projectId: projectId,
    });

    return tokenData.data;
  } catch (error) {
    console.error('Token alma hatası:', error);
    return null;
  }
}
```

**Önemli:** ProjectId, `app.json` dosyasındaki `expo.extra.eas.projectId` değeri ile eşleşmeli.

---

### 2. InvalidCredentials / FCM Server Key Hatası

**Sorun:**
```
Push hata [0]: Unable to retrieve the FCM server key for the recipient's app.
Make sure you have provided a server key as directed by the Expo FCM documentation.
{ error: 'InvalidCredentials', fault: 'developer' }
```

**Sebep:**
Firebase Cloud Messaging (FCM) credentials Expo'ya yüklenmemişti.

**Çözüm:**

#### Adım 1: Firebase Console'da Service Account JSON oluştur
1. https://console.firebase.google.com/ → Proje Ayarları
2. Service Accounts → "Manage Service Accounts"
3. Firebase Admin SDK service account → "Manage keys"
4. "Add Key" → "Create new key" → JSON
5. Dosyayı indir

#### Adım 2: FCM V1 Credentials'ı Expo'ya yükle
```bash
cd kap-mobile
npx eas credentials
```
- Android seç
- production seç
- "Google Service Account" seç
- "Manage your Google Service Account Key for Push Notifications (FCM V1)" seç
- "Set up a Google Service Account Key for Push Notifications (FCM V1)" seç
- JSON dosyasını yükle

---

### 3. SHA1 Fingerprint Eksikliği

**Sorun:**
FCM credentials yüklendi ama hala çalışmıyordu.

**Sebep:**
Firebase'de Android uygulamasının SHA1 fingerprint'i eksikti.

**Çözüm:**

#### Adım 1: EAS'tan SHA1'i al
```bash
npx eas credentials
```
Keystore bölümünde SHA1 Fingerprint görünür:
```
SHA1 Fingerprint    80:28:E2:D0:59:4F:F9:81:8A:02:1A:63:BD:90:60:52:5A:92:CA:B8
```

#### Adım 2: Firebase'e ekle
1. Firebase Console → Project Settings → Your apps → Android app
2. "SHA certificate fingerprints" bölümü
3. "Add fingerprint" → SHA1'i yapıştır
4. Save

---

### 4. İlk Hisse Eklemede UI Takılması

**Sorun:**
İlk hisse eklenirken "Ekle" butonu "Takipte"ye dönüşmüyordu, 10 kez basılması gerekiyordu.

**Sebep:**
UI güncelleme, backend subscribe işleminin tamamlanmasını bekliyordu. Backend cold start nedeniyle yavaştı.

**Çözüm:**
`SearchScreen.tsx`'de önce UI'ı güncelleyip, sonra arka planda subscribe işlemi yapıldı:

```typescript
const handleAdd = async (item: SearchResult) => {
  if (takipDurumu[item.kod]) {
    Alert.alert('Bilgi', `${item.kod} zaten takip listenizde`);
    return;
  }

  // Önce UI'ı güncelle - kullanıcı hemen görsün
  setTakipDurumu((prev) => ({ ...prev, [item.kod]: true }));

  // Sonra local storage'a kaydet
  await hisseEkle(item.kod, item.oid);

  // Backend'e push notification aboneliği gönder (arka planda)
  subscribeToStock(item.kod, item.oid)
    .then(subscribed => {
      console.log(`${item.kod} abonelik: ${subscribed}`);
    })
    .catch(err => {
      console.log(`${item.kod} abonelik hatası:`, err);
    });
};
```

---

### 5. Render Deploy'da Veritabanı Sıfırlanması

**Sorun:**
Her Render deploy'unda SQLite veritabanı siliniyor, abonelikler kayboluyor.

**Sebep:**
Render'ın ücretsiz tier'ında file system ephemeral (geçici). Deploy'da container yeniden oluşturuluyor.

**Geçici Çözüm:**
Kullanıcılar uygulamayı açtığında abonelikler yeniden gönderiliyor.

**Kalıcı Çözüm (Önerilen):**
- Render Disk ($7/ay) eklemek
- Veya PostgreSQL (Render ücretsiz tier) kullanmak

---

## Backend API Endpoints

| Endpoint | Method | Açıklama |
|----------|--------|----------|
| `/api/health` | GET | Sağlık kontrolü |
| `/api/subscribe` | POST | Push notification aboneliği |
| `/api/unsubscribe` | POST | Abonelik iptali |
| `/api/subscriptions/:pushToken` | GET | Kullanıcı abonelikleri |
| `/api/check-now` | POST | Manuel KAP kontrolü |
| `/api/test-push` | POST | Test bildirimi gönder |
| `/api/debug` | GET | Tüm abonelikleri listele |

---

## Cron Job

Backend her 5 dakikada bir KAP API'sini kontrol ediyor:

```javascript
cron.schedule('*/5 * * * *', checkNewAnnouncements);
```

Kontrol edilen kategoriler:
- **FR**: Finansal Raporlar
- **ODA**: Özel Durum Açıklamaları
- **DG**: Diğer

---

## Dosya Yapısı

```
mobil_kap/
├── kap-mobile/                 # Expo React Native uygulaması
│   ├── src/
│   │   ├── screens/
│   │   │   ├── HomeScreen.tsx
│   │   │   └── SearchScreen.tsx
│   │   └── services/
│   │       ├── notifications.ts  # Push notification yönetimi
│   │       └── storage.ts        # AsyncStorage işlemleri
│   ├── app.json                  # Expo config (projectId burada)
│   └── eas.json                  # EAS Build config
│
└── kap-backend/                # Node.js backend
    ├── server.js               # Ana sunucu dosyası
    └── package.json
```

---

## Önemli Konfigürasyonlar

### app.json (Expo)
```json
{
  "expo": {
    "name": "KAP Takip",
    "slug": "kap-takip",
    "owner": "nupikanka",
    "android": {
      "package": "com.kaptakip.app"
    },
    "extra": {
      "eas": {
        "projectId": "3d44bc4a-f9b6-481d-83a0-3c3264c08384"
      }
    }
  }
}
```

### Firebase Console
- **Project ID**: hissehaber-929da
- **Android Package**: com.kaptakip.app
- **SHA1**: 80:28:E2:D0:59:4F:F9:81:8A:02:1A:63:BD:90:60:52:5A:92:CA:B8

### Render
- **Service**: kap-backend
- **URL**: https://kap-backend-nkfl.onrender.com
- **GitHub Repo**: akilkalpittifaki/kap-backend

---

## Test Etme

### Manuel Test Bildirimi Gönderme
```bash
curl -X POST https://kap-backend-nkfl.onrender.com/api/test-push \
  -H "Content-Type: application/json" \
  -d '{"stockCode": "THYAO"}'
```

### Abonelikleri Kontrol Etme
```bash
curl https://kap-backend-nkfl.onrender.com/api/debug
```

### Manuel KAP Kontrolü
```bash
curl -X POST https://kap-backend-nkfl.onrender.com/api/check-now
```

---

## Debugging İpuçları

1. **Push token'ı görmek için:** Uygulamada "Bildirimler aktif" yazısına uzun bas

2. **Render loglarını kontrol et:**
   - `[SUBSCRIBE]` - Abonelik işlemleri
   - `[CRON]` - Zamanlanmış kontroller
   - `Push basarili` / `Push hata` - Bildirim durumu

3. **FCM credentials kontrolü:**
   ```bash
   npx eas credentials
   ```
   "Push Notifications (FCM V1)" altında credentials görünmeli

---

## Sonuç

Push notification sisteminin çalışması için gereken adımlar:

1. ✅ Doğru Expo projectId kullanmak
2. ✅ Firebase'de Android app oluşturmak (doğru package name ile)
3. ✅ FCM V1 Service Account JSON'ı Expo'ya yüklemek
4. ✅ SHA1 fingerprint'i Firebase'e eklemek
5. ✅ Backend'in Expo Push Service ile iletişim kurması

Tüm bu adımlar tamamlandığında, sistem otomatik olarak her 5 dakikada KAP'ı kontrol edip yeni bildirimler için push notification gönderiyor.
