# Project Report - AI Placement Readiness Analyzer

Name: Samudrala Neha | Student Code: DAS014297 | Task: AI-RP-008

## 1. Aim
To build a system that checks the placement readiness of students, predicts placement and gives
suggestions to improve, using Python, Pandas and Scikit-learn.

## 2. How I built it
1. **Data** - `make_data()` creates 300 fake students with CGPA, attendance, internships, projects,
   certifications, communication score, aptitude score and coding level. A fixed random seed gives the
   same data every time.
2. **Readiness score** - `calculate_score()` divides every value by its maximum so it becomes 0 to 1,
   multiplies it by its weight (CGPA 25%, internships 15%, coding 15%, others 5-10%) and multiplies the
   total by 10. The score is put in a category: Low (0-4), Average (4-6), Good (6-8), Excellent (8-10).
3. **Placed or not** - there is no real placement data, so a higher score gives a higher chance of being
   placed, with some randomness. This is the target for the model.
4. **ML model** - `train_model()` trains a Random Forest (100 trees, depth 5) on 80% of the data and tests
   it on the other 20%.
5. **Suggestions** - `get_advice()` checks each value against a limit in the `ADVICE` list (for example
   CGPA below 7 or attendance below 75) and gives advice for the weak areas.
6. **Company readiness** - `company_check()` checks the student against what a service, product and
   analytics company may need, and tells which area has a gap.
7. **Reports** - `analyse_student()` gives the full report of one student and `batch_summary()` gives the
   summary of all students. `draw_charts()` saves the charts.

## 3. Output
For 300 students the average readiness score was 6.18. Categories: Low 2, Average 133, Good 151,
Excellent 14. 42 students were at risk (score below 5).

| Measure | Value |
| --- | --- |
| Model accuracy | 76.7% |
| Accuracy if every student is guessed as placed | 65.0% |
| Correct "not placed" predictions | 14 of 21 |
| Correct "placed" predictions | 32 of 39 |

The model is better than always guessing "placed", but it still makes mistakes in both directions.
For student S001 the score was 5.61 (Average) with a placement chance of 57.2%.

## 4. Problems I faced
- **Wrong score:** the sample code multiplied CGPA (out of 10) without scaling it like the other values.
  Every student got a score above 10, so all 300 students became "Excellent" and "placed" and the model
  had only one class to learn. I fixed it by dividing every value by its maximum.
- **Syntax errors in the sample code:** it had `">` instead of `#` for comments and `< <` instead of `<`.
  I rewrote the code in a simpler way and removed them.
- **Model only learning the formula:** if "placed" is made directly from the score, the model just learns
  my score formula. So I made placement a chance that depends on the score, and compared the accuracy
  with the simple guess (65%) to see if the model really learns something.
- **Making it my own:** I added the company-specific readiness (`COMPANIES`) and kept the suggestions in an
  `ADVICE` list so new rules can be added in one line.

## 5. Limitations and future work
- The data and the placement result are fake, so the result does not tell anything about real students.
- The weights, suggestion limits and company needs are my own assumptions.
- Future: use real placement data, tune the model, add a Flask web page or a dashboard, and export
  reports as PDF.

## 6. Tools used
I used an AI assistant for guidance and help while building and debugging, as allowed in the task FAQ.
I should be able to explain how each function works and how the score and model work.

## 7. Conclusion
The project covers the core features (data processing, multi-dimensional assessment, readiness score,
ML prediction, skill gap analysis, suggestions) and the bonus features (company-specific readiness,
placement probability, batch analysis) using only Python.
