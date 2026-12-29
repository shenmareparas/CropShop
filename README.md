<p align="center">
  <img src="assets/images/logo.png" alt="CropShop logo" width="128">
</p>

<h1 align="center">CropShop</h1>

Shop for vegetables, fruits, dairy and seeds in a Flutter app for Android. Browse the catalog, save products for later and place orders through Firebase.

The [CropShop Admin dashboard](https://github.com/shenmareparas/CropShop-Admin) lets store staff publish products and review orders.

## Shopping in CropShop

- **Find products.** Browse categories and latest arrivals, search by title and open a listing for details.
- **Save favorites.** Add items to your wishlist or revisit recently viewed products.
- **Place an order.** Adjust quantities in the cart, review the total and check out. Checkout saves each cart item as a separate order record in Firestore. The app does not process payments.
- **Manage your account.** Register with email and password, sign in with Google, reset your password or review order history.

## Run on Android

Use Flutter 3.35 or later with Dart 3.9 or later, the Android SDK and a connected device or emulator. These versions reflect the checked-in [lockfile](pubspec.lock).

```sh
git clone https://github.com/shenmareparas/CropShop.git
cd CropShop
flutter pub get
```

1. Create a Firebase development project or use the same one as the companion app. Enable Cloud Firestore and Cloud Storage. Enable **Email/Password** and **Google** in Firebase Authentication. For Google sign-in, register your Android signing certificate’s SHA-1 before downloading the configuration file.
2. Register an Android app with the package name `com.example.cropshop`. Each CropShop app needs its own registration in the shared project.
3. Replace the bundled `android/app/google-services.json` locally with the file for this registration. Keep your local configuration out of commits.
4. Run `flutter run` with your Android device selected.

## Try the two apps together

1. Add a sample product through CropShop Admin. An empty `products` collection leaves the storefront with no listings.
2. Sign in, search for the product and add two units to the cart.
3. Check out and open your order history. The entry should show two units and a total of twice the unit price.

## How the app uses Firebase

Flutter screens use Provider for state management. The [catalog provider](lib/providers/products_provider.dart) reads Firestore’s `products` collection. The [cart](lib/providers/cart_provider.dart) and [wishlist](lib/providers/wishlist_provider.dart) store selections on the signed-in shopper’s `users` document.

[Checkout](lib/screens/cart/cart_screen.dart) writes to `ordersAdvanced`. The [order provider](lib/providers/order_provider.dart) reads those records for the shopper’s history, and CropShop Admin reads the same collection for store staff.

## License

[MIT](LICENSE)
