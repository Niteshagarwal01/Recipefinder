# Recipe Finder — Project Guide(Small Build#4)
<img width="1200" alt="recipe-finder-screenshot" src="https://user-images.githubusercontent.com/placeholder/recipe-finder.png" />

A responsive web application that fetches and displays recipes from TheMealDB API, allowing users to search for meals and view detailed cooking instructions.

## 🚀 Features

  * **Recipe Search:** Search for recipes by meal name or keywords with real-time results.
  * **Recipe Cards:** Display recipe cards with images, titles, and categories.
  * **Detailed View:** View complete recipe details including ingredients, instructions, and measurements.
  * **Video Tutorials:** Direct links to YouTube cooking videos when available.
  * **Error Handling:** Gracefully handles no results and API errors with user-friendly messages.
  * **Keyboard Support:** Press Enter to search for quick access.

## 🛠️ Tech Stack

  * **Frontend:** HTML5, CSS3
  * **Logic:** Vanilla JavaScript (ES6+) using `async/await` and `fetch` API.
  * **API:** TheMealDB Free API (no API key required)
  * **Icons:** Font Awesome 6.7.2

## 📂 File Structure

  * `index.html` - The DOM structure containing search input, meals container, and detail view.
  * `style.css` - Styling for the recipe cards and responsive layout.
  * `script.js` - Contains the core logic for fetching recipes and DOM manipulation.

## ⚙️ How It Works

The application relies on two main asynchronous functions in `script.js`:

1.  `searchMeals()`: Fetches recipes from `https://www.themealdb.com/api/json/v1/1/search.php?s={searchTerm}`.
2.  `handleMealClick()`: Uses the meal ID to fetch detailed recipe data from `https://www.themealdb.com/api/json/v1/1/lookup.php?i={mealId}`.

## 📝 Usage Example

The core logic uses chained asynchronous calls to display recipes. Here is the actual pattern used in the codebase:

```javascript
async function searchMeals() {
  const searchTerm = searchInput.value.trim();

  if (!searchTerm) {
    errorContainer.textContent = "Please enter a search term";
    errorContainer.classList.remove("hidden");
    return;
  }

  try {
    // 1. Fetch meals from API
    const response = await fetch(`${SEARCH_URL}${searchTerm}`);
    const data = await response.json();
    
    // 2. Display results or show error
    if (data.meals === null) {
      errorContainer.textContent = `No recipes found for "${searchTerm}". Try another search term!`;
      errorContainer.classList.remove("hidden");
    } else {
      resultHeading.textContent = `Search results for "${searchTerm}":`;
      displayMeals(data.meals);
    }
    
  } catch (error) {
    errorContainer.textContent = "Something went wrong. Please try again later.";
    errorContainer.classList.remove("hidden");
  }
}
```

**Recipe Detail Fetching:**
```javascript
async function handleMealClick(e) {
  const mealEl = e.target.closest(".meal");
  if (!mealEl) return;

  const mealId = mealEl.getAttribute("data-meal-id");

  try {
    // Fetch detailed recipe information
    const response = await fetch(`${LOOKUP_URL}${mealId}`);
    const data = await response.json();
    
    if (data.meals && data.meals[0]) {
      const meal = data.meals[0];
      // Extract ingredients (up to 20)
      // Display full recipe with instructions and YouTube link
      mealDetails.classList.remove("hidden");
    }
  } catch (error) {
    errorContainer.textContent = "Could not load recipe details.";
  }
}
```

## 💻 Run Locally

1.  Clone the repository or download the files.
2.  Open `index.html` in your browser.
3.  **No API Key Required:** TheMealDB offers a free API tier that doesn't require authentication.

## 🔧 Customization

  * **Search Behavior:** The app supports both button click and Enter key press for searching. Modify event listeners in `script.js` to change this behavior.
  * **Ingredient Limit:** TheMealDB supports up to 20 ingredients per recipe. The loop in `handleMealClick` extracts all available ingredients:
    ```javascript
    for (let i = 1; i <= 20; i++) {
      if (meal[`strIngredient${i}`] && meal[`strIngredient${i}`].trim() !== "") {
        ingredients.push({
          ingredient: meal[`strIngredient${i}`],
          measure: meal[`strMeasure${i}`],
        });
      }
    }
    ```
  * **Styling:** Customize colors, fonts, and layout in `style.css` to match your design preferences.

## ⚠️ API Information

This app uses **TheMealDB Free API** which provides:
- **No API Key Required:** Perfect for learning and testing
- **No Rate Limits:** On the free tier (for personal/educational use)
- **Data Source:** [TheMealDB](https://www.themealdb.com/api.php)

**API Endpoints Used:**
- `/search.php?s={searchTerm}` - Search meals by name
- `/lookup.php?i={mealId}` - Get full meal details by ID

-----

*Contributions welcome — feel free to open issues or create PRs to add features or fixes.*
