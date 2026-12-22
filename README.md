<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Kopikita: coffee shop ordering app with rewards

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

Kopikita is a full coffee shop ordering flow. Customers sign in, browse coffees by category, customise size, milk and extra shots, check out with an address and payment method, track the order and collect reward points.

**Product form:** a mobile app for Android and iOS with a dark theme. It is a UI study with sample data kept in memory, not a real store.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |
|---|
| <img src="https://i.postimg.cc/nzC799GQ/Screenshot-2023-06-26-at-07-10-10.png" alt="Kopikita 1" width="200" /> |

## Background

Coffee orders are full of small choices that change the price. This project keeps those choices, the cart and the order history in one Provider so every screen shows the same totals.

## Features

**Account**
- Login, register, forgot password and logout.
- Profile editing.

**Ordering**
- Home catalogue with category tabs and search.
- Coffee detail with size, milk type and extra shots.
- Cart with quantities and running totals.
- Checkout with delivery address and payment method, then order success and tracking.

**Loyalty**
- Reward points, favourites and order history.
- Notifications, FAQ and about pages.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter pages"]
    S --> P["CoffeeShopProvider<br/>cart, orders, points"]
    P --> D["Sample data in memory"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| State management | Provider |
| Interface | Google Fonts |
| Animation | flutter_sequence_animation, Lottie |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/kopikita.git
cd kopikita
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
