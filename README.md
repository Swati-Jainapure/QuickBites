# 🍔 QuickBite — Food Delivery Website

A simple food delivery website built using **pure HTML and CSS** — no JavaScript, no frameworks, no libraries. This project was created as a learning exercise to practice **CSS Selectors** and the **CSS Box Model**.

---

## 📁 Project Structure

```
CSS selectors/
│
├── index.html     → All page content (structure)
├── style.css      → All styling (selectors + box model)
└── README.md      → This file
```

---

## 📄 What's Inside `index.html`

The page is divided into clear sections:

| Section                                    | Description                                                                                          |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **Header / Navigation**                    | Logo, tagline, and nav links — Home, About, Best Sellers, Best Restaurants, Top Restaurants, Contact |
| **Hero Section (`#home`)**                 | Introduction to QuickBite with description and call-to-action buttons                                |
| **About Section (`#about`)**               | Company story, list of features, and a stats table                                                   |
| **Best Sellers (`#best-sellers`)**         | 5 food item cards with image, description, price, and "Add to Cart" button                           |
| **Best Restaurants (`#best-restaurants`)** | 4 restaurant cards with details and "Order Now" button                                               |
| **Top Restaurants (`#top-restaurants`)**   | 4 trending restaurant cards                                                                          |
| **Contact Section (`#contact`)**           | A form (Name, Email, Mobile, Subject, Message) + office address                                      |
| **Footer**                                 | Copyright, social media icons (LinkedIn, Twitter/X, YouTube, Instagram), and disclaimer              |

---

## 🎨 What's Inside `style.css`

All styling is done using **only CSS Selectors** and the **CSS Box Model** — no Flexbox, no Grid, no animations, no JavaScript.

### 1. CSS Selectors Used

| Selector Type              | What It Does                                      | Example From This Project                            |
| -------------------------- | ------------------------------------------------- | ---------------------------------------------------- |
| **Universal Selector**     | Selects every element on the page                 | `* { box-sizing: border-box; }`                      |
| **Element Selector**       | Selects all tags of one type                      | `body`, `h1`, `p`, `button`, `table`                 |
| **ID Selector**            | Selects one unique element by its `id`            | `#home`, `#about`, `#contact`                        |
| **Descendant Combinator**  | Selects an element nested anywhere inside another | `nav ul li a`, `footer a img`                        |
| **Child Combinator (`>`)** | Selects only _direct_ children                    | `article > p:first-of-type`, `footer > p`            |
| **Adjacent Sibling (`+`)** | Selects the element immediately after another     | `article h3 + p`, `section + hr`                     |
| **General Sibling (`~`)**  | Selects all matching siblings after another       | `h2 ~ h3`                                            |
| **Attribute Selector**     | Selects elements based on an attribute/value      | `input[type="text"]`, `a[target="_blank"]`           |
| **Pseudo-classes**         | Selects elements in a certain _state_             | `:hover`, `:focus`, `:nth-child(odd)`, `:last-child` |
| **Pseudo-elements**        | Targets a _part_ of an element                    | `::before`, `::after`, `::first-letter`              |

### 2. CSS Box Model Properties Used

| Property                          | Purpose                                                             |
| --------------------------------- | ------------------------------------------------------------------- |
| `margin`                          | Space _outside_ an element (between elements)                       |
| `padding`                         | Space _inside_ an element (between content and border)              |
| `border`                          | The outline/edge around an element                                  |
| `border-radius`                   | Rounds the corners of borders                                       |
| `width` / `max-width`             | Controls horizontal size                                            |
| `height`                          | Controls vertical size                                              |
| `box-sizing: border-box`          | Makes width/height include padding & border (no overflow surprises) |
| `display: block` / `inline-block` | Controls how elements sit on the page                               |

### 3. Other CSS Properties Used

- **Typography:** `font-family`, `font-size`, `font-weight`, `line-height`, `text-align`, `text-decoration`
- **Colors:** `color`, `background-color`
- **Misc:** `cursor`, `outline`, `resize`, `vertical-align`, `float`, `border-collapse`, `content`

---

## 🧠 Key Learning Concepts Practiced

1. How to **link an external CSS file** to HTML using `<link rel="stylesheet">`
2. Difference between **element, class, ID, and attribute selectors**
3. How **combinators** (`>`, `+`, `~`, space) target elements based on relationships
4. How **pseudo-classes** style based on user interaction (`:hover`, `:focus`) or position (`:nth-child`)
5. How **pseudo-elements** insert content or style parts of text (`::before`, `::after`, `::first-letter`)
6. The **CSS Box Model**: every element = `content + padding + border + margin`
7. Styling **forms** (`input`, `select`, `textarea`, `fieldset`, `legend`)
8. Styling **tables** with alternating row colors using `:nth-child(odd)` / `:nth-child(even)`

---

## ▶️ How to Run This Project

1. Make sure `index.html` and `style.css` are in the **same folder**.
2. Double-click `index.html` to open it in any browser.
   - OR right-click → "Open with Live Server" (if using VS Code).
3. No installation, no build tools, no dependencies needed — it's pure HTML & CSS!

---

## 🚫 What Was Intentionally NOT Used

- ❌ No Flexbox
- ❌ No CSS Grid
- ❌ No JavaScript
- ❌ No frameworks or libraries (no Bootstrap, Tailwind, etc.)
- ❌ No animations/transitions

This was a deliberate constraint to focus purely on mastering **CSS Selectors** and the **Box Model** fundamentals.

---

## 👩‍💻 Author Notes

This project (along with its earlier version **TomatoExpress**) is part of a structured, hands-on practice path for learning front-end fundamentals — starting from pure HTML, then layering in CSS selectors and box model concepts before moving to Flexbox, Grid, and JavaScript.
