# PetShop

An Android app for pet owners. Browse pet food and supplies, add items to a cart, and keep a health profile for each of your pets, with reminders for birthdays and vaccinations.

Built with Java, MVVM, and Firebase. The app interface is in Vietnamese.

<!-- TODO: add 3-4 screenshots here -->
<p align="center">
  <img src="docs/screenshots/home.png" width="200" alt="Home" />
  <img src="docs/screenshots/product_detail.png" width="200" alt="Product detail" />
  <img src="docs/screenshots/cart.png" width="200" alt="Cart" />
  <img src="docs/screenshots/profile.png" width="200" alt="Pet profile" />
</p>

## Features

**Account**
- Register and log in with email and password (Firebase Authentication)
- A confirmation email is sent after registration (JavaMail over SMTP)
- Edit username in the profile screen

**Shopping**
- Home screen with a banner and quick filters by pet type (Dog, Cat)
- Product list loaded from Cloud Firestore, with images loaded by Glide
- Search by product name and filter by pet type
- Product detail screen with description, benefits, ingredients, and nutrition information
- Add to cart through a bottom sheet with a quantity selector
- Cart with real-time sync: change quantity, remove items, and see the total price update

**Pet care**
- Add, edit, and remove pet profiles (name, age, gender, birthday, health status, vaccination schedule), up to 5 pets per account
- The home screen shows reminders when it is a pet's birthday or a vaccination is due

## Architecture

The app follows MVVM. Fragments only display data and handle user input. ViewModels hold the UI state, and repositories talk to Firebase.

```
Fragment / Activity  ──►  ViewModel  ──►  Repository  ──►  Cloud Firestore
   (UI, ViewBinding)      (LiveData)     (data access)        (cloud database)
```

- `HomeViewModel` + `ProductRepository`: load the product list
- `CartViewModel` + `CartRepository`: cart operations, with a Firestore snapshot listener for real-time updates
- `PetViewModel` + `PetRepository`: pet profiles, also with a snapshot listener
- `UserRepository`: save and update user data

## Tech stack

| Area | Technology |
|---|---|
| Language | Java |
| UI | Android Views, ViewBinding, Material Components, RecyclerView, Navigation |
| Architecture | MVVM (ViewModel, LiveData) |
| Backend | Firebase Authentication, Cloud Firestore |
| Local database | Room (configured for products, cart, and pets) |
| Image loading | Glide |
| Email | JavaMail (SMTP) |

## Project structure

```
app/src/main/java/com/example/tuibikho/
├── data/         # Entities, DAOs, Room database
├── repository/   # ProductRepository, CartRepository, PetRepository, UserRepository
├── viewmodel/    # HomeViewModel, CartViewModel, PetViewModel
├── *Fragment.java, *Activity.java   # Screens (Home, AllProducts, ProductDetail, Cart, Profile, Login, Register)
└── *Adapter.java                    # RecyclerView adapters
```

## Getting started

**Requirements**
- Android Studio (latest stable)
- Android 8.0 (API 26) or higher
- A Firebase project

**Run**

```bash
git clone https://github.com/Deapo/PetShop.git
```

1. Create a project in the [Firebase Console](https://console.firebase.google.com/) and add an Android app with the package name `com.example.tuibikho`.
2. Download `google-services.json` and place it in the `app/` folder.
3. In Firebase, enable **Authentication → Email/Password** and create a **Cloud Firestore** database.
4. Add product documents to a `products` collection. Each document uses these fields:

   | Field | Type |
   |---|---|
   | `name` | string |
   | `type` | string (`Dog` or `Cat`) |
   | `category` | string |
   | `description` | string |
   | `price` | number |
   | `stock` | string |
   | `imageURL` | string |
   | `benefits` | array of strings |
   | `ingredients` | array of strings |
   | `nutritions` | array of maps (`name`, `value`) |

   The app also creates `users`, `cart_items`, and `your_pet` documents automatically when a user registers.
5. **Optional, for the confirmation email:** add your own Gmail address and a Gmail App Password to `local.properties`. Never commit these values.

   ```properties
   MAIL_SENDER=your_email@gmail.com
   MAIL_APP_PASSWORD=your_app_password
   ```

6. Open the project in Android Studio, sync Gradle, and run the `app` configuration.

## Known limitations

This is a learning project. Things it does not do yet:

- Checkout only shows the total price. There is no real payment or order history.
- Room is configured, but product, cart, and pet data currently come from Firestore. Offline caching is not implemented yet.
- Profile avatar upload is not finished.
- Product search uses simple name matching.
- No unit tests yet.

Ideas for next steps: order history, offline caching with Room as a single source of truth, stronger Firestore security rules, and unit tests for the repositories and ViewModels.

## Author

**Nguyễn Phi Phụng**, final-year Information Technology student at the University of Transportation Ho Chi Minh City.
GitHub: [Deapo](https://github.com/Deapo)
