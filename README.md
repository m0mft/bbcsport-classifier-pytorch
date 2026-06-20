# BBCSport Text Classification using LSTM and GRU
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)

<div dir="rtl" style="text-align: right; direction: rtl;">

## 🇮🇷 درباره پروژه (Persian / Farsi)
این مخزن شامل یک پروژه کامل برای دسته‌بندی متن (Text Classification) با استفاده از شبکه‌های عصبی عمیق (LSTM و GRU) در فریم‌ورک PyTorch می‌باشد. هدف این پروژه دسته‌بندی مقالات و اخبار ورزشی پایگاه داده `BBCSport` به ۵ دسته مختلف (دو و میدانی، کریکت، فوتبال، راگبی و تنیس) است. 

این پروژه در قالب یک ژوپیتر نوت‌بوک (`.ipynb`) کاملاً مستند و استاندارد طراحی شده است تا تمام مراحل از اکتشاف داده‌ها (Data Exploration) تا پیش‌پردازش متن (NLP Preprocessing) و مقایسه عملکرد شبکه‌ها را نمایش دهد. این مخزن به دلیل معماری مرتب و تحلیل‌های دقیق برای رزومه‌های علم داده (Data Science) و یادگیری ماشین بسیار مناسب است.

### ویژگی‌های کلیدی:
- **تحلیل و اکتشاف داده‌ها**: رسم توزیع فراوانی دسته‌ها و تحلیل طول کلمات برای یافتن طول بهینه ورودی مدل (Sequence Length).
- **پیش‌پردازش زبان طبیعی (NLP)**: شامل حذف علائم نگارشی، توکن‌سازی، ساخت فرهنگ لغات (Vocabulary) و انجام Padding/Truncation.
- **مقایسه شبکه‌های بازگشتی**: پیاده‌سازی و آموزش دو معماری LSTM و GRU، و مقایسه آن‌ها از نظر زمان آموزش، پیچیدگی (تعداد پارامترها) و دقت آزمون.
- **تحلیل طول ورودی**: اجرای مدل روی ورودی‌هایی با طول متفاوت (کوتاه، متوسط، بلند) برای بررسی تاثیر طول دنباله بر کارایی مدل.

### نحوه اجرا
۱. این مخزن را Clone کنید:
`git clone https://github.com/your-username/bbcsport-text-classification.git`

۲. کتابخانه‌های مورد نیاز را نصب کنید:
`pip install -r requirements.txt`

۳. مجموعه داده BBCSport را از [اینجا](https://github.com/derekgreene/bbc-datasets) دانلود کرده و در پوشه `data/raw/` استخراج کنید.

۴. نوت‌بوک‌های موجود در پوشه `notebooks/` را اجرا کنید.
</div>

---

## 🇬🇧 About the Project (English)
This repository contains a complete text classification pipeline using Deep Learning (LSTM and GRU) built with PyTorch. The goal of this project is to accurately classify sports news articles from the `BBCSport` dataset into 5 distinct categories (athletics, cricket, football, rugby, tennis).

The project is structured as a fully documented Jupyter Notebook (`.ipynb`) containing everything from initial Data Exploration to NLP Preprocessing, model design, and comparative analysis. Its clean architecture and rigorous analysis make it an excellent portfolio piece for Data Science and Machine Learning roles.

### Key Features:
- **Data Exploration & Analysis**: Visualizing category distributions and word count frequencies to determine optimal sequence lengths.
- **Robust NLP Preprocessing**: Includes punctuation removal, tokenization, vocabulary building, padding, and truncation.
- **RNN Architecture Comparison**: Implementation, training, and benchmarking of LSTM vs. GRU networks, analyzing their training time, computational complexity (parameter counts), and test accuracy.
- **Input Size Analysis**: Testing the GRU model across short, medium, and long sequence lengths to evaluate the impact of input dimensions on efficiency and accuracy.

### Getting Started
1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/bbcsport-text-classification.git
   cd bbcsport-text-classification
   ```
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
3. **Download the Dataset**:
   Download the BBCSport dataset from [derekgreene/bbc-datasets](https://github.com/derekgreene/bbc-datasets). Extract the raw text files and place them into the `data/raw/bbcsport/` directory.
4. **Run the Notebook**:
   You can explore the code and execute the cells inside the `notebooks/bbcsport_assignment.ipynb` file. The `final_bbcsport_assignment.ipynb` file already contains pre-executed cells and plotted metrics for immediate review.

### Results Highlights
- The **GRU Model** proved to be computationally lighter with fewer parameters than the LSTM model, converging faster without sacrificing classification accuracy.
- **Input Length Impact**: An optimal sequence length of ~300 tokens effectively captures the context of the articles, whereas excessively long sequences resulted in higher computational overhead without proportional gains in accuracy.

---
*Created for demonstrating expertise in Natural Language Processing, Deep Learning, and end-to-end Machine Learning pipelines.*
