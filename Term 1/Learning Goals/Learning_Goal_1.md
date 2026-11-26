# Learning Goal 1

**Title:**
Explain a machine learning model myself

*Draft written on 26 Nov 2026 with help from an AI assistant (Claude). I changed it to fit my own situation. It is not valid until my supervisor approves it.*

---

## 1. What will you achieve?

By Friday 8 January 2027 I train a simple classifier (logistic regression and a random forest, in scikit-learn) on a dataset from our group project and explain every step in a notebook, in my own words. The notebook shows the train and test split, how I measured the models, a confusion matrix, and ten wrong predictions that I explain one by one.

**I will be finished when:**
A classmate who did not see my work can read my notebook and say what each step does, and I can answer five questions about it in a meeting with my supervisor without looking at my notes.

---

## 2. Why do you want to achieve it?

My starting point is not good. In Hackathon 5 I got a zero, because I could not explain my setup and the work looked AI generated. In the redo I got the code to run, but a lot of the thinking was done with help. I want to be able to sit in front of a model and explain what it does and where it fails, because that is what the group project rubric asks for under Explainability, and it is what I will need in any AI job.

---

## 3. How will you achieve it?

1. Choose the dataset with my group and my supervisor. Write down what each column means and what the model has to predict.
2. Read the scikit-learn pages on train and test split, cross-validation and the confusion matrix. Write five sentences in my own words about each.
3. Build the notebook step by step. Under every code cell I write what it does and why, before I run it. I only use AI to ask a question, and I note it in my log.
4. Look at the wrong predictions, pick ten, and write a short reason for each (for example missing data or a case the model never saw).
5. Explain the notebook to a classmate. Write down every question I could not answer and fix those parts.
6. Answer five questions from my supervisor without notes.

---

## 4. Who or what do you need?

**People:**
My supervisor, for approval of the dataset and for the five-question meeting. One classmate outside my group, to read the notebook and ask questions.

**Tools & software:**
Python, pandas, scikit-learn, Jupyter or Google Colab.

**Data & resources:**
The dataset of our group project. If the project has no suitable data in time, I use the UCI "Default of Credit Card Clients" dataset (30,000 clients, CC BY 4.0), which I already know from Hackathon 5.

**Possible obstacles, and what I will do about them:**
- Our project might not have data in time. I then switch to the credit card dataset, with my supervisor's permission.
- I might understand the code but not the maths. I will ask my supervisor which level of explanation is enough.
- The Christmas break stops the work for two weeks. I plan the hard part (the notebook) before the break.

---

## 5. Timeline

**Start date:** Monday 30 November 2026 (after approval)

**Target completion date:** Friday 15 January 2027 (report due Monday 18 January)

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Dataset chosen and approved, column meanings written down | 11 Dec 2026 |
| 2 | Notebook with two models and my own explanation under every cell | 18 Dec 2026 |
| 3 | Confusion matrix and ten wrong predictions explained | 8 Jan 2027 |
| 4 | Explained to a classmate, five supervisor questions answered, gaps fixed | 15 Jan 2027 |

### Gantt chart

```mermaid
gantt
    title Learning Goal 1 - Explain a model myself
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Prepare
    Choose dataset, write column meanings   :a1, 2026-11-30, 12d
    Read scikit-learn pages, write notes    :a2, 2026-12-07, 7d

    section Build
    Notebook with two models, own text      :b1, 2026-12-14, 5d
    Confusion matrix and 10 wrong cases     :b2, 2027-01-04, 5d

    section Check
    Explain to classmate and supervisor     :c1, 2027-01-11, 4d
    Fix gaps, write report part             :c2, 2027-01-14, 4d
    Report due                              :milestone, m1, 2027-01-18, 0d
```

---

## 6. Progress log

| Date | What I did | Where I am now |
|---|---|---|
| 2026-11-26 | Read the Term 2 rules and wrote this plan draft with help from an AI assistant | Plan is ready to discuss with my supervisor |
