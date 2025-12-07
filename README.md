# 🥘 What's For Dinner?

**"What's For Dinner"** is an interactive, responsive web application designed to solve the daily dilemma of meal planning. With a single click, users can generate a random gourmet recipe complete with ingredients, cooking instructions, nutritional breakdown, and professional chef's tips.

> 🔗 **[Click Here to View Live Demo](https://rawwann.github.io/what-s-for-dinner/)**

## ✨Features

* **Random Recipe Generator:** Instantly fetches a random meal from a curated JavaScript dataset.
* **Dynamic Content Rendering:** Updates the DOM seamlessly without reloading the page.
* **Tabbed Interface:** Organizes information cleanly into four categories:
    * 🛒 **Ingredients:** Checklist style.
    * 📖 **Instructions:** Step-by-step guide with custom scrolling.
    * 📊 **Nutrition:** Visual cards for Calories, Protein, Carbs, Fat, Fiber, and Sodium.
    * 💡 **Chef's Tips:** Helpful hints for cooking perfection.
* **Smart Alerts:** Automatically displays a "Time Warning" if a recipe takes longer than 45 minutes to prepare.
* **Responsive Design:** Built with **Bootstrap 5** to look great on mobile, tablet, and desktop.
* **Custom Styling:** Features custom scrollbars, gradient buttons, and glassmorphism effects on image overlays.

## 📂 Project Structure

```
Receips/
├── index.html              # Main recipe page
├── CSS/
│   ├── bootstrap.min.css   # Bootstrap framework
│   ├── all.min.css         # FontAwesome icons
│   └── style.css           # Custom styles
├── JS/
│   ├── bootstrap.bundle.min.js  # Bootstrap JavaScript
│   └── index.js            # App logic
├── Images/                 # Recipe images
├── Fonts/                  # Custom fonts
├── webfonts/              # Web font files
└── README.md              # This file
```

## 🚀 How to Run

1.  **Clone or Download** this repository.
2.  Ensure you have the `Images`, `CSS`, and `JS` folders organized as shown above.
3.  Open `index.html` in any modern web browser (Chrome, Edge, Firefox).
4.  Click the **"Try Another Recipe"** button to see the magic happen\!

## 🧠 Logic Overview

The application uses a local "database" stored in `index.js` as an array of objects.

1.  **`recipes` Array:** Contains objects with properties like `name`, `ingredients`, `nutrition`, `totalTime`, etc.
2.  **`getRandomRecipe()`:** Uses `Math.random()` to pick an index. It includes a check to ensure the same recipe isn't shown twice in a row (`lastIndex` check).
3.  **`displayRecipe(recipe)`:** This function takes the selected object and injects the data into specific HTML elements using `innerHTML` and Template Literals.

## 🎨 Customization

### Colors
Update the CSS variables in `style.css`:
```css
--primary-orange: #ea580c;
--light-orange: #fff7ed;
--dark-orange: #c2410c;
```

### Add or Edit Recipes

All recipe data is stored in the `recipes` array within `JS/index.js`.
To add a new meal, simply append a new object to the array following this format:

```javascript
{
    name: "New Recipe Name",
    description: "Short description...",
    imgCover: "./Images/new-image.jpg",
    // ... add other properties (nutrition, steps, etc.)
}
```

No need to create new HTML files\! The app dynamically renders content based on this array.

## 💡 Dependencies

- **Bootstrap 5** — CSS framework (minified)
- **FontAwesome** — Icon library (optional)
- **Custom CSS** — Responsive tweaks and theme styling

All dependencies are included locally; no CDN required.


## 📝 License

Feel free to use and modify for personal or commercial projects.

---

Built with ❤️ for food lovers everywhere.
