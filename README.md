# JA Restaurant

A responsive static restaurant and food-ordering website built with **HTML5**, **CSS3**, and **Vanilla JavaScript** as a student web development demo project.

---

## Features

### Homepage (`index.html`)
- **Navigation Bar & Hero Section:** Brand logo, section links (`Home`, `About`, `Menu`, `Gallary`, `Review`, `Order`), and hero call-to-action.
- **About Us:** Overview of JA Restaurant and key highlights.
- **Our Menu:** 16 featured dishes with photos, descriptions, prices, ratings, and order links.
- **Gallery & Customer Reviews:** Food photo showcase and customer review cards.
- **Order & Team Sections:** Quick order inquiry form and chef/team profiles.

### Online Order Page (`order.html`)
- **Live Dish Search & Category Filters:** Filter all 16 menu items by name or category (`All`, `Starters`, `Mains`, `Snacks`, `Drinks`).
- **Persistent Shopping Cart:** Add, increment, decrement, or remove items; cart state is saved in the browser via `localStorage` (`ja_cart`).
- **Order Summary:** Automatic subtotal and delivery fee calculation (`₹30.00` delivery fee, free delivery on orders of `₹500.00` or more).
- **Checkout Form Validation:** Validates customer name, 10-digit Indian mobile number, optional email, delivery address, and payment option (`Cash on Delivery`, `UPI`, `Card`).
  > **Note:** This is a frontend demo project. No real orders or payments are processed.

---

## Tech Stack

- **Markup & Styling:** HTML5, CSS3 (responsive layouts & media queries)
- **Interactivity:** Vanilla JavaScript (`localStorage` cart persistence, DOM filtering, form validation)
- **Icons:** Font Awesome

---

## Project Structure

```text
Restaurent website/
├── index.html          # Main landing page
├── style.css           # Stylesheet for index.html
├── order.html          # Interactive menu picker, cart & checkout page
├── order_style.css     # Stylesheet for order.html
├── images/             # Logo, backgrounds, dish, gallery, chef & review images
└── README.md           # Project documentation
```

---

## Running Locally

No build tools or backend server are required:

1. Clone or download the repository:
   ```bash
   git clone https://github.com/Jishubhaskar01/JA-Restaurant-website.git
   ```
2. Open `index.html` directly in your browser (or serve the folder with VS Code Live Server).

---

## Author

Designed and built by **Jishu Bhaskar** (Student Web Development Project).
