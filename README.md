# Recipes Admin

An admin panel interface for browsing and editing recipes, built with Vue 3 and data from [TheMealDB](https://www.themealdb.com/).

![Recipe table in the admin panel](docs/preview.jpg)

## Features

- Recipe table with photos, cuisine, category and tags
- Form for creating and editing a recipe, with a dynamic list of ingredients
- Category list
- Loading states and notifications

> The project uses TheMealDB only for reading, so saving a recipe is simulated: the form shows a notification, but changes are not stored.

## Tech stack

Vue 3 (Composition API), Pinia, Vue Router, Element Plus, Axios, SCSS, Vite

## Project structure

```
src/
├─ components/   # buttons, loader, side menu
├─ constants/    # API URLs and routes
├─ layouts/      # shared page layout
├─ pages/        # recipe table, recipe form, categories
├─ services/     # API requests and data helpers
└─ stores/       # Pinia store
```

## Run locally

```bash
git clone https://github.com/mykhailo-wdev/admin-recipes.git
cd admin-recipes
npm install
npm run dev
```
