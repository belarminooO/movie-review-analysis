<a id="readme-top"></a>

<!-- PROJECT HEADER -->
<div align="center">
  <h3 align="center">Movie Review Analysis</h3>

  <p align="center">
    Predicts IMDb scores and explores 50,000 reviews with text mining
    <br />
    <a href="#about-the-project"><strong>Explore the Documentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/belarminooO/movie-review-analysis/issues">Report Bug</a>
    ·
    <a href="https://github.com/belarminooO/movie-review-analysis/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#features--key-highlights">Features & Key Highlights</a></li>
      </ul>
    </li>
    <li><a href="#methodology">Methodology</a></li>
    <li><a href="#lessons-learned">Lessons Learned</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation--running-locally">Installation & Running Locally</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

<!-- ABOUT THE PROJECT -->
## About The Project

<div align="center">
  <img src="preview/regression-weights.png" alt="Weights of the linear model for each word and bigram" width="560">
  <br>
  <em>Weights of the linear model for each word and bigram</em>
</div>

This repository contains **Movie Review Analysis**, an academic project developed from scratch in **2025** for the *Machine Learning (Aprendizagem Automática)* course at **[ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)**, in collaboration with **Miguel Ferreira**.

The primary goal of this project is to turn text into useful features and compare three approaches: classification, regression and clustering.

> [!NOTE]
> The notebook is written in Portuguese.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Built With

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-154F5B?style=for-the-badge)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Features & Key Highlights

**Text Preparation:** cleaning, stemming and vocabulary filtering reduce the dictionary from 101,895 to 28,962 terms.

**Score Classification:** the reviews have eight possible scores, from 1 to 4 and from 7 to 10.

**Score Regression:** a linear model uses the order of the scores.

**Topic Discovery:** K-Means groups the reviews without using the scores.

| Approach | Test result |
| --- | --- |
| Logistic Regression, L2 | 43.7% accuracy |
| Logistic Regression, L1 | 33.8% accuracy |
| Linear Regression | R² 0.548, MSE 5.47 |
| Linear Regression, rounded | 24.6% accuracy |

<div align="center">
  <img src="preview/kmeans-inertia.png" alt="K-Means inertia for different numbers of clusters" width="520">
  <br>
  <em>K-Means inertia for different numbers of clusters</em>
</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- METHODOLOGY -->
## Methodology

```mermaid
flowchart LR
    R[50,000 reviews] --> C[Clean text] --> S[Snowball stemmer]
    S --> T[TF-IDF with words and bigrams]
    T --> L[Logistic Regression]
    T --> G[Linear Regression]
    T --> K[K-Means]
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- LESSONS LEARNED -->
## Lessons Learned

* **Eight classes are hard:** neighbouring scores use almost the same words. Random guessing would give about 12%.
* **Overfitting is visible:** the L2 model reaches 77.1% on the training set and 43.7% on the test set.
* **Choose the metric first:** regression has a lower exact accuracy, but measures how far each prediction is from the real score.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* Python 3.10 or later
* Jupyter Notebook

### Installation & Running Locally

1. Clone the repository
   ```bash
   git clone https://github.com/belarminooO/movie-review-analysis.git
   cd movie-review-analysis
   ```
2. Install the packages
   ```bash
   pip install notebook numpy matplotlib scikit-learn nltk
   ```
3. Open the notebook
   ```bash
   jupyter notebook TP2.ipynb
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- USAGE -->
## Usage

Run all the cells of `TP2.ipynb`. The dataset is in `imdbFull.p`. A full run takes a few minutes.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- CONTACT -->
## Contact

Belarmino Sacate - [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/) - [GitHub Profile](https://github.com/belarminooO)

Project Link: [https://github.com/belarminooO/movie-review-analysis](https://github.com/belarminooO/movie-review-analysis)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)
* Professor G. Marques
* [scikit-learn](https://scikit-learn.org/)
* [NLTK](https://www.nltk.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
