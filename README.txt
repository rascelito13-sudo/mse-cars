# MSE CARS — Visual Studio Code Project

## Files
- `index.html` — website structure and Bootstrap navigation, sections, modals
- `style.css` — custom dark automotive theme and responsive styling
- `script.js` — 100 product listings, search, sorting, product details and cart

## Run in Visual Studio Code
1. Extract `MSE_CARS.zip`.
2. Open the extracted `MSE_CARS` folder in Visual Studio Code.
3. Install the **Live Server** extension (if it is not already installed).
4. Right-click `index.html` and choose **Open with Live Server**.

You can also open `index.html` directly in a browser. An internet connection is needed for Bootstrap, Google Fonts and the car photos.

## Important customization
- The 100 catalogue cards are generated in `script.js` from 20 sample car models with five sample trim labels each.
- The product photos are loaded from Unsplash. If a photo does not load, a fallback image appears.
- Product prices, names, and trims are sample school-project data, not verified offers for sale. Edit the `makes` and `imagePool` arrays in `script.js` to customize the catalogue.
- Replace `hello@msecars.example` in `index.html` with your real contact email before presenting.
