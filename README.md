  live project LINK: https://voluble-twilight-b0cd4d.netlify.app/

  GITHUB LINK:https://github.com/parmarabhaysinh78/E-grocery-super-market/tree/main/Project

  








Product Listing Page -- CSS README
Overview
This stylesheet provides the layout and visual styling for a simple
product listing page. It includes a banner/search area, a top filter
bar, a four-column product grid, product cards, status labels, ratings,
prices, and action buttons.
Features
- Clean, neutral page styling using Arial/Helvetica.
- Centered content with a maximum width of 1000px.
- Banner section with heading, description, search input, and logo
  styling.
- Top bar with space for sorting or filtering controls.
- Four-column CSS Grid layout for product cards.
- Product labels:
  - .red -- red status label.
  - .green -- green status label.
- Product images displayed with object-fit: contain.
- Product category, title, rating, price, and button styles.
Project Structure
A basic project can use this structure:
project-folder/
├── index.html
├── style.css
└── images/
    └── logo.png
Save the supplied CSS in style.css. Place your logo and product images
in the images folder, and update the image paths in your HTML.
How to Use
1. Create an index.html file.
2. Save the supplied CSS as style.css.
3. Link the stylesheet inside the HTML <head>:
<link rel="stylesheet" href="style.css">
4. Use the CSS class names in your HTML elements.
Main CSS Classes
  Class / Selector                    Purpose
  body                              Sets the page font, text color, and
outer spacing.

  .containar                        Centers the main content and limits
its width to 1000px.

  .bannar                           Styles the banner section.

  .bannar input                     Styles the banner search input.

  .imglogo                          Controls the logo size and
position.

  .topbar                           Arranges the top filter/sort
controls.

  .grid                             Displays product cards in a
four-column grid.

  .card                             Styles each product card.

  .red                              Displays a red label on a product
card.

  .green                            Displays a green label on a product
card.

  .category                         Styles the product category text.

  .star                             Styles the product rating.
.bottom                           Arranges the price and action
button at the bottom of a card.
