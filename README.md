#  Resume Matcher: Your Personal ATS Coach

Stop guessing! This web tool helps you quickly check how well your resume matches a job description (JD) before you submit it.

It uses smart language analysis (called **NLP**) to give you a simple percentage score and—more importantly—tells you exactly which key words you should add to boost your compatibility with automated Applicant Tracking Systems (ATS).

##  Why Use This Tool?

In modern hiring, your resume is often scanned by an **ATS** robot before a human ever sees it. This tool helps you:

* **Get an ATS Compatibility Score:** See your chances of passing the initial screening based on keyword overlap.
* **Optimize Your Resume:** Receive a list of the most important missing keywords to integrate into your bullet points.
* **Save Time:** Quickly iterate on your resume for multiple job applications without manual keyword hunting.

##  How to Get Your Score

1.  **Input:** Paste the full text of the **Job Description** into the left box.
2.  **Input:** Paste the full text of your **Resume** into the right box. You can also upload **.txt** or **.pdf** files.
3.  **Analyze:** Click the **"Analyze & Get Match Score"** button.
4.  **Review:** Get your overall score and a list of crucial **Missing Keywords**.

##  The Magic Behind the Score (NLP Explained)

The system calculates the match using a classic technique called **TF-IDF (Term Frequency-Inverse Document Frequency)** combined with **Cosine Similarity**. It sounds complex, but here's the friendly breakdown:

### 1. The Importance Filter (TF-IDF)

The tool figures out which words are truly important in the Job Description, ignoring common words like "the," "a," or "responsibilities."

* **TF (Term Frequency):** How often a word appears in the JD. More frequent = more important.
* **IDF (Inverse Document Frequency):** How rare the word is in general language. Rare, specific words (like **"Kubernetes"** or **"GCP"**) get a *much higher* importance score than generic words (like "team" or "project").

### 2. The Angle Check (Cosine Similarity)

The tool treats the JD's most important words and your Resume's most important words as two separate lists (or **"vectors"**).

It then measures the **angle** between these two lists. 

* **Small Angle (High Score):** If your Resume vector points in the same direction as the JD vector (meaning you used all the important words), the angle is small, and you get a **High Score (e.g., 85%)**.
* **Large Angle (Low Score):** If your Resume vector points far away (meaning you missed many key words), the angle is large, and you get a **Low Score (e.g., 40%)**.

##  Project Setup

This is a simple, browser-based app. You don't need a server to run it!

### Requirements

* A modern web browser (Chrome, Firefox, Edge, etc.)
* Git installed on your machine (for cloning).

### Getting Started

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/username/nlp-resume-matcher.git](https://github.com/username/nlp-resume-matcher.git)
    cd nlp-resume-matcher
    ```
2.  **Launch:** Open the `index.html` file directly in your web browser.

##  Built With

* **HTML & Vanilla JavaScript:** For the core functionality and NLP logic.
* **Tailwind CSS:** For fast, clean, and mobile-friendly styling.
* **PDF.js:** (Client-Side) Used to convert PDF uploads into usable text.
