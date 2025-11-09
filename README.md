# HW11.py
# Program to calculate quiz statistics

# Step 1: create an empty list to store scores
grade = []

# Step 2: collect quiz scores using a while loop
while True:
    score = float(input("Enter quiz score (-1 to stop): "))
    if score == -1:
        break
    grade.append(score)

# Step 3: calculate statistics using a for loop
total = 0
for g in grade:
    total += g

# Step 4: display results
if len(grade) > 0:
    average = total / len(grade)
    print("\n--- Quiz Statistics ---")
    print("Total students:", len(grade))
    print("Sum of scores:", total)
    print("Average score:", round(average, 2))
else:
    print("No quiz scores entered.")
