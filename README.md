# TEKNİK SİSTEM DOKÜMANTASYONU VE MÜHENDİSLİK RAPORU

**Proje Adı:** Bütçe Panosu v2.0 (Kişisel Finans, Gelir-Gider & Abonelik Takip Sistemi)  
**Dizin:** `C:\Users\ardab\.gemini\antigravity\scratch\3butce-panosu`  
**GitHub Deposu:** [https://github.com/Bleezbub/Budget-Dashboard](https://github.com/Bleezbub/Budget-Dashboard)  
**Proje Tipi:** İstemci Taraflı Finansal Yönetim Platformu (Client-Side Financial Dashboard & SPA)  
**Tarih:** 13 Ağustos 2026  
**Doküman Versiyonu:** v2.0.0  

---

## 1. PROJE ÖZETİ & DETAYLI AMACI

### 1.1 Proje Tanımı
**Bütçe Panosu v2.0**, herhangi bir harici arka yüz (backend) sunucusuna veya üçüncü parti bulut veritabanına ihtiyaç duymaksızın, tamamen istemci tarafında (Client-Side) çalışan kurumsal düzeyde bir kişisel finans ve bütçe yönetim sistemidir. Kullanıcıların gelirlerini, kredi kartı borçlarını, iki seviyeli (hiyerarşik) gider kategorilerini ve 12+ dijital platform için otomatik yinelenen aboneliklerini tek bir reaktif arayüz üzerinden yönetmelerini sağlar.

### 1.2 Hedeflenen Problem ve Temel İşlevler
* **Mutlak Veri Gizliliği ve Güvenliği (Zero-Knowledge / Local-First):** Hassas finansal verileri uzak sunuculara göndermeden, tarayıcının yerel depolama alanında (`localStorage`) izole kullanıcı bazlı anahtarlarla (`userDataKey`) ve şifrelenmiş/hash'lenmiş hesap kimlik doğrulamasıyla saklamak.
* **Akıllı Otomatik Tahakkuk Motoru (Smart Recurring Engine):** Aylık maaş, kira geliri, fatura ve dijital aboneliklerin (Netflix, Spotify, YouTube vb.) seçilen ay ve yıla göre otomatik olarak hesaplanıp takvime işlenmesi.
* **Hiyerarşik 2 Kademeli Gider Sınıflandırması:** Giderlerin *Ana Grup* (Ev, Sağlık, Ulaşım, Sosyal vb.) ve *Alt Kategori* (Elektrik, Su, Doğalgaz, Yakıt vb.) olarak detaylandırılması.
* **Çoklu Zaman Perspektifi & İnteraktif Takvim:** Bütçeyi Yıllık, Aylık, Haftalık ve Günlük görünümlerde analiz edebilme; katlanabilir (collapsible) akordiyon takvim ile nakit akışını gün bazında izleme.
* **Dinamik Veri Taşınabilirliği (Export/Import):** Tüm finansal geçmişi tek tıkla şemalı JSON ve Excel uyumlu UTF-8 (BOM) CSV formatında dışa ve içe aktarabilme.

---

## 2. TEKNOLOJİ YIĞINI & MİMARİ KATMANLARI

Uygulama, sıfır dış derleme (zero-build/zero-bundler) mimarisiyle en yüksek taşınabilirlik ve performans hedeflenerek tasarlanmıştır:

| Katman | Teknoloji / Kütüphane | Versiyon / Standart | İşlev / Kullanım Amacı |
| :--- | :--- | :--- | :--- |
| **Yapı & İşaretleme** | HTML5 (Semantic) | W3C Standard | Tek dosya (Single-File SPA) mimarisi |
| **Biçimlendirme & UI** | CSS3 & Custom Properties | W3C Standard | Koyu Tema (Dark UI), Glassmorphism, CSS Grid/Flexbox |
| **Tipografi** | Google Fonts API | v2 (Inter & JetBrains Mono) | Arayüz için `Inter`, finansal rakamlar için `JetBrains Mono` |
| **Programlama Dili** | ECMAScript / JavaScript | ES6+ (Vanilla JS) | Reaktif State Machine, DOM API, i18n yerelleştirme motoru |
| **Veri Depolama** | Web Storage API | LocalStorage | İzole kullanıcı verisi ve oturum kalıcılığı |
| **Sunucu Dağıtım Yapılandırması** | IIS / Azure Web.config | XML Configuration | Statik dosya MIME eşlemeleri ve sunucu yönlendirmesi |

---

## 3. SİSTEM MİMARİSİ VE ÇALIŞMA MEKANİZMASI

### 3.1 Durum Yönetim ve Veri Akış Modeli (Reactive State Engine)

Uygulama, tek bir merkezi JavaScript durum nesnesi (`state`) etrafında reaktif olarak çalışır. Durum değiştiğinde `renderAll()` fonksiyonu tüm panelleri senkronize eder.

```
+-----------------------------------------------------------------------------+
| MERKEZİ DURUM NESNESİ (CENTRAL APP STATE)                                    |
|   state = {                                                                 |
|     year: 2026, month: 8, filter: 'all', search: '', sidebarOpen: true,     |
|     transactions: [ {id, type, date, amount, category, subCategory...} ],   |
|     recurring: [ {id, kind, amount, dayOfMonth, startYear...} ],            |
|     viewMode: 'month' | 'week' | 'day', dayCursor, weekCursor               |
|   }                                                                         |
+---------------------------------------+-------------------------------------+
                                        |
                   [State Değişimi: Yeni Gelir/Gider Ekleme]
                                        |
+---------------------------------------v-------------------------------------+
| VERİ İŞLEME VE KALICILIK KATMANI                                            |
|   1. generateRecurringFor(year, month) -> Otomatik yinelenenleri üretir.   |
|   2. saveData() -> JSON.stringify -> localStorage.setItem(userDataKey)      |
|   3. applyLang() -> i18n sözlüğünden TR/EN metinlerini bağlar.              |
+---------------------------------------+-------------------------------------+
                                        |
+---------------------------------------v-------------------------------------+
| REAKTİF RENDER BORU HATTI (renderAll)                                       |
|   - renderKPIs(): Gelir, Gider, Net Bakiye ve Tasarruf Oranı kartları      |
|   - renderPeriodView(): Seçili Ay / Hafta / Gün işlem listesi               |
|   - renderCategoryBreakdown(): İlerleme çubuklu harcama analizi             |
|   - renderInteractiveCalendar(): Günlük bakiye gösterimli takvim            |
|   - renderSubscriptions(): 12+ platform logolu abonelik takip paneli        |
+-----------------------------------------------------------------------------+
```

### 3.2 Uçtan Uca Sistem Sıralama Şeması (Mermaid Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor User as Kullanıcı
    participant Auth as Auth & Session Engine
    participant Storage as Tarayıcı LocalStorage
    participant State as Central State
    participant UI as DOM & Render Motoru

    User->>UI: Sayfayı Açar (index.html)
    UI->>Auth: init() & currentSession() Kontrolü
    alt Oturum Yok
        Auth-->>UI: #loginPage'i Göster
        User->>Auth: Kullanıcı Adı + Şifre Girişi
        Auth->>Storage: getAccounts() & hashSimple(pass) Doğrulama
        Auth->>Storage: setSession(username)
    end
    Auth->>State: bootApp(username)
    State->>Storage: loadData() (İlgili kullanıcının JSON verisi)
    State->>State: generateRecurringFor(Yıl, Ay) Tahakkuku
    State->>UI: renderAll()
    UI-->>User: KPI'lar, Grafikler, Takvim ve İşlem Listesi Sunulur

    User->>UI: Yeni Abonelik / Gider Ekler (Modal)
    UI->>State: state.transactions.push() & state.recurring.push()
    State->>Storage: saveData() (Otomatik Kayıt)
    State->>UI: renderAll() (Anlık Canlı Güncelleme)
```

---

## 4. KOD YAPISI VE TEKNİK İNCELEME

### 4.1 Proje Dizin Ağacı
```
3butce-panosu/
├── .git/               # Git versiyon kontrol dosyaları
├── .gitattributes      # Satır sonu (LF/CRLF) normalizasyon kuralları
├── .gitignore          # Git dışı bırakma kuralları
├── LICENSE             # MIT Açık Kaynak Lisans Belgesi
├── Web.config          # IIS ve Azure Static Web Apps yapılandırma dosyası
├── index.html          # HTML5, CSS3 ve JavaScript içeren ana monolitik SPA
└── README.md           # Proje teknik dokümantasyonu
```

---

### 4.2 Kritik Kod Blokları ve Teknik Analizleri

#### A. Otomatik Yinelenen ve Abonelik Tahakkuk Algoritması (`index.html`)
Kullanıcı aylar veya yıllar arasında geçiş yaptığında, tanımlı yinelenen gelir ve aboneliklerin seçilen dönemde zaten var olup olmadığını denetleyip eksik olanları takvime otomatik ekleyen algoritma:

```javascript
// index.html (Satır 888 - 902)
function generateRecurringFor(y, m) {
  const period = new Date(y, m - 1, 1);
  const now = new Date(today.getFullYear(), today.getMonth(), 1);
  if (period > now) return; // Gelecek aylara önceden mükerrer kayıt basılmasını engeller

  let changed = false;
  state.recurring.forEach(rx => {
    const start = new Date(rx.startYear, rx.startMonth - 1, 1);
    if (period < start) return;

    // Seçilen ayda bu yinelenen işlem zaten üretilmiş mi?
    const exists = state.transactions.some(tr => tr.recurringId === rx.id && tr.date.startsWith(ymKey(y, m)));
    if (exists) return;

    // Ayın kaç çektiğini hesaplayıp gün taşmasını önler (Örn: Şubat 28/29)
    const day = Math.min(rx.dayOfMonth, daysInMonth(y, m));
    state.transactions.push({
      id: uid(),
      type: rx.kind,
      date: ymKey(y, m) + '-' + pad(day),
      amount: rx.amount,
      description: rx.description,
      category: rx.category || 'diger',
      subCategory: rx.subCategory || '',
      incomeType: rx.incomeType || '',
      recurringId: rx.id,
      note: ''
    });
    changed = true;
  });
  if (changed) saveData();
}
```
* **Teknik İnceleme:** `daysInMonth(y, m)` fonksiyonu (`new Date(y, m, 0).getDate()`) kullanılarak 31 çekmeyen aylarda veya Şubat aylarında gün taşması hataları (out-of-bounds date errors) matematiksel olarak önlenmiştir.

---

#### B. Dinamik Sürüklenebilir Popup Kabuğu (Draggable Modal Shell - `index.html`)
Masaüstü deneyiminde kullanıcıların pencereleri serbestçe taşıyabilmesini sağlayan modüler modal mimarisi:

```javascript
// index.html (Satır 1250 - 1256)
function openPopupShell({ colorClass, title, bodyHtml, footHtml, onMount }) {
  // Modal DOM enjeksiyonu ve backdrop gösterimi
  requestAnimationFrame(() => { dim.classList.add('show'); popup.classList.add('show'); });
  
  function close() {
    dim.classList.remove('show'); popup.classList.remove('show');
    setTimeout(() => { dim.remove(); popup.remove(); }, 180);
  }
  
  makeDraggable(popup, popup.querySelector('.popup-head'));
  if (onMount) onMount(popup, close);
  return { popup, close };
}
```
* **Teknik İnceleme:** Pointer eventleri (`mousedown`, `mousemove`, `mouseup`) ile `makeDraggable` soyutlaması üzerinden pencerelerin ekran dışına çıkması sınırlandırılmıştır.

---

#### C. UTF-8 (BOM) Excel Uyumlu CSV Dışa Aktarma Motoru (`index.html`)
Türkçe karakterlerin Excel'de bozulmadan açılmasını sağlayan Byte Order Mark (BOM) CSV jeneratörü:

```javascript
// index.html (Satır 1465 - 1471)
document.getElementById('exportCsvBtn').onclick = () => {
  const list = rangeList().slice().sort((a, b) => b.date.localeCompare(a.date));
  const rows = [
    ['Date', 'Description', 'Type', 'Category', 'SubCategory', 'Amount'],
    ...list.map(tx => [tx.date, tx.description || tx.bank || '', tx.type, tx.category || '', tx.subCategory || '', tx.amount])
  ];
  const csv = rows.map(r => r.map(v => '"' + (v || '').toString().replace(/"/g, '""') + '"').join(',')).join('\n');
  
  // \uFEFF Byte Order Mark eklenerek Excel'in UTF-8 olarak okuması sağlanır
  const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8;' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `budget_${ymKey(state.year, state.month)}.csv`;
  a.click();
};
```

---

## 5. PROJE NASIL BAŞLATILIR? (ADIM ADIM KURULUM & ÇALIŞTIRMA)

### 5.1 Ön Gereksinimler (Prerequisites)
* **İstemci Tarayıcısı:** Modern bir web tarayıcısı (Google Chrome 80+, Microsoft Edge 80+, Mozilla Firefox 75+, Apple Safari 13+).
* **Geliştirici Ortamı:** Herhangi bir derleyiciye, derleme aracına (bundler/webpack) veya veritabanına ihtiyaç yoktur.

---

### 5.2 Yerel Çalıştırma Talimatları (Local Execution)

#### Yöntem 1: Bağımsız Doğrudan Çalıştırma (Standalone)
Herhangi bir web sunucusu kurmadan doğrudan `index.html` dosyasına çift tıklayarak çalıştırabilirsiniz:
```powershell
Start-Process "C:\Users\ardab\.gemini\antigravity\scratch\3butce-panosu\index.html"
```

#### Yöntem 2: Python Geliştirici Sunucusu İle
```powershell
cd C:\Users\ardab\.gemini\antigravity\scratch\3butce-panosu
python -m http.server 5000
```
* **Erişim Adresi:** `http://localhost:5000`

#### Yöntem 3: Node.js (npx serve) İle
```powershell
cd C:\Users\ardab\.gemini\antigravity\scratch\3butce-panosu
npx serve .
```

#### Yöntem 4: IIS / Windows Server & Azure Üzerinde Dağıtım
Proje kök dizininde yer alan `Web.config` dosyası sayesinde IIS ve Azure App Services üzerinde sıfır ek yapılandırma ile barındırılabilir.

---

## 6. KAPSAMLI KULLANIM KILAVUZU & WORKFLOW

### 6.1 Bütçe Yönetimi Adımları

1. **Giriş / Kayıt Olma:**
   * İlk açılışta kullanıcı adı ve şifre belirleyerek **Kayıt Ol** sekmesinden hesabınızı oluşturun.
   * Şifreler hash'lenerek tarayıcınızın yerel depolama alanında izole olarak saklanır.
2. **Gelir Girişi:**
   * Üst bardaki yeşil **"+ Gelir Ekle"** butonuna basın.
   * Gelir türünü (Maaş, Kira Geliri, Freelance, Yatırım vb.) seçin, tutarı girin ve isterseniz *"Her ay otomatik tekrarla"* kutucuğunu işaretleyin.
3. **2 Seviyeli Gider & Kredi Kartı Takibi:**
   * Kırmızı **"+ Gider Ekle"** butonuna basın.
   * **Harcama Sekmesi:** Ana Kategori (Ev, Ulaşım, Sağlık vb.) ve Alt Kategori (Elektrik, Su, Yakıt vb.) seçerek nakit/banka harcaması kaydedin.
   * **Kredi Kartı Sekmesi:** Banka adı, ekstrenin son ödeme tarihi ve toplam tutarını girerek kart borçlarınızı takip edin.
4. **12+ Popüler Dijital Servis İçin Abonelik Yönetimi:**
   * Mor **"+ Abonelik Ekle"** butonuna basın.
   * Netflix, Spotify, YouTube Premium, Amazon Prime, ChatGPT Plus, Disney+ vb. logolu servislerden birini seçip aylık ücretini kaydedin. Sistem her ay başında bu aboneliği bütçenize otomatik gider yazar.
5. **Takvim & Dönem Navigasyonu:**
   * Sol menüden Yıl ve Ay seçimi yapın.
   * Katlanabilir akordiyon takvimi açarak gün gün nakit akışını ve bakiyeleri gözlemleyin.
6. **Veri Yedekleme ve Excel CSV Aktarımı:**
   * Sol alttaki **Dışa Aktar (JSON)** ile tüm verilerinizi bilgisayarınıza tek dosya olarak yedekleyin.
   * **CSV İndir (Excel)** butonuna basarak tüm finansal dökümünüzü Türkçe karakterleri bozulmayan Excel formatında indirin.

---

### 6.2 Olası Sorunlar ve Çözüm Rehberi (Troubleshooting)

* **Veriler Tarayıcı Kapatılınca Silinir mi?** Hayır. Veriler `localStorage` üzerinde kalıcıdır. Ancak tarayıcı geçmişini temizlerken *"Çerezler ve Site Verileri"* seçeneğini işaretlerseniz silinebilir. Düzenli olarak **JSON Dışa Aktar** ile yedek almanız önerilir.
* **Excel'de CSV Açıldığında Türkçe Karakterler Bozuluyor mu?** Hayır. Sistem CSV dosyasını Byte Order Mark (`\uFEFF`) ile kodladığı için Microsoft Excel dosyayı doğrudan UTF-8 olarak açar.
* **Birden Fazla Kişi Aynı Bilgisayarda Kullanabilir mi?** Evet. Sağ üstteki profil ikonuna tıklayıp **Çıkış Yap** dedikten sonra farklı bir kullanıcı adıyla yeni bir bağımsız bütçe oluşturabilirsiniz.
