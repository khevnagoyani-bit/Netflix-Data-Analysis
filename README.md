<p align="center"><img src="banner.svg" alt="Netflix data cleaning: 8,807 titles, 6,131 movies, 2,676 TV shows, 1,008 from India" width="100%"></p>

<p align="center">
<a href="https://www.microsoft.com/en-us/microsoft-365/excel"><img src="https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge" alt="Microsoft Excel"></a>
<a href="Week1_Netflix_Data_Cleaning.xlsx"><img src="https://img.shields.io/badge/Data%20Cleaning-E50914?style=for-the-badge" alt="Data Cleaning"></a>
<a href="https://www.kaggle.com/datasets/shivamb/netflix-shows"><img src="https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge" alt="Dataset-Kaggle"></a>
</p>

## 🎬 About the Project
I took the raw [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) data, cleaned it in Excel and answered five questions.

| Version | Rows | Columns |
|:--|:--:|:--:|
| Raw data | 8,807 | 12 |
| Cleaned data | 8,807 | 16 |

## 🧹 Cleaning Steps
- ✂️ Removed extra spaces from text columns
- 🔁 Moved movie lengths typed in the rating column to duration
- 🕳️ Filled blank director, cast and country with "Not Available", and blank rating with "NR"
- 🌍 Updated old country names and removed stray commas
- 📅 Converted text dates and years to real dates and numbers
- ➕ Added `added_year`, `main_country`, `duration_value` and `duration_unit`

## 💡 Key Insights
| ❓ Question | ✅ Answer |
|:--|:--|
| 🎥 Movies or TV shows? | **Movies**, about 70% |
| 🌎 Top 5 countries? | United States (3,211), India (1,008), United Kingdom (628), Canada (271), Japan (259) |
| 📅 Busiest year for new titles? | **2019** with 2,016 titles |
| 🔞 Common age ratings? | TV-MA (3,207), TV-14 (2,160), TV-PG (863), R (799), PG-13 (490) |
| ⏱️ Average movie length? | About **100 minutes** |

*Countries are counted by the first country listed. Data ends on 25 September 2021.*

## 📂 Project Files
| File | What is inside |
|:--|:--|
| 📗 [Week1_Netflix_Data_Cleaning.xlsx](Week1_Netflix_Data_Cleaning.xlsx) | Raw data, cleaned data, change log, answers |
| 📘 [Week1_Netflix_Data_Cleaning_Report.docx](Week1_Netflix_Data_Cleaning_Report.docx) | Project report |

---
<p align="center"><b>Made by Khevna Ashvinbhai Goyani</b><br>
<a href="https://github.com/khevnagoyani-bit">GitHub</a> • <a href="https://www.linkedin.com/in/khevnagoyani">LinkedIn</a></p>
