# ResolveAI – Claude Code çalışma kuralları

## Proje
- ResolveAI: Mendix ile geliştirilen, AI destekli IT destek talebi yönetim uygulaması (portföy projesi).
- Ortam: Mendix Studio Pro 11.12.9 LTS (macOS Beta), MacBook Pro M4, macOS 27.0.
- Gerçek şirket verisi, şirket adı veya şirket sistemleri kullanılmaz. Sadece örnek veri.
- Versiyon kontrol: kişisel GitHub private repo. Commit/push Studio Pro'dan, kullanıcı yapar.

## Studio Pro MCP bağlantısı
- Sunucu: mendix-studio-pro, http://localhost:2121/mcp. Studio Pro açık değilse bağlantı yoktur.
- Mendix modelini yalnızca MCP araçlarıyla değiştir; .mpr veya mprcontents dosyalarını doğrudan düzenleme.

## Çalışma şekli
- Model değişikliklerinden önce planını göster, onay bekle.
- Her değişiklikten sonra ped_check_errors çalıştır, sonucu tablo halinde raporla.
- Bir düzeltme denemesi başarısız olursa dur ve raporla; tahminle devam etme.
- Raporlar Türkçe, Mendix öğe adları İngilizce.

## Mendix kuralları
- Proje modülü: TicketManagement. MyFirstModule ve Marketplace modüllerine dokunma.
- Enumeration değer adlarında Java ayrılmış kelimeleri kullanma (new, class, default, public vb.).
  Örnek: TicketStatus'ta Name = NewTicket, Caption = "New".
- Kategoriler silinmez, IsActive = false ile pasifleştirilir.

