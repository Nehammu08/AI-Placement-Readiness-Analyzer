# AI Placement Readiness Analyzer

Task AI-RP-008 | Data Alcott Systems | Free Online AI & Data Science Internship
Name: Samudrala Neha
Student Code: DAS014297
Task Link: Task AI-RP-008 - AI Placement Readiness Analyzer
Platform: https://www.freeinternships.in (Data Alcott Systems)

## About the project
This project checks how ready a student is for placements. It uses student details like CGPA,
attendance, internships, projects, certifications, communication, aptitude and coding level.

It makes:
- readiness score out of 10 and a category (Low, Average, Good, Excellent)
- placement chance using a Random Forest model
- suggestions to improve weak areas
- readiness for service, product and analytics companies
- batch summary of all students
- charts

The data is fake (synthetic) because no database is needed.

## Features
- Student data generation (300 students)
- Multi-dimensional assessment (academics, experience, skills, soft skills)
- Readiness score calculation with weights
- ML based placement prediction (Random Forest)
- Skill gap analysis and suggestions
- Company-specific readiness
- Batch analysis
- Charts (score distribution, category count, important features)

## How to run
1. Install Python 3 (or use Google Colab, the libraries are already there)
2. Install the libraries (not needed in Colab):

pip install pandas numpy scikit-learn matplotlib

3. Keep placement_analyzer.py in a folder and run this command in the terminal:

python placement_analyzer.py

In Google Colab: upload placement_analyzer.py, then run `!python placement_analyzer.py` in a cell.

The output is printed on screen. It is also saved in output_report.json and placement_chart.png.

## Using another student
Open placement_analyzer.py, go to the bottom and change `student_id = "S001"` to any
ID from S001 to S300. Then run again.

## Files
- placement_analyzer.py - main code
- output_report.json - sample output
- placement_chart.png - charts
- REPORT.md - project report
- README.md - this file
