# GreenWave Survey — User Research & Feedback Web Application

**GreenWave Survey** არის კვლევითი და გამოკითხვის ვებაპლიკაცია, რომელიც შექმნილია **GreenWave AI** პროექტის ფარგლებში მომხმარებელთა მუსიკალური ჩვევების, განწყობის მიხედვით ტრეკების შერჩევის საჭიროებებისა და პლატფორმის გამოყენების გამოცდილების შესასწავლად. სტანდარტული ფორმის ნაცვლად, გამოკითხვა აწყობილია დამოუკიდებელ ინტერაქტიულ ვებსაიტად და პირდაპირ უკავშირდება Google Sheets მონაცემთა ბაზას.

---

## Live Links & Project Resources

* **Live Survey Web App (GitHub Pages):** `https://zazaichkitidze.github.io/GreenWave-Survey/`
* **Google Sheets Responses Dataset:** `https://docs.google.com/spreadsheets/d/16VXp8tz-vLE8jSMmvCwED8fzeZlSFddZdwrrR_Zk8Qg/edit?usp=sharing`
* **Main Application Repository (GreenWave AI):** `https://github.com/zazaichkitidze/music-discovery-ai`
* **Main Live Web App:** `https://zazaichkitidze.github.io/music-discovery-ai/`

---

## System Architecture & Data Flow

აპლიკაცია აერთიანებს მსუბუქ ფრონტენდ ინტერფეისს (`index.html`) და Google Sheets-ზე დაფუძნებულ მონაცემთა შეგროვების სისტემას:

1. **Frontend Survey Interface (`index.html`):**
   * მომხმარებელს სთავაზობს ინტერაქტიულ კითხვარს განწყობის, მუსიკის აღმოჩენის ჩვევებისა და GreenWave AI-ის ფუნქციონალის შეფასების შესახებ.
   * უზრუნველყოფს ველების ვალიდაციასა და პასუხების გაგზავნას გვერდის გადატვირთვის გარეშე.
2. **Data Collection & Storage (Google Sheets):**
   * გამოკითხვის შევსების შემდეგ თითოეული რესპონდენტის პასუხი ავტომატურად იწერება და ინახება დაკავშირებულ Google Sheets ცხრილში შემდგომი სტატისტიკური ანალიზისთვის.

---

## Repository Contents

* `index.html` — გამოკითხვის სრული ფრონტენდ ვებაპლიკაცია (UI, ვალიდაცია და მონაცემთა გაგზავნის ლოგიკა)
* `README.md` — პროექტის დოკუმენტაცია და რესურსების ბმულები
