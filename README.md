# 🏋️‍♀️ Mini Fitness Tracker

## 📌 Project Idea
Mini Fitness Tracker is a **C# console application** that helps users manage their personal fitness journey.  
Users can create profiles, log workouts (Cardio, Strength, Yoga), calculate calories burned, and view weekly progress reports.

---

## ⚙️ Prerequisites
Before running this project, make sure you have:
- **.NET 8.0 SDK or higher**
- **Visual Studio** or **Visual Studio Code** installed

---

## 🚀 Installation & Run Steps
Follow these steps to run the project:

```bash
# 1️⃣ Clone the repository
git clone https://github.com/dina-bot2110/Mini-Fitness-Tracker.git

# 2️⃣ Navigate to the project folder
cd Mini-Fitness-Tracker

# 3️⃣ Run the application
dotnet run
Mini-Fitness-Tracker/
│
├─ Program.cs             // Entry point of the application
├─ User.cs                // User creation, login, profile management
├─ Exercise.cs            // Exercises & calorie calculation
├─ WorkOutPlan.cs         // Workout plan management
├─ Day.cs                 // Daily workout data
├─ ProgressTracker.cs     // Weekly progress tracking
├─ userData.txt           // Stores user profiles
├─ days.txt               // Stores daily workout summaries
└─ workout.txt            // Stores workout plans
Usage / Examples
Example 1: Create a New User
[1] Create new profile
[2] Log in
[3] Exit
Enter your choice: 1
Enter your username: dina123
Enter your name: Dina
Enter your password: ****
Please Enter Your Age : 22
Please Enter Your Height : 165
Please Enter Your Weight : 60
done
Example 2: Add a Workout
The menu:
[1] View profile
[2] Update profile
[3] Log work out plan
[4] View progress
[5] Exit
Enter your choice: 3
choose type(Cardio-Strength-Yoga): Cardio
Cardio Exercises:
1. Running (10 cal/min)
2. Cycling (8 cal/min)
Enter the number of the exercise you want to add: 1
Enter the time of the exercise: 30
Enter today's date (month/day/year): 09/26/2025
Example 3: View Progress
Calories burned and workout time for the last 7 days:
Day              Calories Burned       Workout Time
09/26/2025       300 cal               30 min
The total calories burned for last week = 300 cal
The total workout time spent for last week = 30 min

✅ Features / TODO
✅ Implemented Features

.User registration & login system
.Profile management (update password, height, weight)
.Predefined exercises by category (Cardio, Strength, Yoga)
.Automatic calorie calculation based on duration
.Daily activity logging (minutes & calories)
.Weekly progress summary (calories burned & total workout time)

🔜 Future Improvements (TODO)
.Replace text files with a database (e.g., SQLite)
.Add BMI (Body Mass Index) calculation
.Implement goal tracking (e.g., calories/week)
.Build a GUI version for better user experience
.Export reports as PDF/CSV
