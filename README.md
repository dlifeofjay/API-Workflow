# YouTube Channel Performance Analysis with LLM Categorization

## 📌 Overview
This project involves mining and analyzing data from the **3Blue1Brown** YouTube channel using the **YouTube Data API v3**. It fetches critical analytics, including views, likes, and comment counts, across the channel's history. Furthermore, it leverages local Large Language Models (LLMs) via **Ollama (`qwen3:8b`)** to automatically analyze the video titles and categorize the content into three distinct groups: `Maths`, `AI/ML`, or `Others`. This classification enables a deeper dive into audience engagement trends based on the specific educational topics covered.

## 🚀 Key Features
- **API Data Extraction:** Automated fetching of YouTube video metrics using the official YouTube API via Python's `requests` library.
- **Data Transformation & Cleaning:** Pre-processing, data type casting, and sorting temporal structures robustly with `pandas`.
- **LLM-Powered Categorization:** Integrates a locally-run AI model (Ollama) to perform text summarization and categorization natively onto the pandas DataFrame.
- **Exploratory Data Analysis (EDA):** Statistical aggregations and grouping techniques to understand viewership dynamics.
- **Data Visualization:** Line charts and bar graphs highlighting temporal performance and category dominance with `matplotlib` and `seaborn`.

## 🛠️ Technologies Used
- **Python (Jupyter Notebook)**
- **YouTube Data API v3**
- **Pandas** (Data Transformation)
- **Matplotlib & Seaborn** (Visualizations)
- **Ollama** (Local LLM framework for auto-categorization via NLP)

## 📂 Repository Contents
- **`API usage.ipynb`**: The main Jupyter Notebook containing the full workflow, from extraction and API fetching to NLP label prediction and visualization.
- **`Course TYpe Count.png`**: Bar chart showing the volume of videos under each categorized subject.
- **`View_course.png`**: Comparison chart showcasing average views per course category.
- **`Comment_count.png`**: Visualization of audience engagement/comments across the different content categories.
- **`like_count.png`**: Analysis of the likes distribution across course types.
- **`counts_bar.png`**: Additional visualizations portraying frequency distributions.

## 📊 Methodology & Workflow
1. **Extraction:** A script repeatedly queries the YouTube API for the 3Blue1Brown channel (ID: `UCYO_jab_esuFRV4b17AJtAw`) to extract video statistics.
2. **Preprocessing:** Useless or redundant attributes metrics are pruned, and values are type-casted to numerical/datetime endpoints. 
3. **LLM Categorization Agent:** For each video title, a prompt is sent to `Ollama`, asking the `qwen3:8b` model to decide if the video belongs to Artificial Intelligence (`AI/ML`), Mathematics (`Maths`), or `Others`.
4. **Regular Expressions:** Labels outputted by the LLM are standardized and cleaned via RegEx to ensure group consistency.
5. **Visualization:** Time-series and categorical performance charts are plotted and saved as `.png` image files.

## 💡 Key Findings
Based on the LLM's categorical analysis of 3Blue1Brown's content:
- There is a noticeable difference in viewer interaction depending on the topic of the video.
- **Conclusion**: The temporal metrics and data visualizations distinctly show that 3Blue1Brown's audience has a stronger preference for, and engagement with, **AI/ML videos** compared to **Maths** content.

---
_**Note:** To run the `API usage.ipynb` notebook successfully in a local environment, valid YouTube API credentials are required, and Ollama must be installed and running locally with the `qwen3:8b` model downloaded._
