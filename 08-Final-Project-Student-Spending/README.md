# 08 · Final Project: Student Spending Habits (Team 9)

📄 **[Project proposal (PDF)](Final_Project_Proposal.pdf)**

**Dataset:** [Student Spending Habits](https://www.kaggle.com/datasets/sumanthnimmagadda/student-spending-dataset): 1,000 students, with income, financial aid, 9 expense categories, demographics and payment method

## The problem

For many college students, university is the first time they manage their own money, and overspending can turn into habits that last past graduation. We used three kinds of AI to help:

1. **Predict** which students are at risk of overspending (supervised ML)
2. **Group** students into spending profiles so advice can be tailored (unsupervised ML)
3. **Generate** clear, personal study and budgeting help with language models (generative AI)

## Team and notebooks

| Notebook | Part | Led by |
|----------|------|--------|
| [1_supervised_overspending_prediction.ipynb](1_supervised_overspending_prediction.ipynb) | Supervised ML: logistic regression | **Diego Menendez** (Data Scientist / Project Leader) |
| [2_unsupervised_kmeans_clustering.ipynb](2_unsupervised_kmeans_clustering.ipynb) | Unsupervised ML: K-Means | (Aryan) Shadman Zuhayr Zaman (ML Engineer) |
| [3_genai_qwen_study_assistant.ipynb](3_genai_qwen_study_assistant.ipynb) | Generative AI: Qwen2.5-1.5B-Instruct + Gradio | Araf Khan (Prompt Engineer) |
| [4_genai_smollm_study_assistant.ipynb](4_genai_smollm_study_assistant.ipynb) | Generative AI: SmolLM2-1.7B-Instruct + Gradio | Aidan Rice (Generative AI Engineer) |

## My part: predicting overspending

The dataset had no overspending column, so I created one: a student is an **overspender** if monthly living expenses (excluding tuition) are higher than monthly income plus financial aid. That labeled 705 of 1,000 students as overspenders.

- **Features:** age, gender, year in school, major, income, financial aid, housing, food, transportation, payment method. Categorical features were one-hot encoded and numeric ones standardized.
- **Model:** logistic regression with a stratified 80/20 split (800 training, 200 testing)

| Metric | Result |
|--------|-------:|
| Test accuracy | **92%** |
| Training accuracy | 94.3% |
| Overspender precision | 0.96 |
| Overspender recall | 0.93 |

Housing was by far the strongest driver of overspending risk, followed by food and transportation. The model also correctly classified five new example students, giving each a probability of overspending.

## Team results

- **Clustering:** silhouette scores were low (about 0.08 across k = 2 to 6). Students' spending patterns overlap heavily rather than forming sharp groups. The best split (k = 2) separated students mainly by food spending.
- **Generative AI:** both study assistants summarize lecture notes, explain concepts, and generate quizzes and flashcards in a Gradio web app. We then refined the prompts to keep answers grounded in the notes and better organized.
