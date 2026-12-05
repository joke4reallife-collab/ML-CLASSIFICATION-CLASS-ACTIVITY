import pandas as pd

# Load the student scores dataset
file_path = r"C:\Users\Open User\OneDrive\Desktop\python fundamentals\student_scores.csv"

df = pd.read_csv(file_path)

print("Student Dataset:")
print(df.head())

# Enter information about a new student
study_hours = 5
attendance_pct = 50
prev_score = 50

new_student = pd.DataFrame({
    "study_hours": [study_hours],
    "attendance_pct": [attendance_pct],
    "prev_score": [prev_score]
})

print("\nNew student:")
print(new_student)
