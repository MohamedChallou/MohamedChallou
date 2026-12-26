# Hallo, ich bin Mohamed Challou

**Deutsch** | [English](https://github.com/MohamedChallou/MohamedChallou/blob/main/README.en.md)

Ich studiere im Master AI & Data Science an der Heinrich-Heine-Universität Düsseldorf und habe dort meinen Bachelor in Informatik gemacht. Bei OTTO FUCHS habe ich im Rahmen meiner Bachelorarbeit GenAI-Agenten konzipiert und als Prototypen entwickelt.

**Ich suche** eine Stelle als Werkstudent, Junior oder Trainee im Raum Düsseldorf, entweder in Machine Learning und Data Science oder in der Softwareentwicklung mit Schwerpunkt Backend oder Fullstack.

Kontakt: [LinkedIn](https://www.linkedin.com/in/mohamed-challou)

## Projekte

### [Wie viele Daten braucht ein Sentiment-Modell?](https://github.com/MohamedChallou/imdb-sentiment-data-efficiency)

Vergleich von logistischer Regression, Feedforward-Netz und LSTM mit Attention auf 50.000 IMDB-Filmkritiken, mit sieben Trainingsmengen und fünf Wiederholungen je Modell.

- **Ergebnis:** Bis zur Hälfte der Trainingsdaten liegt das einfache Feedforward-Netz vor dem LSTM. Erst mit allen Daten gewinnt das LSTM mit 89,99 % gegen 88,63 % Genauigkeit, braucht pro Epoche aber etwa 95-mal so lange.
- **Technik:** Python, PyTorch, scikit-learn, GitHub Actions
- **Entstehung:** Kursprojekt, nach Kursende mit Claude Code zu einem reproduzierbaren Python-Paket mit Tests ausgebaut

<a href="https://github.com/MohamedChallou/imdb-sentiment-data-efficiency"><img src="https://raw.githubusercontent.com/MohamedChallou/imdb-sentiment-data-efficiency/main/results/learning_curves.png" alt="Lernkurven der drei Modelle" width="560"></a>

### [Machine Learning von Grund auf](https://github.com/MohamedChallou/ml-from-scratch)

Random Forest, Support Vector Machine, logistische Regression mit Kernel und neuronale Netze, nur mit NumPy umgesetzt und gegen scikit-learn und numerische Gradienten getestet.

- **Ergebnis:** Der Random Forest liegt auf handgeschriebenen Ziffern mit 96,97 % gleichauf mit scikit-learn (96,89 %). Auf Radardaten hebt ein RBF-Kernel die Genauigkeit der logistischen Regression von 87,3 % auf 95,2 %.
- **Technik:** Python, NumPy, pytest, GitHub Actions; scikit-learn nur für Daten und Vergleichswerte
- **Entstehung:** auf Grundlage von Übungen aus dem Master mit Claude Code als Python-Paket mit Tests und Experimenten neu geschrieben und erweitert

### [Weinqualität: seltene Klassen erkennen](https://github.com/MohamedChallou/wine-quality-imbalanced)

Softmax-Regression mit NumPy, die unter 4.898 Weißweinen die wenigen besonders schlechten und besonders guten finden soll.

- **Ergebnis:** Ein angepasster Schwellenwert hebt den Makro-F1 auf den Testdaten von 0,34 auf 0,49, die Accuracy sinkt dafür von 92,7 % auf 89,2 %.
- **Technik:** Python, NumPy, pandas, Matplotlib, Jupyter
- **Entstehung:** meine Lösung einer Übung aus dem Master, mit Claude Code für GitHub aufbereitet

### [ThesisMatch](https://github.com/MohamedChallou/Thesis_Match)

Webanwendung, die Studierende anhand von Kursen und Interessen mit passenden Themen und Betreuenden für die Abschlussarbeit zusammenbringt. Teamprojekt im Wintersemester 2025/26.

- **Mein Anteil:** Datenbankanbindung, Trennung von Domäne und Persistenz (Onion-Architektur), Application Services, ArchUnit-Test und erste Fassungen mehrerer HTML-Seiten mit Thymeleaf
- **Technik:** Java 21, Spring Boot, Spring Data JDBC, PostgreSQL, Flyway, Thymeleaf, Docker Compose, GitHub Actions
- **Entstehung:** im Team testgetrieben entwickelt, nach Kursende mit Claude Code überarbeitet

## Kenntnisse

| Bereich | Technologien |
|---|---|
| Programmierung | Python, Java, SQL, C |
| Machine Learning und Data Science | PyTorch, scikit-learn, pandas, NumPy, PySpark |
| Generative KI | Microsoft Fabric, Azure AI Foundry, Copilot Studio, Databricks |
| Backend | Spring Boot, Spring Data JDBC, PostgreSQL, Flyway, Thymeleaf |
| Werkzeuge | Git, Docker, JUnit, ArchUnit, Claude Code |

## Auszeichnung und Zertifikat

- Stipendium der Deloitte-Stiftung (2025)
- SAP Certified – Joule Studio Developer (2026)
