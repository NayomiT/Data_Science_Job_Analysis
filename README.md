📊 Data Science Job Market Analysis using Python & Power BI

## 🔍 Project Overview  
This project aims to analyze the data science job market using a real-world job postings dataset. It focuses on data cleaning, feature engineering, and creating an interactive Power BI dashboard to uncover key insights about job roles, salary trends, and company profiles.

---

## ✅ Problem Statement  
The data science job landscape can be overwhelming, with unstructured listings, inconsistent data formats, and missing information. This project addresses the challenge by cleaning a messy dataset and delivering visual insights that help job seekers, recruiters, and analysts understand trends in data science hiring.

---

💾 Dataset  
**Source**: [Glassdoor Data Science Job Listings – Kaggle](https://www.kaggle.com/datasets/rrkcoder/glassdoor-data-science-job-listings]  
**Size**: 1500 rows of Data Science Jobs from USA × 10+ columns  
**Main Features**:  
- Job Title, Company Name, Location
- Salary Estimate, Company Rating, Year Founded
- Industry, Revenue, Competitor Info, and more
- Enables analysis of role categorization, salary trends, top hiring companies, and geographic distribution

🧹 Data Cleaning & Feature Engineering  
Performed extensive preprocessing using Python (pandas, numpy):  
- Removed placeholder values like `-1`, `Unknown`, `N/A`  
- Imputed missing values (median for numeric, mode/custom for categorical)  
- Grouped job titles (e.g., Data Scientist, ML Engineer, Analyst, etc.)  
- Parsed salary ranges into `Min Salary`, `Max Salary`, `Avg Salary`  
- Split locations into `Job City` and `Job State`  
- Simplified `Competitors` to number of competitors  
- Capped outliers using the IQR method and visualized distributions  

🛠️ Tools & Technologies  
- **Python (Google Colab)**: Data cleaning & transformation  
- **Libraries**: pandas, numpy, seaborn, matplotlib  
- **Power BI**: Visualization & dashboard creation  

📊 Power BI Dashboard Structure  

### 📄 Page 1: Data Science Job Market Overview  
**Cards**:  
- Total Jobs  
- Average Rating  
- Top Paying State  
- Average Salary  
- Unique Companies  

**KPIs / Visuals**:  
- Job distribution by role  
- Top 10 companies by average salary  
- Jobs by state and industry  

### 📄 Page 2: Salary & Company Insights  
**Cards**:  
- Top Paying Industry Salary  
- Top Paying State Salary  
- Top Paying State Name  
- Salary Range  

**KPIs / Visuals**:  
- Average salary by industry  
- Average salary by job title  
- Salary vs Rating: Ownership Breakdown  

🧭 Dashboard Navigation  
Both pages can switch between **Graphical View** and **Statistical View** using a toggle (buttons linked with bookmarks in Power BI).

📁 Folder Structure 
DS-Job-Market-Analysis/
│
├── Data_Cleaning_DS_Jobs.ipynb # Data cleaning notebook
├── Uncleaned_DS_jobs.csv # Raw dataset
├── Cleaned_DS_jobs.csv # Cleaned dataset
├── DS_Job_Market_Analysis.pbix # Power BI Dashboard file
├── README.md # This file

🚀 How to Run  
1. Clone the repo or download the files  
2. Open `Data_Cleaning_DS_Jobs.ipynb` in Google Colab or Jupyter  
3. Run through the notebook to clean the dataset  
4. Open `DS_Job_Market_Analysis.pbix` in Power BI Desktop  
5. Refresh data if needed and explore the dashboard  

📌 Future Work  
🚀 Deploy the Power BI report to Power BI Service   
🔍 Integrate live job feed via API and automate updates  
📈 Use NLP to analyze job descriptions for skill trends  

👩‍💻 Author  
**Nayomi Thilakarathna**  
Aspiring Data Analyst with a passion for storytelling through data.  

🌟 If you found this project helpful, please consider giving it a ⭐ on GitHub! 
