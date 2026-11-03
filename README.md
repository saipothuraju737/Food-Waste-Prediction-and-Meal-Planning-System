🍛 Mess Food Planner
ML-Based Food Waste Prediction & Meal Planning System | IIIT Bhubaneswar





A machine-learning-based meal planning application designed for the Ground Floor Mess at IIIT Bhubaneswar.

🔗 Live Demo: https://food-waste-prediction-and-meal-planning-2dpd.onrender.com/ It estimates how many students are likely to attend breakfast, lunch, and dinner, then recommends how many meals the mess should prepare.

The goal is to help mess operators make better cooking decisions, reduce avoidable leftovers, and plan food quantities using factors such as the day, meal type, menu, special dishes, exams, and festivals.
Important: The included attendance and leftover dataset is synthetic sample data. Predictions and estimated savings are for demonstration and testing; actual food-waste reduction must be measured using real mess records.

📖 Table of Contents
- Live Demo
- Project Overview
- Problem Statement
- Objectives
- Key Features
- How the Application Works
- Machine Learning Approach
- Technology Stack
- Project Structure
- Dataset
- Getting Started
- Using the Application
- API Reference
- Limitations and Future Improvements
- Contributing
- Author
🌐 Live Demo
Try the deployed application here: Mess Food Planner – Live Demo
🎯 Project Overview
Mess Food Planner helps estimate meal demand before food is prepared. Instead of cooking a fixed quantity every day, the application uses historical meal records and menu-related information to predict the expected number of students.

Based on the prediction, it calculates a suggested cooking quantity with a safety margin. The application also provides model comparison, average attendance statistics, and a facility to record actual meals prepared and served.
The problem we are addressing
In a college mess, the number of students attending each meal can change depending on:
- The day of the week and type of meal
- Regular or special menu items
- Availability of non-vegetarian food and desserts
- Examination periods
- Festivals and special occasions
Preparing too much food can lead to leftovers, while preparing too little can result in a shortage. This project uses machine learning to support more informed meal planning.
🎯 Objectives
- Predict the expected number of students for each meal.
- Recommend a suitable quantity of food to prepare.
- Consider menu details, special meals, exams, and festivals.
- Compare multiple regression models using evaluation metrics.
- Display average meal attendance from the available records.
- Allow users to log actual meals prepared, served, and leftover.
- Retrain the models automatically after new actual records are added.
✨ Key Features
- Meal Demand Prediction — Predicts expected attendance for a selected date and meal.
- Cooking Quantity Recommendation — Suggests how many meals to prepare using a prediction-based safety margin.
- Menu-Aware Inputs — Uses the weekly menu and indicators for special dishes, non-vegetarian food, and desserts.
- Exam and Festival Factors — Allows users to account for examination periods and festivals.
- Model Comparison — Compares five regression algorithms using MAE, RMSE, and R².
- Automatic Best-Model Selection — Selects the model with the lowest MAE on the held-out time-based test set.
- Attendance Dashboard — Displays average attendance for breakfast, lunch, and dinner by day.
- Actual Data Logging — Records meals prepared, meals served, and leftover quantity.
- Automatic Retraining — Retrains the models after a new actual meal record is saved.
⚙️ How the Application Works
1. Select the date and meal: The user chooses a date and selects breakfast, lunch, or dinner.
2. Load menu information: The application retrieves the menu for the selected day.
3. Provide relevant factors: The user can confirm special-menu level, non-vegetarian food, dessert, exam period, and festival status.
4. Prepare model input: The Flask backend converts the selected information into the input format expected by the trained models.
5. Predict attendance: The selected model predicts the expected number of students.
6. Recommend cooking quantity: The application adds a safety margin based on the best model's RMSE and caps the recommendation at the mess capacity.
7. Show the result: The dashboard displays expected attendance, suggested meals to prepare, and an estimate of potentially avoidable extra meals compared with the current cooking quantity.
8. Log actual results: After a meal, the user can enter meals prepared and served. The application saves the record and retrains the models.
🤖 Machine Learning Approach
This is a regression problem because the system predicts a numerical value: the expected number of students attending a meal.
Input features
Feature	Description
day	Day of the week
meal	Breakfast, lunch, or dinner
special	Special-menu level
nonveg	Whether a non-vegetarian option is available
dessert	Whether dessert is available
exam	Whether the date falls during an examination period
festival	Whether the date is marked as a festival


Models used
The project compares these five regression algorithms:
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. K-Nearest Neighbors (KNN) Regressor
Preprocessing
- OneHotEncoder converts categorical features (day and meal) into numerical representations.
- StandardScaler scales numerical input features.
- A Scikit-learn Pipeline combines preprocessing and the regression model.
Training and evaluation
The records are sorted by date and split chronologically:
- First 80% of records: training data
- Most recent 20% of records: test data
This time-based split evaluates the models on later records rather than randomly mixing earlier and later dates.
Metric	Purpose
MAE	Measures the average absolute prediction error
RMSE	Gives greater weight to larger prediction errors
R² Score	Indicates how well the model explains variation in attendance


