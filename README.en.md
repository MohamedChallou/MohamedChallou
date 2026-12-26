# Hi, I'm Mohamed Challou

[Deutsch](https://github.com/MohamedChallou/MohamedChallou/blob/main/README.md) | **English**

I am a master's student in AI & Data Science at Heinrich Heine University Düsseldorf, where I also completed my bachelor's degree in computer science. For my bachelor's thesis at OTTO FUCHS, I designed GenAI agents and built prototypes of them.

**I am looking for** a working student, junior or trainee position in the Düsseldorf area, either in machine learning and data science or in software development with a focus on backend or full stack.

Contact: [LinkedIn](https://www.linkedin.com/in/mohamed-challou)

## Projects

### [How much data does a sentiment model need?](https://github.com/MohamedChallou/imdb-sentiment-data-efficiency)

A comparison of logistic regression, a feedforward network and an LSTM with attention on 50,000 IMDB movie reviews, with seven training set sizes and five repetitions per model.

- **Result:** With up to half of the training data, the simple feedforward network beats the LSTM. Only with all the data does the LSTM win, with 89.99 % against 88.63 % accuracy, but each epoch takes about 95 times as long.
- **Technology:** Python, PyTorch, scikit-learn, GitHub Actions
- **Background:** course project, extended after the course with Claude Code into a reproducible Python package with tests

<a href="https://github.com/MohamedChallou/imdb-sentiment-data-efficiency"><img src="https://raw.githubusercontent.com/MohamedChallou/imdb-sentiment-data-efficiency/main/results/learning_curves.png" alt="Learning curves of the three models" width="560"></a>

### [Machine learning from scratch](https://github.com/MohamedChallou/ml-from-scratch)

Random forest, support vector machine, kernel logistic regression and neural networks, implemented with NumPy only and tested against scikit-learn and numerical gradients.

- **Result:** On handwritten digits, the random forest is level with scikit-learn at 96.97 % against 96.89 %. On radar data, an RBF kernel lifts the accuracy of logistic regression from 87.3 % to 95.2 %.
- **Technology:** Python, NumPy, pytest, GitHub Actions; scikit-learn only for data and reference results
- **Background:** based on exercises from my master's programme, rewritten and extended with Claude Code as a Python package with tests and experiments

### [Wine quality: finding the rare classes](https://github.com/MohamedChallou/wine-quality-imbalanced)

A softmax regression with NumPy that aims to find the few particularly bad and particularly good wines among 4,898 white wines.

- **Result:** An adjusted threshold raises macro F1 on the test data from 0.34 to 0.49, while accuracy drops from 92.7 % to 89.2 %.
- **Technology:** Python, NumPy, pandas, Matplotlib, Jupyter
- **Background:** my solution to an exercise from my master's programme, prepared for GitHub with Claude Code

### [ThesisMatch](https://github.com/MohamedChallou/Thesis_Match)

A web application that matches students with suitable thesis topics and supervisors based on their courses and interests. Team project, winter semester 2025/26.

- **My contribution:** database access, separation of domain and persistence (onion architecture), application services, the ArchUnit test and first versions of several HTML pages with Thymeleaf
- **Technology:** Java 21, Spring Boot, Spring Data JDBC, PostgreSQL, Flyway, Thymeleaf, Docker Compose, GitHub Actions
- **Background:** developed test-driven in a team, revised after the course with Claude Code

## Skills

| Area | Technologies |
|---|---|
| Programming | Python, Java, SQL, C |
| Machine learning and data science | PyTorch, scikit-learn, pandas, NumPy, PySpark |
| Generative AI | Microsoft Fabric, Azure AI Foundry, Copilot Studio, Databricks |
| Backend | Spring Boot, Spring Data JDBC, PostgreSQL, Flyway, Thymeleaf |
| Tools | Git, Docker, JUnit, ArchUnit, Claude Code |

## Award and certificate

- Deloitte Foundation scholarship (2025)
- SAP Certified – Joule Studio Developer (2026)
