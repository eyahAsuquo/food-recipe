# ShopEase — Flutter E-Commerce App

A Flutter e-commerce app with product browsing, search, categories, wishlist, a persistent cart, and a multi-step checkout flow. Product data comes from the [DummyJSON](https://dummyjson.com) REST API.

Built by [Asuquo Eyah](https://github.com/eyahAsuquo) to practice REST API integration, Provider state management, and local persistence with Hive.

> Note: this repository was originally named `food-recipe`; the app itself is the ShopEase storefront described below.
> <!-- TODO: rename the GitHub repo to `shopease-flutter` to match the app. -->

<!-- TODO: Add screenshots here.
     Suggested shots: onboarding, home/catalogue, product details, cart, checkout, wishlist.
     Example: ![Home](docs/screenshots/home.png) -->

## Features

- **Onboarding** — first-launch onboarding flow, shown once and remembered with SharedPreferences.
- **Product catalogue** — products fetched from the DummyJSON API, with search, category navigation, a trending section, and grouped category sections. Product cards show cached images, ratings, prices, and discounts.
- **Product details** — dedicated detail screen per product.
- **Wishlist** — toggle favourites from anywhere; persisted locally with SharedPreferences. Live wishlist/cart count badges.
- **Persistent cart** — add, remove, and change quantities with running totals. The cart is stored in a Hive box, so it survives app restarts.
- **Multi-step checkout** — shipping → payment → review flow with form validation, shipping-cost rules (free above a threshold), 8% tax calculation, and an order summary, ending on an order-success screen.
- **Loading & error states** — handled in the product-fetching flow, with shimmer placeholders.

## Tech stack

- **Framework:** Flutter / Dart
- **State management:** Provider (`ProductProvider`, `CartProvider`, `WishlistProvider` via `MultiProvider`)
- **Networking:** `http` against the DummyJSON REST API
- **Local storage:** Hive (`hive`, `hive_flutter`) for the cart; SharedPreferences for onboarding state and wishlist
- **UI:** `cached_network_image`, `google_fonts`, `shimmer`

## Project structure

```
lib/
├── main.dart                  # App entry, onboarding gate, MultiProvider setup
├── model/
│   ├── cart_item.dart         # Hive-persisted cart item (+ generated adapter)
│   └── products_model.dart    # Product model / JSON parsing
├── providers/
│   ├── cart_provider.dart
│   ├── product_provider.dart
│   └── wishlist_provider.dart
├── screens/
│   ├── onboarding_screen.dart
│   ├── home.dart
│   ├── category_screen.dart
│   ├── product_details.dart
│   ├── wishlist_screen.dart
│   ├── cart_screen.dart
│   ├── checkout.dart
│   └── order_success_screen.dart
└── services/
    └── product_service.dart   # DummyJSON API client
```

## Getting started

```bash
flutter pub get
flutter run
```

## Status & limitations

Portfolio project. Checkout is **simulated** — there is no real payment gateway or order-submission backend; the flow validates input, calculates totals, simulates processing, and clears the cart. Product data is DummyJSON sample catalogue data.

## What I learned building this

- Consuming a REST API end-to-end: service layer, JSON models, loading/error states
- Splitting app state across multiple Provider `ChangeNotifier`s
- Persisting structured data locally with Hive (including code generation with `build_runner`)
- Building a multi-step form flow with validation and price/tax/shipping calculations

## Author

**Asuquo Eyah** — Flutter developer
GitHub: [@eyahAsuquo](https://github.com/eyahAsuquo)
<!-- TODO: add email / LinkedIn / portfolio link -->
