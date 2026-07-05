# 💠 Bütçe Panosu / Budget Dashboard

> 🇹🇷 Türkçe açıklama aşağıda — 🇬🇧 English description below

---

## 🇹🇷 Türkçe

### Nedir?

**Bütçe Panosu**, tamamen tarayıcı tabanlı, sunucu gerektirmeyen kişisel finans takip uygulamasıdır. Gelirlerinizi, harcamalarınızı ve kredi kartı borçlarınızı kolayca kayıt altına alabilir; grafikler ve takvim üzerinden takip edebilirsiniz.

### ✨ Özellikler

| Özellik | Açıklama |
|---|---|
| 🔐 Kullanıcı Sistemi | Kullanıcı adı + şifre ile giriş; birden fazla yerel hesap |
| 💾 Kalıcı Veri | Veriler `localStorage`'a kaydedilir, internet gerekmez |
| 💰 Gelir Takibi | Sabit (aylık tekrarlayan) veya tek seferlik gelir kaydı |
| 💸 Gider Takibi | Kategori bazlı harcama kaydı (Yemek, Market, Ulaşım…) |
| 💳 Kredi Kartı | Dönem borcu + son ödeme tarihi takibi, yaklaşan ödeme uyarısı |
| 📅 Takvim | Aylık takvim görünümü, daraltılabilir/genişletilebilir |
| 📊 Grafikler | 12 aylık bar grafik + kategori bazlı halka grafik |
| 🗓️ Görünümler | Aylık / Haftalık / Günlük filtre |
| 🌐 Dil Desteği | Türkçe ↔ İngilizce anlık geçiş |
| ⬇️ Dışa Aktarma | JSON yedek + CSV tablo indirme |
| ⬆️ İçe Aktarma | JSON dosyasından veri geri yükleme |
| 📱 Responsive | Mobil uyumlu tasarım |

### 🚀 Nasıl Kullanılır?

**Yöntem 1 — Direkt dosya açma (önerilen)**
1. Repoyu indir veya klonla
2. `index.html` dosyasına çift tıkla → tarayıcıda açılır

**Yöntem 2 — GitHub Pages (çevrimiçi)**
1. Repoyu kendi GitHub hesabına fork'la
2. `Settings > Pages > Source: main / root` seçeneğini etkinleştir
3. `https://kullanicin.github.io/repo-adi` adresinden eriş

**İlk Kullanım:**
1. "Hesap Oluştur" sekmesine geç
2. Kullanıcı adı ve şifre belirle
3. Dashboard'a erişim kazan

> ⚠️ **Gizlilik Notu:** Tüm veriler yalnızca tarayıcınızda saklanır. Hiçbir sunucuya gönderilmez.

### 📁 Dosya Yapısı

```
butce-panosu/
├── index.html   # Tek dosya — tüm uygulama burada
└── README.md    # Bu dosya
```

### 🛠️ Teknolojiler

- **Saf HTML/CSS/JavaScript** — framework yok, dependency yok
- **localStorage** — tarayıcı tabanlı veri saklama
- **Canvas API** — grafikler için
- **Google Fonts** — Inter & JetBrains Mono

---

## 🇬🇧 English

### What is it?

**Budget Dashboard** is a fully browser-based, serverless personal finance tracker. Record your income, expenses, and credit card debts, then visualize them through charts and a calendar view.

### ✨ Features

| Feature | Description |
|---|---|
| 🔐 User System | Username + password login; multiple local accounts |
| 💾 Persistent Data | Data saved in `localStorage`, no internet needed |
| 💰 Income Tracking | Fixed (recurring monthly) or one-time income entries |
| 💸 Expense Tracking | Category-based expenses (Food, Grocery, Transport…) |
| 💳 Credit Card | Statement balance + due date tracking, payment alerts |
| 📅 Calendar | Monthly calendar view, collapsible/expandable |
| 📊 Charts | 12-month bar chart + category donut chart |
| 🗓️ Views | Monthly / Weekly / Daily filter |
| 🌐 Language | Turkish ↔ English instant switch |
| ⬇️ Export | JSON backup + CSV table download |
| ⬆️ Import | Restore data from JSON file |
| 📱 Responsive | Mobile-friendly design |

### 🚀 How to Use

**Method 1 — Direct file (recommended)**
1. Download or clone the repo
2. Double-click `index.html` → opens in browser

**Method 2 — GitHub Pages (online)**
1. Fork this repo to your GitHub account
2. Enable `Settings > Pages > Source: main / root`
3. Access at `https://yourusername.github.io/repo-name`

**First Time:**
1. Switch to "Create Account" tab
2. Set a username and password
3. Start tracking your finances

> ⚠️ **Privacy Note:** All data is stored only in your browser. Nothing is sent to any server.

### 📁 File Structure

```
budget-dashboard/
├── index.html   # Single file — the entire app lives here
└── README.md    # This file
```

### 🛠️ Tech Stack

- **Vanilla HTML/CSS/JavaScript** — no frameworks, no dependencies
- **localStorage** — browser-based data persistence
- **Canvas API** — for rendering charts
- **Google Fonts** — Inter & JetBrains Mono

---

## 📸 Screenshot

> *(Add a screenshot of the app here after taking one)*

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

<p align="center">Made with ❤️ — No servers, no tracking, just your data.</p>
