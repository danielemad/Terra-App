# 💎 Terra Application

Terra is a modern Flutter application specialized in jewelry shopping and customization.  
It provides users with a smooth shopping experience where they can browse jewelry collections, explore accessories, and customize products based on their preferences.

One of the core features of the app is the **Customization Screen**, where users can personalize necklaces by adding pendants or hanging accessories.  
After selecting a necklace, users can interact with multiple clickable points placed on the necklace, representing possible positions for adding pendants. Each point opens a **Bottom Sheet** containing a wide variety of pendant options, allowing the user to preview and customize the necklace in real-time.

This project was built using **Cubit (Bloc)** for state management and follows a clean, scalable project structure.


## 🚀 Features

- ✅ Authentication (Login / Signup / Logout)
- 🏠 Home Page – explore jewelry collections
- 🛍️ Shop Page – browse and discover products
- 📦 Product Details Page – full product details and add to cart
- 🛒 Cart Management – add, remove, and update quantities
- 💎 Jewelry Customization
- 🔘 Interactive necklace points for pendant placement
- 📑 Bottom Sheet selection for pendants
- ⚡ State Management using Cubit (Bloc)

---

## 🛠️ Tech Stack

- **Flutter**
- **Dart**
- **Cubit (Bloc)**
- **Material Design**

---

## 📂 Project Structure

```text
lib/
│── main.dart  
│── core/            
│── data/            
│── logic/           
│── presentation/    
│   ├── auth/  
│   ├── home/  
│   ├── shop/  
│   ├── product_details/  
│   ├── cart/  
│   ├── accessories/
```

---

## 📸 Screenshots

### Application UI

<table align="center">
  <tr>
    <td><img src="https://github.com/user-attachments/assets/579f1b7d-bfea-48ab-baa9-0318b485b836" width="250"/></td>
    <td><img src="https://github.com/user-attachments/assets/d62c9b45-e681-480e-bf25-0c56425767eb" width="250"/></td>
    <td><img src="https://github.com/user-attachments/assets/e5dc35d3-ac14-407f-baad-f2ff66ccb6df" width="250"/></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/1a062405-abb0-4c23-8405-1e7599281de6" width="250"/></td>
    <td><img src="https://github.com/user-attachments/assets/a6fa364f-8d0b-4080-8c2b-801dbe90fb77" width="250"/></td>
    <td><img src="https://github.com/user-attachments/assets/5c235de8-36da-4311-8c9d-60bbc80d2e2a" width="250"/></td>
  </tr>
  <tr>
    <td colspan="3" align="center">
      <img src="https://github.com/user-attachments/assets/8142b7da-dae8-4af1-9f6d-94766835cc73" width="250"/>
    </td>
  </tr>
</table>

---

## 🎯 Customization Flow

The customization system allows users to:

- Select a necklace they like
- View multiple clickable positions on the necklace
- Tap on any position to open a bottom sheet
- Choose from a large collection of pendants
- Preview the necklace with selected pendants instantly

This feature enhances user interaction and gives a realistic customization experience.

---

## ▶️ Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/danielemad/Terra-App.git
```

### 2️⃣ Install dependencies

```bash
flutter pub get
```

### 3️⃣ Run the application

```bash
flutter run
```

---

## 🔮 Future Improvements

- Wishlist & Favorites
- Push Notifications (Firebase)
- Dark Mode support
- More advanced jewelry customization options

---

## 📬 Contact

- GitHub: https://github.com/danielemad
- LinkedIn: https://www.linkedin.com/in/daniel-emad-b554b6214