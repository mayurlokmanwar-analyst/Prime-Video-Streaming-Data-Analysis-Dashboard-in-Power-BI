# 🎬 Amazon Prime Video: Content & Streaming Intelligence Dashboard

Welcome to the **Amazon Prime Video Analysis** repository! This project features a comprehensive Power BI dashboard analyzing a library of over **9,600 titles** to uncover content distribution trends, genre dominance, and global release patterns.

[📊 View Project Repository](https://github.com/mayurlokmanwar-analyst/Prime-Video-Streaming-Data-Analysis-Dashboard-in-Power-BI)

---

## 🚀 Overview
This project provides a visual narrative of how Amazon Prime Video’s catalog has evolved since the 1920s. By processing vast datasets, the dashboard identifies the balance between standalone movies and episodic TV shows, helping stakeholders understand platform growth and geographical production hubs.

### Key Performance Indicators (KPIs):
- **Total Titles:** **9,668** unique titles analyzed.
- **Content Mix:** Deep-dive into the ratio of **Movies vs. TV Shows**.
- **Release Timeline:** Tracking content growth from the early 1920s through **2021**.
- **Maturity Metrics:** Distribution analysis of content ratings (13+, 18+, All).

---

## 🛠️ Technical Toolbelt
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-0078D4?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Modeling](https://img.shields.io/badge/Schema-Star_Schema-blue?style=for-the-badge)

- **Data Transformation:** Used **Power Query** to clean missing ratings, standardize date formats, and handle complex multi-value genre strings.
- **Data Modeling:** Implemented a **Star Schema** with a centralized fact table and dimensional lookups for dates and categories.
- **Advanced Visuals:** Integrated **Global Mapping** and yearly trend lines to visualize the surge in content additions over the last decade.

---

## 📸 Dashboard Features
- **Content Distribution:** Donut charts visualizing the percentage split of the library.
- **Top Genres:** Bar charts identifying **Drama, Comedy, and Action** as lead categories.
- **Global Mapping:** Map visualizations highlighting primary countries of origin.
- **Detailed Search:** Tabular views with advanced filtering for specific directors and actors.

---

## 💡 Key Business Insights
* **The "Movie" Giant:** Unlike many competitors, Amazon Prime maintains a massive volume of standalone movies compared to episodic content.
* **Genre Dominance:** **Drama** and **Comedy** consistently remain the most produced and available genres on the platform.
* **Production Hubs:** While the US remains the leader, there is a significant and growing footprint of content originating from **India** and **Canada**.

---

## 📁 Project Structure
```text
Prime-Video-Analysis/
├── Data/               # Raw amazon_prime_titles.csv dataset
├── Screenshots/        # Visual previews of dashboard pages
├── Prime Video Analysis.pbix # Core Power BI Dashboard File
└── README.md           # Project Documentation
