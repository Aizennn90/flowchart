%% Ini adalah flowchart untuk BPS Scraper (LENGKAP)
graph TD
    A([Mulai]) --> B{Pilih Sumber Data?}

    %% --- CABANG 1: Publikasi (Script 3 - BARU) ---
    B -- "Publikasi" --> F1[[Setup Log & Driver Publikasi]]
    F1 --> F2{Iterasi per Batch?}
    F2 -- Ada Batch --> F3[Jalankan scrape_batch]
    F3 --> F4[Loop Hal: Kumpulkan Link (get_publication_links)]
    F4 --> F5{Ada Link? & Belum Max Batch?}
    F5 -- Ya (Lanjut Hal) --> F4
    F5 -- Tidak (Selesai Kumpul Link) --> F6
    F6 --> F7{Ada Link Terkumpul?}
    F7 -- Ya --> F8[Loop Link: Ambil Detail (scrape_publication_details)]
    F8 -- Selesai Detail --> F9
    F7 -- Tidak --> F9
    F9 --> F10[(Simpan Data Batch ke CSV)]
    F10 --> F11[driver.quit]
    F11 --> F2
    F2 -- Selesai Batch --> Z([Selesai])


    %% --- CABANG 2: Berita Resmi Statistik (Script 1) ---
    B -- "Berita Resmi Statistik" --> D1[[Setup Log & Driver BRS]]
    D1 --> D2{Iterasi per Batch?}
    D2 -- Ada Batch --> D3[Jalankan scrape_batch]
    D3 --> D4{if start_page == 1?}
    D4 -- Ya --> D5[Tunggu Manual CAPTCHA]
    D4 -- Tidak --> D6
    D5 --> D6
    D6 --> D7[Loop Hal: get_press_release_links]
    D7 --> D8{Ada Link di Hal?}
    D8 -- Ya --> D9[Loop Link: scrape_press_release_details]
    D8 -- Tidak (Selesai Hal) --> D10
    D9 -- Selesai Link di Hal --> D7
    D10 --> D11[(Simpan Data Batch ke CSV)]
    D11 --> D12[driver.quit]
    D12 --> D2
    D2 -- Selesai Batch --> Z

    %% --- CABANG 3: Berita / Pers (Script 2) ---
    B -- "Berita / Pers" --> E1[[Setup Log & Driver Berita]]
    E1 --> E2{Iterasi per Batch?}
    E2 -- Ada Batch --> E3[Jalankan scrape_news_batch]
    E3 --> E4[Loop Hal: get_news_links]
    E4 --> E5{Ada Link di Hal?}
    E5 -- Ya --> E6[Loop Link: scrape_news_details]
    E5 -- Tidak (Selesai Hal) --> E7
    E6 -- Selesai Link di Hal --> E4
    E7 --> E8[(Simpan Data Batch ke CSV)]
    E8 --> E9[driver.quit]
    E9 --> E2
    E2 -- Selesai Batch --> Z

    %% --- Definisi Bentuk (Shape) ---
    style A fill:#D6FAD2,stroke:#333
    style Z fill:#D6FAD2,stroke:#333
    style B fill:#FFF3C4,stroke:#333
    style D2 fill:#FFF3C4,stroke:#333
    style D4 fill:#FFF3C4,stroke:#333
    style D8 fill:#FFF3C4,stroke:#333
    style E2 fill:#FFF3C4,stroke:#333
    style E5 fill:#FFF3C4,stroke:#333
    style F2 fill:#FFF3C4,stroke:#333
    style F5 fill:#FFF3C4,stroke:#333
    style F7 fill:#FFF3C4,stroke:#333
    style D11 fill:#D8EFFF,stroke:#333
    style E8 fill:#D8EFFF,stroke:#333
    style F10 fill:#D8EFFF,stroke:#333
    style D1 fill:#EED8FF,stroke:#333
    style E1 fill:#EED8FF,stroke:#333
    style F1 fill:#EED8FF,stroke:#333