The model with the lowest MAE on the test set is selected as the best-performing model. All five models are then trained again on the complete available dataset for application use.
Cooking quantity calculation
The suggested quantity is calculated as:
suggested_quantity = min(
    capacity,
    ceil(predicted_students + 1.28 * rmse)
)
Here:
- predicted_students is the model's attendance prediction.
- rmse is the best model's test-set RMSE.
- 1.28 × RMSE is used as an approximate safety allowance.
- capacity is set to 350 meals in the current implementation.
The application also estimates potentially avoidable extra meals by comparing the current cooking quantity with the suggested quantity. This is an estimate, not a measured saving.
🛠️ Technology Stack
Category	Technologies
Programming Language	Python
Backend Framework	Flask
Machine Learning	Scikit-learn
Data Processing	Pandas, NumPy
Frontend	HTML, CSS, JavaScript
Data Storage	CSV files
Model Preprocessing	OneHotEncoder, StandardScaler, Pipeline
Model Evaluation	MAE, RMSE, R² Score


📁 Project Structure
mess_predictor/
│
├── data/
│   ├── students.csv          # Sample student information
│   └── mess_log.csv          # Meal attendance and leftover records
│
├── static/
│   ├── index.html            # Web application interface
│   ├── style.css             # Application styling
│   └── app.js                # Frontend interactions and API calls
│
├── menu.py                   # Weekly mess menu
├── generate_data.py          # Generates synthetic sample datasets
├── train.py                  # Preprocessing, model training and evaluation
├── app.py                    # Flask application and API endpoints
└── requirements.txt          # Python dependencies
📊 Dataset
The project currently includes two CSV files.
1. students.csv
Contains sample student information, including:
- Student ID
- Student name
- Diet preference
- Block
The data generation script creates 350 sample student records.
2. mess_log.csv
Contains meal-level records with fields such as:
- Date and day
- Meal type and menu
- Special-menu indicator
- Non-vegetarian and dessert indicators
- Exam and festival indicators
- Meals prepared and served
- Leftover meals and leftover weight
Data note: generate_data.py creates synthetic records for demonstration. The generated attendance patterns are based on assumptions and sample rules, not verified attendance collected from the mess. Replace the sample log with actual records before using model results for operational decisions.
🚀 Getting Started
Prerequisites
- Python 3.9 or later
- pip
- A code editor such as Visual Studio Code
1. Clone the repository
git clone <your-repository-url>
cd mess_predictor
2. Create a virtual environment (recommended)
Windows:
python -m venv venv
venv\Scripts\activate
** macOS / Linux:**
python3 -m venv venv
source venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Generate the sample dataset (optional)
Run this only if you want to create fresh synthetic CSV files:
python generate_data.py
The script creates data/students.csv and data/mess_log.csv. It may overwrite existing generated data, so keep a backup if you have entered real records.
5. Start the application
python app.py
6. Open the application
Visit:
http://127.0.0.1:5000
🖥️ Using the Application
The application contains four main sections:
Section	What it does
Predict	Select a date and meal, provide relevant factors, and view the attendance and cooking-quantity prediction.
Models	Compare the five regression models using MAE, RMSE, and R², and view the time-based back-test summary.
Attendance	View average recorded attendance for each meal across the days of the week.
Log Actuals	Enter meals prepared, meals served, and optional leftover weight; save the record and retrain the models.


🔌 API Reference
The Flask application exposes the following endpoints:
Method	Endpoint	Description
GET	/	Serves the web application
GET	/api/menu	Returns the weekly menu
GET	/api/metrics	Returns model metrics, selected model, back-test summary, and record count
GET	/api/stats	Returns average attendance grouped by day and meal
POST	/api/predict	Predicts attendance and suggested cooking quantity
POST	/api/log	Saves actual meal data and retrains the models


Example prediction request
{
  "date": "2026-11-05",
  "meal": "lunch",
  "special": 1,
  "nonveg": 0,
  "dessert": 1,
  "exam": 0,
  "festival": 0,
  "current": 370
}
The model field is optional. If it is omitted or empty, the application uses the best model selected during training.
⚠️ Limitations and Future Improvements
Current limitations
- The included dataset is synthetic and must not be treated as verified mess attendance.
- Model performance on synthetic data may not represent performance on real student attendance.
- The current application stores records in CSV files rather than a production database.
- The cooking recommendation uses a fixed capacity of 350 meals and an RMSE-based safety allowance.
- Actual food-waste savings have not yet been established; they require a pilot using measured before-and-after leftover quantities.
Future improvements
- Collect verified daily attendance and leftover-weight data from the mess.
- Add weather, holidays, class schedules, and student leave information as features.
- Store records in a database and add user authentication.
- Add visual charts for demand trends and food-waste tracking.
- Evaluate prediction accuracy over a longer period using real data.
- Improve quantity recommendations using meal-specific costs, capacity, and shortage-risk preferences.
🤝 Contributing
Contributions and suggestions are welcome.
1. Fork the repository.
2. Create a feature branch (git checkout -b feature/your-feature).
3. Commit your changes (git commit -m "Add your feature").
4. Push the branch (git push origin feature/your-feature).
5. Open a Pull Request.
👤 Author
Sai Pothuraju
- GitHub: https://github.com/saipothuraju737/Food-Waste-Prediction-and-Meal-Planning-System/edit/main/README.md
- Project: Mess Food Planner – ML-Based Food Waste Prediction and Meal Planning System
