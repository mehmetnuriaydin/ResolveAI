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

## Bilinen MCP sınırları (Studio Pro 11.12.9)
- Enumeration değerleri yeniden adlandırılamaz → kullanıcıdan Studio Pro'da yapmasını iste.
- Aynı çağrıdaki birden fazla işlem gönderilen sırayla uygulanmayabilir → riskli işlemleri ayrı çağrılarda yap.
- Module Security ve App Security belgelerine erişilemez → rol ve user role işlemleri kullanıcıya bırakılır.

## Güvenlik modeli
- Modül rolleri: Requester (User), Agent (Agent user role), Admin (Administrator).
- Requester yalnızca Ticket_Requester = CurrentUser olan talepleri ve IsInternal = false yorumları görür.
- Portal talebinde Ticket_Requester, microflow ile CurrentUser olarak atanmalı (henüz yapılmadı).

## Sıradaki işler
- Portal talebi oluşturma microflow'u (Ticket_Requester = CurrentUser)
- Sayfalar ve navigasyon (rol bazlı)
- Demo kullanıcılarla rol testi
