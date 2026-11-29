# apple-account-migration

Kişisel Apple servislerini bir Apple hesabından diğerine taşırken eski hesabı Apple Developer işleri için korumaya yönelik, güvenliği öne alan ve aşama aşama ilerleyen bir yöntem. Planlama, kontrol ve rutin komutlarda yapay zekâ asistanlarından yardım alan, ama her kararı ve geri alınamayan her adımı insanda tutmak isteyenler için yazıldı.

> Bu bir yazılım değil, dokümantasyondur. Kuralları hiçbir araç zorlamaz ve uygulanmaları veri kaybı olmayacağını garanti etmez. Bu proje Apple Inc. ile bağlantılı değildir ve Apple tarafından desteklenmez.

## Kimler için

- İki Apple hesabınız varsa ve kişisel verileriniz ile servisleriniz ikisine dağılmışsa.
- Hesaplardan biri çalışmaya devam etmesi gereken bir Apple Developer üyeliği taşıyorsa.
- Bir şey silinmeden ya da birleştirilmeden önce yazılı plan, kontrol edilmiş yedek ve bağımsız inceleme istiyorsanız.

Managed Apple Account'lar, iCloud Photos veya iCloud Drive birleştirmeleri, aile çapında taşımalar ve test edilmemiş bölge ya da diller kapsam dışıdır.

## Nasıl kullanılır

Ana dokümanlar İngilizcedir:

1. [docs/safety-model.md](docs/safety-model.md) ve [docs/lessons-learned.md](docs/lessons-learned.md) dosyalarını okuyun.
2. [templates/migration-plan.md](templates/migration-plan.md) dosyasını kopyalayıp doldurun ve inceletin.
3. [phases/](phases/) altındaki on aşamayı sırayla uygulayın; her aşamayı bir aşama raporu ve inceleme ile kapatın.
4. Riskleri [templates/risk-register.md](templates/risk-register.md) ile izleyin ve işi [templates/final-signoff.md](templates/final-signoff.md) ile kapatın.

Temel kural: Doğrulanmış bir yedek ve operatörün açık onayı olmadan geri alınamayan hiçbir işlem yapılmaz.

## Sınırlamalar

- Yöntemin tamamı **tek bir gerçek taşımaya** ([CASE-001](case-studies/001-developer-account-separation.md)) ve tek bir ortama dayanır.
- Birçok ortam ve adım **test edilmedi**: başka işletim sistemi sürümleri, diller ve bölgeler, başka hesap ve aile yapıları, geri yükleme testi ve önerilen kontrollerin bir kısmı. Ayrıntı: [docs/tested-environment.md](docs/tested-environment.md).
- Tüm kurallara uyulsa bile **veri kaybı olmayacağı garanti edilmez**.
- **Yapay zekâ incelemesi**, operatörün kendi onayının ve kontrolünün yerine geçmez.

## Lisans

Copyright © 2026 mucahitimre. CC BY 4.0 ile lisanslanmıştır; bkz. [LICENSE](LICENSE).
