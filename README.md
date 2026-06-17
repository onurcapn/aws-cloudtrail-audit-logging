# AWS CloudTrail Audit & Logging Security Laboratory

Choose Language / Dil Seçin:
* [🇹🇷 Türkçe Dokümantasyon](#-aws-cloudtrail-denetim-ve-loglama-güvenlik-laboratuvarı)
* [🇺🇸 English Documentation](#-aws-cloudtrail-audit--logging-security-laboratory)

---

# 🇹🇷 AWS CloudTrail Denetim ve Loglama Güvenlik Laboratuvarı

Bu laboratuvar çalışmasında, AWS bulut altyapısının "kara kutusu" ve en kritik adli analiz (forensics) mekanizması olan **CloudTrail** servisinin güvenlik denetimi gerçekleştirilmiştir. **Prowler** siber güvenlik aracı kullanılarak altyapıdaki izleme ve loglama zafiyetleri tespit edilmiş, risk analizi yapılmış ve ardından sistem güvenli bir şekilde sıkılaştırılmıştır (Remediation).

---

## 1. Bu Çalışmayı Neden Yaptık?

Bulut güvenliğinde **"Göremediğiniz şeyi koruyamazsınız"** ilkesi esastır. AWS CloudTrail; altyapı üzerinde hangi kullanıcının, hangi API çağrısını, hangi IP adresinden ve ne zaman gerçekleştirdiğini saniye saniye kaydeden adli bir mekanizmadır.

Bu laboratuvarın amacı; **Prowler CLI** ile loglama altyapısındaki kör noktaları tespit etmek, **CIS (Center for Internet Security)** standartlarına göre sistemi yapılandırmak ve olası bir siber saldırı anında **"olay müdahale" (Incident Response)** kabiliyetimizi en üst seviyeye çıkarmaktır.

> [!IMPORTANT]
> CloudTrail sadece bir loglama aracı değildir; bulut ortamında gerçekleştirilen her işlemin inkar edilemez kanıtıdır. Bir güvenlik ihlali durumunda saldırganın ayak izlerini takip edebilmenin tek yolu eksiksiz yapılandırılmış bir CloudTrail altyapısıdır.

---

## 2. Yapmazsak Ne Olurdu? (Kıyamet Senaryosu)

Eğer bu sıkılaştırma (hardening) çalışmasını yapmasaydık ve CloudTrail servisimiz kapalı ya da eksik yapılandırılmış olsaydı:

* 🚨 **Tam Körlük (Total Blindness):** Altyapıya sızan bir saldırgan; veritabanlarını sildiğinde, yeni kullanıcılar açtığında veya sunucuları imha ettiğinde içeride kimin, neyi, nasıl yaptığını asla öğrenemezdik.
* 🔍 **Adli Analiz (Forensics) İmkansızlığı:** Herhangi bir siber olay sonrası yasal mercilere veya siber sigorta şirketlerine sunabileceğimiz hiçbir kanıt (audit trail) kalmazdı.
* 🥷 **Saldırganların İz Silme Kolaylığı:** Gelişmiş kalıcı tehditler (APT), sızdıkları sistemde ilk olarak log mekanizmalarını hedefler. İlk etapta global bir izleme yolunun olmaması, saldırganca açılan tüm "arka kapıların" (Backdoors) gizli kalmasını sağlardı.

---

## 3. Prowler CLI Denetimi ve Bulgular

Lokal makine üzerinden AWS profili doğrulandıktan sonra, loglama altyapısının durumunu analiz etmek için aşağıdaki Prowler komutu çalıştırılmıştır:

```bash
prowler aws --service cloudtrail -f eu-central-1
```

### İlk Tarama Bulguları (Terminal Tablosu)

İlk taramada loglama altyapısının devre dışı olduğu veya eksik yapılandırıldığı tespit edilmiştir:

![İlk Tarama Bulguları](assets/Ekran%20Resmi%202026-06-17%2015.14.11.png)
*(Kanıt Dosyası: [Ekran Resmi 2026-06-17 15.14.11.png](file:///Users/onur/Desktop/CLOUDTRA%C4%B0L/assets/Ekran%20Resmi%202026-06-17%2015.14.11.png))*

| Sağlayıcı (Provider) | Servis (Service) | Durum (Status) | Critical | High | Medium | Low |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **AWS** | **CloudTrail** | 🔴 **FAIL (4)** | 0 | **1** | 0 | 3 |

**Bulgu Analizi:** 
* Sistemde aktif olarak çalışan ve tüm bölgeleri kapsayan global bir izleme yolu (Trail) bulunmadığı için denetim **FAIL** vermiştir.
* **1 adet HIGH** seviyeli bulgu, altyapının adli analiz aşamasında tamamen kör olduğunu göstermektedir.

---

## 4. İyileştirme Süreci (Remediation) & Maliyet/Fayda Analizi

Tespit edilen HIGH seviyeli güvenlik açığını kapatmak adına AWS Management Console üzerinden sıfır maliyetli ve güvenli bir iyileştirme stratejisi izlenmiştir.

### Uygulanan Sıkılaştırma Adımları:

1. **Global İzleme Yolu Oluşturma:** AWS CloudTrail konsoluna gidilerek hızlı kayıt moduyla global bir izleme yolu (`management-events`) oluşturulmuştur.
2. **Çok Bölgeli Kayıt (Multi-Region Trail):** Çok Bölgeli Kayıt özelliği aktif edilerek (**Evet**), sadece aktif çalışılan bölge değil, AWS üzerindeki tüm coğrafi bölgeler anlık izleme kapsamına alınmıştır.

AWS Console üzerindeki başarılı yapılandırma adımı aşağıdaki görselde doğrulanmıştır:

![AWS CloudTrail Console Yapılandırması](assets/Ekran%20Resmi%202026-06-17%2015.20.20.png)
*(Kanıt Dosyası: [Ekran Resmi 2026-06-17 15.20.20.png](file:///Users/onur/Desktop/CLOUDTRA%C4%B0L/assets/Ekran%20Resmi%202026-06-17%2015.20.20.png))*

### Remediation Sonrası Prowler Sonuçları:

Sıkılaştırma adımlarından sonra denetim komutu tekrar çalıştırılmıştır:

```bash
prowler aws --service cloudtrail -f eu-central-1
```

![Remediation Sonrası Prowler Taraması](assets/Ekran%20Resmi%202026-06-17%2015.22.02.png)
*(Kanıt Dosyası: [Ekran Resmi 2026-06-17 15.22.02.png](file:///Users/onur/Desktop/CLOUDTRA%C4%B0L/assets/Ekran%20Resmi%202026-06-17%2015.22.02.png))*

| Sağlayıcı (Provider) | Servis (Service) | Durum (Status) | Critical | High | Medium | Low |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **AWS** | **CloudTrail** | 🟡 **FAIL (8)** | 0 | **0** | 4 | 4 |

> [!TIP]
> **Siber Güvenlik Mühendisi Notu (Maliyet / Fayda Analizi):**
> **Neden S3 Data Olayları FAIL Bırakıldı?** 
> Yapılan ikinci denetimde `cloudtrail_s3_dataevents` kurallarının FAIL kalması, mühendislik ekibimiz tarafından bilerek ve isteyerek (Maliyet/Fayda analizi çerçevesinde) tercih edilmiştir. AWS, S3 veri olaylarının (okuma/yazma) loglanması için işlem başına ücret (data events fee) yansıtmaktadır. Test ortamında gereksiz maliyet ve fatura riski oluşturmamak adına, sadece yönetimsel olayların ücretsiz takibi tercih edilmiştir.
> 
> Bu yaklaşım, gerçek dünya senaryolarında bir siber güvenlik mühendisinin bütçe yönetim yetkinliğini kanıtlar niteliktedir. HIGH seviyeli riskimiz başarıyla **0**'a indirilmiş ve temel yönetimsel güvenlik sağlanmıştır.

---

## 5. Güvenli Ortam Temizliği (Lab Cleanup)

Laboratuvar çalışmasının tamamlanmasının ve doğrulanmasının ardından, bulut güvenliği standartları (De-provisioning) gereği ortamda hiçbir artık ve ek maliyet riski bırakılmamıştır:

1. Oluşturulan `management-events` isimli CloudTrail izleme yolu durdurulmuş ve kalıcı olarak silinmiştir.
2. Logların biriktiği otomatik oluşturulmuş AWS S3 bucket'ının içi boşaltılarak sistemden tamamen temizlenmiştir.

---
---

# 🇺🇸 AWS CloudTrail Audit & Logging Security Laboratory

In this laboratory study, a security audit of **AWS CloudTrail**, the "black box" of AWS cloud infrastructure and the most critical forensic analysis (forensics) mechanism, was performed. **Prowler** cybersecurity auditing tool was utilized to detect monitoring and logging vulnerabilities in the infrastructure, risk analysis was conducted, and the system was securely hardened (Remediation).

---

## 1. Why We Did This?

In cloud security, the principle of **"You cannot protect what you cannot see"** is fundamental. AWS CloudTrail is a forensic mechanism that records second-by-second which user made which API call, from which IP address, and when, on the infrastructure.

The purpose of this laboratory is to detect blind spots in the logging infrastructure using **Prowler CLI**, configure the system according to **CIS (Center for Internet Security)** standards, and maximize our **"Incident Response"** capability in the event of a potential cyber attack.

> [!IMPORTANT]
> CloudTrail is not just a logging tool; it is the irrefutable evidence of every action performed in the cloud environment. In the event of a security breach, a fully configured CloudTrail infrastructure is the only way to track the attacker's footprints.

---

## 2. What If We Didn't? (The Doomsday Scenario)

If we had not performed this hardening work and our CloudTrail service was disabled or misconfigured:

* 🚨 **Total Blindness:** An attacker infiltrating the infrastructure could delete databases, create new users, or destroy servers without us ever knowing who did what and how.
* 🔍 **Impossibility of Forensic Analysis:** After any cyber incident, we would have no evidence (audit trail) to present to law enforcement, regulators, or cyber insurance companies.
* 🥷 **Attacker's Ease of Erasing Traces:** Advanced Persistent Threats (APTs) target logging mechanisms first. The lack of a global trail initially would allow all "Backdoors" opened by the attacker to remain hidden.

---

## 3. Prowler CLI Audit & Findings

After verifying the AWS profile on the local machine, the following Prowler command was run to analyze the status of the logging infrastructure:

```bash
prowler aws --service cloudtrail -f eu-central-1
```

### Initial Scan Findings (Terminal Table)

The first scan revealed that the logging infrastructure was disabled or misconfigured:

![Initial Scan Findings](assets/Ekran%20Resmi%202026-06-17%2015.14.11.png)
*(Evidence File: [Ekran Resmi 2026-06-17 15.14.11.png](file:///Users/onur/Desktop/CLOUDTRA%C4%B0L/assets/Ekran%20Resmi%202026-06-17%2015.14.11.png))*

| Provider | Service | Status | Critical | High | Medium | Low |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **AWS** | **CloudTrail** | 🔴 **FAIL (4)** | 0 | **1** | 0 | 3 |

**Findings Analysis:**
* The audit returned **FAIL** because there was no active global trail covering all regions.
* The **1 HIGH** severity finding indicates total blindness during the forensic analysis phase.

---

## 4. Remediation Process & Cost/Benefit Analysis

To close the detected HIGH-severity security vulnerability, a zero-cost and secure remediation strategy was implemented via the AWS Management Console.

### Hardening Steps Applied:

1. **Create a Global Trail:** A global trail named `management-events` was created with quick logging mode by navigating to the AWS CloudTrail console.
2. **Multi-Region Trail:** The Multi-Region Trail feature was enabled (**Yes**), bringing not only the active region but all geographic regions on AWS under instant monitoring.

The successful configuration step on the AWS Console is verified in the image below:

![AWS CloudTrail Console Configuration](assets/Ekran%20Resmi%202026-06-17%2015.20.20.png)
*(Evidence File: [Ekran Resmi 2026-06-17 15.20.20.png](file:///Users/onur/Desktop/CLOUDTRA%C4%B0L/assets/Ekran%20Resmi%202026-06-17%2015.20.20.png))*

### Prowler Results Post-Remediation:

After the hardening steps, the audit command was run again:

```bash
prowler aws --service cloudtrail -f eu-central-1
```

![Prowler Scan Post-Remediation](assets/Ekran%20Resmi%202026-06-17%2015.22.02.png)
*(Evidence File: [Ekran Resmi 2026-06-17 15.22.02.png](file:///Users/onur/Desktop/CLOUDTRA%C4%B0L/assets/Ekran%20Resmi%202026-06-17%2015.22.02.png))*

| Provider | Service | Status | Critical | High | Medium | Low |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **AWS** | **CloudTrail** | 🟡 **FAIL (8)** | 0 | **0** | 4 | 4 |

> [!TIP]
> **Cybersecurity Engineer's Note (Cost / Benefit Analysis):**
> **Why S3 Data Events were left failed?**
> The fact that the `cloudtrail_s3_dataevents` rules remained FAIL in the second audit was deliberately chosen by our engineering team as part of a Cost/Benefit analysis. AWS charges a per-event fee for logging S3 data events (read/write). To avoid unnecessary cost and billing risks in the test environment, we preferred to only track management events for free.
> 
> This approach demonstrates a cybersecurity engineer's competency in budget management in real-world scenarios. Our HIGH-severity risk was successfully reduced to **0**, and fundamental administrative security has been established.

---

## 5. Lab Cleanup

Following the completion and verification of the laboratory work, no remnants or additional cost risks were left in the environment as per cloud security de-provisioning standards:

1. The created CloudTrail named `management-events` was stopped and permanently deleted.
2. The automatically created AWS S3 bucket where the logs were stored was emptied and completely removed from the system.
