<div align="center">

# 🍽️ Meal Tracker App

### *Track Your Nutrition. Achieve Your Goals.*

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://www.android.com/)
[![Java](https://img.shields.io/badge/Language-Java-ED8B00?style=flat-square&logo=java&logoColor=white)](https://www.java.com/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

An intuitive Android application for logging daily meals and monitoring nutrient intake — powered by a comprehensive offline nutrition database.

[Features](#-features) &nbsp;•&nbsp; [Installation](#-installation) &nbsp;•&nbsp; [Usage](#-usage) &nbsp;•&nbsp; [Contributing](#-contributing)

</div>

---

## 📱 Features

| Feature | Description |
|---------|-------------|
| 🍎 **Meal Logging** | Log meals with food name, quantity, and timestamp |
| 🔍 **Smart Search** | Search nutrition facts from an extensive offline database |
| 📊 **Nutrient Breakdown** | Detailed analysis of calories, proteins, carbs, and fats |
| 📈 **Progress Tracking** | Monitor daily and weekly nutrition goals with graphs |
| � **Local Storage** | All data persisted locally — no account needed |
| ⚡ **Offline First** | Works completely without internet access |

---

## 📂 Project Structure

```
Meal-Tracker-Android-App/
│
├── Meal_Tracker_App/
│   ├── app/
│   │   ├── src/
│   │   │   ├── main/
│   │   │   │   ├── java/com/example/mealtrackerapp/
│   │   │   │   │   ├── activities/       # UI Activities (Main, Food Entry, Graph, etc.)
│   │   │   │   │   ├── databases/        # SQLite database handlers
│   │   │   │   │   └── other/            # Utilities & custom adapters
│   │   │   │   ├── res/                  # Layouts, drawables, strings
│   │   │   │   └── assets/databases/     # Pre-populated nutrition DB
│   │   │   └── androidTest/              # Instrumented tests
│   │   ├── build.gradle                  # App-level build config
│   │   └── proguard-rules.pro
│   │
│   ├── build.gradle                      # Project-level build config
│   ├── gradlew                           # Gradle wrapper
│   └── settings.gradle
│
└── foodnutrients.csv                     # Nutrition database source data
```

---

## 📊 Nutrition Database

The app uses a pre-loaded `foodnutrients.csv` database for fast, offline nutrition lookups.

| Field | Description |
|-------|-------------|
| `Food_Name` | Name of the food item |
| `Calories` | Energy content (kcal) |
| `Protein_g` | Protein content (grams) |
| `Carbohydrates_g` | Carbohydrate content (grams) |
| `Fat_g` | Fat content (grams) |

---

## 🚀 Installation

### Prerequisites

- **Android Studio** — Arctic Fox (2020.3.1) or newer
- **Android SDK** — API Level 29 (Android 10) or higher
- **Gradle** — Version 7.0+
- **JDK** — Java 11 or higher

### Setup Steps

**1. Clone the repository**
```bash
git clone https://github.com/Saransh0412/Meal-Tracker-Android-App.git
cd Meal-Tracker-Android-App
```

**2. Open in Android Studio**
- Launch Android Studio → `File > Open`
- Navigate to the `Meal_Tracker_App` folder and open it

**3. Sync Gradle**
- Android Studio will prompt to sync Gradle automatically
- Wait for all dependencies to download

**4. Run the App**
- Connect an Android device or start an emulator
- Click **Run** (▶️) or press `Shift + F10`

---

## 💡 How It Works

```
User logs a meal
      ↓
Searches food item in offline database
      ↓
App fetches nutrition data from foodnutrients.csv
      ↓
Calculates daily/weekly totals
      ↓
Saves entry to local SQLite database
      ↓
Displays progress in charts & summaries
```

---

## 🎯 Usage

**Adding a Meal**
1. Tap the **+** button on the home screen
2. Search for a food item by name
3. Enter the quantity consumed
4. Select the meal time
5. Save the entry

**Viewing Statistics**
- Navigate to the **Graph** tab to see daily/weekly trends
- View detailed nutrient breakdowns per meal
- Track progress toward your nutrition goals

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Java** | Primary programming language |
| **Android Studio** | IDE & development environment |
| **SQLite** | Local data persistence |
| **Material Design** | UI components & theming |
| **Gradle** | Build automation |

---

## 🧪 Screenshots

> *Screenshots coming soon — stay tuned!*

---

## 🙌 Contributing

Contributions are welcome! Here's how:

1. Fork the repository
2. Create your feature branch
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. Commit your changes
   ```bash
   git commit -m "Add amazing feature"
   ```
4. Push to the branch
   ```bash
   git push origin feature/amazing-feature
   ```
5. Open a Pull Request

---

## 📝 Roadmap

- [ ] Barcode scanning for quick food entry
- [ ] Cloud sync across devices
- [ ] Custom food entries
- [ ] Meal planning & recipes
- [ ] Fitness tracker integration
- [ ] Dark mode support

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

## 👨‍💻 Author

**Saransh Bhargava**

[![GitHub](https://img.shields.io/badge/GitHub-@Saransh0412-181717?style=flat-square&logo=github)](https://github.com/Saransh0412)

---

*Made with ❤️ for healthier living*

⭐ **Star this repo if you find it helpful!**

</div>
