# Pet Shop

A pet shop web application with two parts: an **admin panel**, where pets and categories are managed, and a **shop**, where customers browse pets, save them to a wishlist and buy them. This repository is the **shop**.

## Related repositories

- Shop (this repo): https://github.com/khato21/pet-shop-frontend
- Admin panel: https://github.com/khato21/pet-shop
- WebSocket server: https://github.com/khato21/pet-shop-websocket

## Features

### Admin panel ([separate repository](https://github.com/khato21/pet-shop))

- Create, read, update and delete **pets** (name, price in USD and GEL, description, popularity, stock)
- Create, read, update and delete **categories**
- Add pets to categories and remove them

### Shop

- **Home page** with a slider of popular pets and an About Us section
- Pages for all pets and all categories, each with a detail page
- **Cart** with quantity control; the maximum quantity is limited by the pet's stock
- **Checkout** with a "Buy now" button (purchase simulation): it clears the cart and reduces the stock
- **Wishlist** saved in localStorage; single pets or the whole list can be moved to the cart (pets out of stock are not added, and an error notification is shown)
- Prices converted between GEL and USD with the Bank of Georgia API

## Extra features (beyond the assignment)

1. **Two-way real-time sync with WebSocket.** Changes made in the admin panel already appeared in the shop instantly, but sales in the shop showed up in the admin panel only after a page refresh. I added a WebSocket connection, so stock and sales are now updated on both sides without refreshing.
2. **Dynamic popular-pets slider.** The assignment required a slider with 5 popular pets. Without changing that rule, I made the slider show the best-selling pets among the popular ones and update as sales change, so it doesn't always show the same pets.

## Tech stack

- React
- TypeScript
- Redux (cart and wishlist state)
- CSS Modules (shop)
- styled-components (admin panel)
- Swiper (slider)
- react-toastify (notifications)
- localStorage (wishlist)
- REST API
- WebSocket
- Bank of Georgia API (currency conversion)

## Getting started

```bash
npm install
npm run dev
```

The API server and the WebSocket server need to be running as well (see the repositories above).

## Screenshots

<!-- Add screenshots here -->
