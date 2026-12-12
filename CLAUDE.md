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

## Sıradaki işler
Tamamlanan:
- v0.1: domain model, güvenlik, talep akışı.
- v0.2: talep detayı, yorumlar, iç notlar, WaitingForUser → InProgress, Agent'larla sınırlı Assignee.
- v0.3: bilgi bankası (makale yönetimi, Requester araması, talebe çözüm makalesi bağlama, çözülmüş talepten makale oluşturma).
- v0.4: kural tabanlı yönlendirme (RoutingRule yönetimi, yeni talepte otomatik kategori/öncelik) + basit SLA (DueDate, Overdue işareti).
- v0.5: dashboard (sayı kartları, dağılımlar, grafikler) + örnek veri (ACT_SampleData_Load, tekrar çalıştırılabilir).

Sıradaki:
- v1.0: test, README ve demo.
