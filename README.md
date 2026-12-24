
# LogLens Lite v1.4

Tarayıcıda çalışan, sunucuya veri göndermeyen (0-byte upload) basit bir SOC log triyaj, IOC çıkarma ve SIEM sorgu üretici aracı.

- **Canlı Demo:** https://shrill-shape-a93f.zeynalovmushfig.workers.dev
- **Teknolojiler:** Tek dosyalı HTML/CSS/JS, Cloudflare Workers Static Assets (`_headers`), GoatCounter (anonim sayfa/olay telemetrisi)

## Özellikler
- SSH brute-force, başarısız giriş sonrası başarılı oturum, şüpheli kabuk/komut ve CVE kalıpları için kural tabanlı tarama
- Defang destekli IOC çıkarma (Public/Private IPv4, URL, domain, hash, CVE) ve pasif OSINT bağlantıları
- 0–100 risk skoru, zaman çizelgesi ve IP bazlı olay filtreleme
- Splunk (SPL), Microsoft Sentinel (KQL), Elastic/Kibana ve Linux `grep/awk` sorgu üretimi
- CSV, JSON ve yazdırılabilir HTML triyaj raporu dışa aktarımı

## Ekran Görüntüleri
- ![Findings Summary](Screenshot%202026-12-24%20183905.png)
- ![Flagged Events](Screenshot%202026-12-24%20183937.png)
- ![Extracted IOCs](Screenshot%202026-12-24%20183959.png)
- ![SIEM Hunt Queries](Screenshot%202026-12-24%20184006.png)

## Bilinen Sınırlamalar
- Tarayıcı içi düz metin analizi yapar; 15 MB üzeri dosyalarda ilk 15 MB işlenir, `.evtx`/`.pcap` doğrudan ayrıştırılmaz.
- Regex tabanlı kurallar yanlış pozitif/negatif üretebilir; IP ilişkilendirmesi satır bazlıdır.

## AI Kullanım Notu
Proje kapsamı, örnek loglar, çıktı doğrulaması ve yayın süreci tarafımdan yönetildi; arayüz ve kural iskeletinin oluşturulmasında yapay zekâ desteği alındı.
