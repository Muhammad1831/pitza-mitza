<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showroom/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showroom/banner-light.svg" />
  <img src="docs/showroom/banner-light.svg" width="100%" alt="Pitza Mitza — Fast-Food Ordering App" />
</picture>

<p align="center">
  <a href="#visual-tour"><b>VISUAL TOUR ↓</b></a> &nbsp;·&nbsp;
  <a href="#features--stack"><b>FEATURES &amp; STACK ↓</b></a> &nbsp;·&nbsp;
  <a href="#run-locally"><b>RUN LOCALLY ↓</b></a>
</p>

## Overview

**Pitza Mitza** is a consumer food-ordering mobile app built during my Flutter training series to practice **reactive cart state**, **asset code generation (`flutter_gen_runner`)**, **smooth carousels**, and **RTL e-commerce ergonomics** across seven end-to-end screens from onboarding to checkout.

---

## Visual Tour

Seven real captures from the running Flutter application:

<p align="center">
  <img src="docs/showroom/onboarding.jpg" width="23%" alt="Branded onboarding welcome screen" />
  <img src="docs/showroom/login.jpg" width="23%" alt="Account sign-in screen" />
  <img src="docs/showroom/home.jpg" width="23%" alt="Home discovery feed with category chips, specials carousel, and best-sellers grid" />
  <img src="docs/showroom/menu.jpg" width="23%" alt="Full category menu with daily specials and ratings" />
</p>

<p align="center">
  <img src="docs/showroom/detail.jpg" width="25%" alt="Item customization screen with S/M/L size selector, quantity stepper, and live price" />
  <img src="docs/showroom/cart.jpg" width="25%" alt="Order cart with line-item steppers, delivery fee breakdown, and checkout button" />
  <img src="docs/showroom/profile.jpg" width="25%" alt="User account screen with saved payment card, address, and notification preferences" />
</p>

<p align="center">
  <sub>Top: Onboarding · Sign-in · Home discovery &amp; specials · Category menu<br/>Bottom: Size (S/M/L) &amp; quantity customization · Reactive cart summary · Account settings</sub>
</p>

---

## Features & Stack

- **Discovery to Checkout Flow:** Onboarding, authentication, category filtering, promotional carousels (`carousel_slider` + `smooth_page_indicator`), size/quantity customization, and live subtotal + delivery calculation.
- **Type-Safe Asset Pipeline:** Uses `build_runner` + `flutter_gen_runner` (`lib/gen/`) so illustrations, icons, and fonts are referenced at compile time without string typos.
- **Persistent Local Session:** Cart state and user session persisted locally via `GetStorage`.

| Concern | Packages |
| :--- | :--- |
| **Core & State** | Flutter 3.2+ · Dart · `get 4.6` · `get_storage 2.1` |
| **Networking & Codegen** | `dio 5.4` · `build_runner` · `flutter_gen_runner` |
| **UI Components** | `carousel_slider`, `smooth_page_indicator`, `flutter_svg`, `flutter_spinkit`, `iconly` |

---

## Run Locally

```bash
git clone https://github.com/Muhammad1831/pitza-mitza.git
cd pitza-mitza
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run -d chrome
flutter run -d android
```

---

## License & Contact

Released under the [MIT License](LICENSE).  
**Muhammad Saleh** — [Email](mailto:Muhammadsaleh1831@gmail.com) · [LinkedIn](https://www.linkedin.com/in/muhammad-saleh-95a80427b) · [GitHub](https://github.com/Muhammad1831)
