# Calorie Tracker

A simple daily calorie tracker that uses the dishes from [Kitchen Atlas](https://github.com/alexklantsa-netizen/kitchen-atlas).

- Log food by meal (breakfast, lunch, dinner, snacks) for any day.
- Add a dish from Kitchen Atlas: the 400+ recipes are loaded live from `recipes.json` on the Kitchen Atlas site, with calories per serving. Search by name, cuisine or ingredient, and choose the number of servings.
- Add your own foods with a name and calories.
- Daily goal with a progress ring, and a 7-day chart.
- Logged dishes link back to their recipe in Kitchen Atlas.
- Your log is saved in your browser only (localStorage). Export or clear it from the footer.

Calories are estimates, not exact figures.

## Run it

It is a static site: one `index.html`, no build step. Open it, or serve the folder with `python -m http.server`.
