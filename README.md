# 🤖 AI-Driven Customer Retention & Churn Analysis System
### (Yapay Zeka Destekli Müşteri Tutma ve Kayıp Analiz Sistemi)

Bu proje, e-ticaret işletmelerindeki **Müşteri Kaybını (Churn)** önlemek amacıyla geliştirdiğim, **n8n** ve **OpenAI** tabanlı tam otomatik bir analiz ve geri kazanım sistemidir.

## 🚀 Proje Ne İşe Yarar?
Sistem, müşteri veritabanını (CRM/Google Sheets) günlük olarak tarar. Sipariş sıklığı azalan, sepet tutarı düşen veya şikayet kaydı açan müşterileri tespit eder. Yüksek riskli müşteriler için Yapay Zeka (AI) devreye girerek, soruna özel kişiselleştirilmiş "Gönül Alma" e-postaları hazırlar ve yönetici onayına sunar.

## ✨ Temel Özellikler
- **📊 Otomatik Veri Madenciliği:** Her sabah 09:00'da müşteri verilerini tarar ve günceller.
- **🧮 Dinamik Risk Skorlama:** JavaScript algoritması ile her müşteri için *Recency (Yenilik)* ve *Monetary (Parasal)* değerlerine göre 0-100 arası bir **Churn Skoru** hesaplar.
- **🤖 AI Destekli İletişim:** Riskli müşterinin neden mutsuz olduğunu (örn: Kargo gecikmesi) anlar ve GPT-4o-mini modeli ile ona özel empati dolu bir e-posta taslağı yazar.
- **🛡️ Human-in-the-Loop (İnsan Denetimi):** E-postaları otomatik göndermek yerine **Gmail Taslaklarına** kaydeder ve yöneticiye **Telegram** üzerinden rapor sunar. Böylece marka dili korunur.

## 🛠️ Kullanılan Teknolojiler
- **Orkestrasyon:** [n8n](https://n8n.io/)
- **Yapay Zeka:** OpenAI (GPT-4o-mini)
- **Veritabanı:** Google Sheets
- **Programlama:** JavaScript (Node.js Code Node)
- **Bildirimler:** Telegram Bot API & Gmail API

## 🔄 İş Akışı (Workflow) Adımları
1. **Daily Risk Check:** Zamanlayıcı (Cron) tetiklenir.
2. **Fetch Data:** Google Sheets'ten güncel müşteri verileri çekilir.
3. **Calculate Score:** JS kodu ile harcama düşüş oranları ve son sipariş tarihi analiz edilir.
4. **Logic Gate (IF):** Müşteri "Yüksek Risk" grubunda mı? Kontrol edilir.
5. **AI Generation:** Riskli ise, OpenAI'a prompt gönderilir ve e-posta metni oluşturulur.
6. **Action:** Yöneticiye Telegram mesajı atılır ve Gmail'de taslak oluşturulur.

## 📥 Kurulum (Nasıl Kullanılır?)
1. Bu repodaki `.json` dosyasını indirin.
2. n8n panelinizde "Import from File" diyerek dosyayı yükleyin.
3. Google Sheets, OpenAI, Telegram ve Gmail bağlantılarınızı (Credentials) tanımlayın.
4. "Active" butonuna basarak sistemi çalıştırın.
5. 
📞 İletişim & Destek
Bu proje veya benzer n8n otomasyonları hakkında danışmanlık almak isterseniz: 👉 Web Sitemi Ziyaret Edin: emrahdemirkoc.com 📧 E-posta: emrahdemirkoc@gmail.com
---
*Developed by Emrah Demirkoc*
