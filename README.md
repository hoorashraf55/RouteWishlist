# Route Wishlist App

An Android **Wishlist** screen built with **Kotlin**, **Jetpack Compose**, **MVVM**, and **Clean Architecture** using the Route E-Commerce API (with mock fallback support when no auth token is provided).

## Features
- View wishlist products with image, title, color indicator, current price, and discounted price.
- Search/filter wishlist items from the top search bar.
- Remove items from the wishlist.
- Add items to the cart with Snackbar feedback.
- Clean separation of concerns across `data`, `domain`, and `presentation` layers.

## Tech Stack
- Kotlin & Jetpack Compose (Material 3)
- MVVM + Clean Architecture
- Retrofit & Gson
- OkHttp Logging Interceptor
- Kotlin Coroutines & Flow
- Coil (Image Loading)
- Lifecycle ViewModel Compose

## Project Structure
- `core/` — Network configuration and `Resource` wrapper
- `data/` — API service, DTOs, and `WishlistRepositoryImpl`
- `domain/` — Models, repository interfaces, and use cases
- `presentation/` — `WishlistViewModel`, `WishlistScreen`, and reusable UI components (`WishlistTopBar`, `WishlistProductCard`, `WishlistBottomBar`)'