## Klasör düzeni (TicketManagement)
- Entity başına klasör: Ticket, Category (yeni entity'ler için de aynı kalıp).
- Her entity klasörünün altında alt klasörler: Actions (ACT_ microflow'lar), Enum (o entity'nin enumeration'ları), Pages (sayfalar), Constants (modül sabitleri, örn. Ticket/Constants/SLA_HighHours).
  Örnek: Ticket/Actions/ACT_Ticket_Submit, Ticket/Enum/TicketStatus, Ticket/Pages/Ticket_AgentEdit.
- Entity'ye bağlı olmayan özellikler kendi klasöründe: Dashboard (Actions, Pages), SampleData (Actions).
- Yeni öğeleri bu düzene göre oluştur; araç klasöre koyamıyorsa kullanıcıya hedef klasörü bildir.

## Bilinen MCP sınırları (Studio Pro 11.12.9)
- Enumeration değerleri yeniden adlandırılamaz → kullanıcıdan Studio Pro'da yapmasını iste.
- Aynı çağrıdaki birden fazla işlem gönderilen sırayla uygulanmayabilir → riskli işlemleri ayrı çağrılarda yap.
- Module Security ve App Security belgelerine erişilemez → rol ve user role işlemleri kullanıcıya bırakılır.
- Sayfa erişim rolleri (allowed roles) araçla ayarlanamaz → kullanıcı Studio Pro'da ayarlar. Butondan, menüden veya URL'den açılan rolsüz sayfa hata verir.
- Sayfa aracı sayfayı klasöre koyamaz (sayfalar modül kökünde oluşur) → kullanıcıya hangi klasöre taşıyacağını söyle.
- Microflow erişim rolleri (allowedModuleRoles) araçla ayarlanabilir.
- Aynı çağrıda aynı listeye birden fazla öğe eklenince (microflow nesneleri, entity'ler, erişim kuralları, allowedModuleRoles) öğeler ters sırada kaydedilir → her eklemeden sonra indeksleri yeniden oku, `$id(...)` referanslarını varsayımla kurma.
- Microflow, henüz var olmayan bir sayfayı (Show page) referans ederse oluşturulamaz → önce sayfaları, sonra microflow'u oluştur.
- TextBox yalnızca String, sayı ve AutoNumber attribute'larına bağlanabilir; salt okunur da olsa enum ve tarih alanlarında kullanılamaz → enum için RadioButtonGroup veya Combobox, tarih için DatePicker kullan.

## Güvenlik modeli
- Modül rolleri: Requester (User), Agent (Agent user role), Admin (Administrator).
- Requester yalnızca Ticket_Requester = CurrentUser olan talepleri ve IsInternal = false yorumları görür.
- Portal talebinde Ticket_Requester, ACT_Ticket_CreateNew ile CurrentUser'ın Account'u olarak atanır.
- Agent user role'ü User'ın modül rollerini de (Requester dahil) taşır. "Kullanıcı Requester mı?" kontrolü modül rolüyle yapılmaz; SUB_CurrentUser_IsAgent kullanılır (Agent veya Administrator user role'ü yoksa Requester).
- Agent, diğer kullanıcıların System.User.Name ve UserRoles bilgisini okuyamaz. Bu yüzden:
  - Kullanıcı adı gösterilecek yerlerde caption: FullName doluysa FullName, değilse Name.
  - Yorum yazarı gibi kalıcı gösterimlerde ad, kaydedilirken metin olarak saklanır (TicketComment.AuthorName).
  - Rol bazlı kullanıcı listeleri microflow veri kaynağıyla getirilir (DS_Account_Agents).
- Demo kullanıcılar Administration.Account entity'siyle oluşturulmalı (System.User değil).

## Tema ve UI kuralları
- Tema dosyaları yalnızca `theme/web` altında. Atlas_Core ve diğer Marketplace modüllerinin dosyaları, `theme-cache` ve `deployment` değiştirilmez.
- `custom-variables.scss`: sadece değişkenler (marka token'ları `--rai-*` ve Atlas değişkenleri). Kural veya `@font-face` yazma; dosya birden çok kez derlenir.
- Kurallar `_rai-*.scss` partial'larında, `main.scss` içinden import edilir: fonts, layout (menü/üst bar), page (başlık), login, cards (dashboard), badges, grid, controls (buton/form/popup), detail (detay sayfası).
- Renk kontrastı (WCAG AA): teal `#22C3A6` üzerinde beyaz yazı kullanma, lacivert `#0F1B3D` kullan. Beyaz zeminde teal yazı için `--rai-teal-text`, sayfa zemininde ikincil metin için `--rai-text-muted-bg`.
- Widget'larda inline `style` yok; sınıf ve dinamik sınıf kullan.
- Butonlar: ekranda tek ana eylem Primary (teal), diğerleri Default. Success stili kullanılmaz.
- Sayfa başlığı: Title + `page-subtitle` sınıflı kısa açıklama (popup'larda yok). LayoutGrid olmayan detay sayfasında başlık `page-heading`, DataView `page-detail`.
- Form etiketleri değerin üstünde: DataView Label width = 0 (yatay yerleşimde uzun etiketler kesiliyor). Uzun formda DataView sınıfı `rai-form-grid` (992px ve üstünde iki sütun).
- Detay sayfası düzeni (örnek: Ticket_RequesterDetail, stiller `_rai-detail.scss`): DataView `ticket-detail` → `ticket-detail-header` (H1 nesnenin başlığı `ticket-detail-title`, gri satır `detail-meta`, rozetler `rai-badge-row rai-badge-row--plain`) → `detail-grid` (solda `detail-stack` içinde `detail-card`'lar, sağda dar "Details" kartı; mobilde tek sütun) → altta liste kartları. Details satırı: `detail-item` içinde `detail-label` + `detail-value`. Uzun metin: `detail-text`.
- Liste boş durum metinleri CSS'tedir (`rai-list--articles`, `rai-list--comments`); ListView'da ayrı bir ayar yok. Çok dilliliğe geçilirse taşınmalı.
- Rozetler: metinde `rai-badge` + dinamik sınıf `rai-badge--<enum değer adı>`; Data Grid 2'de `columnClass` ifadesiyle `rai-cell-badge rai-badge--<enum değer adı>`. Yeni Status/Priority değeri eklenince `_rai-badges.scss` ve sayfalardaki ifadeler güncellenir.
- Data Grid 2: Title/Name sütunu Auto-fill + `'rai-col-main'`; uzun ikincil metin Auto-fit + `'rai-col-text'`; diğerleri Auto-fit + Min width "Set by content". Auto-fill sütununda Min width ayarı etkisizdir, alt sınır CSS'ten gelir.
- Dashboard kartları: kapsayıcı `stat-grid`, kart `stat-card stat-card--<ad>`. Yorum ve bağlı makale listeleri: `rai-list`.
- Grafik renkleri Custom layout / Custom series options JSON'undadır. Durum grafiğinin renk sırası DS_Dashboard_ByStatus'un öğe sırasına bağlıdır.
- İkonlar: Atlas_Core.Atlas koleksiyonu. Üst bardaki dil seçici CSS ile gizlidir; ikinci dil eklenirse `_rai-layout.scss`'teki kural kaldırılır.
- ped_check_errors SCSS'i denetlemez; tema değişikliğini Studio Pro'nun `sass` aracıyla geçici klasöre derleyerek kontrol et. Yeni tema dosyasından sonra kullanıcı F4 (Synchronize App Directory) yapar.

## Sıradaki işler
Tamamlanan:
- v0.1: domain model, güvenlik, talep akışı.
- v0.2: talep detayı, yorumlar, iç notlar, WaitingForUser → InProgress, Agent'larla sınırlı Assignee.
- v0.3: bilgi bankası (makale yönetimi, Requester araması, talebe çözüm makalesi bağlama, çözülmüş talepten makale oluşturma).
- v0.4: kural tabanlı yönlendirme (RoutingRule yönetimi, yeni talepte otomatik kategori/öncelik) + basit SLA (DueDate, Overdue işareti).
- v0.5: dashboard (sayı kartları, dağılımlar, grafikler) + örnek veri (ACT_SampleData_Load, tekrar çalıştırılabilir).

Sıradaki:
- v1.0: test, README ve demo.
