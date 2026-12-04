# Koujina — Restaurant Management (JavaFX)

Desktop application for the restaurant *Koujina*, built in a team during the Java integrated project at ESPRIT (2024). It covers the day-to-day work of a small restaurant: menu, online shop, orders and table reservations.

![Screenshot](Screenshot/image1.png)

## Features
- **Menu & dishes**: add, edit and display dishes and products
- **Shop & cart**: browse products and build an order
- **Orders**: create orders with several lines, export to **PDF** (iText)
- **Table reservations**: choose a date and time, the customer gets a confirmation **e-mail** (JavaMail)
- Modern UI with **JFoenix** components

## Stack
Java · JavaFX (FXML) · JFoenix · MySQL (JDBC) · iText PDF · JavaMail

## Architecture
```
src/
├── entities/     Plat, Menu, Produit, Commande, CommandeLine, Reservation
├── services/     CRUD services (IService interface + JDBC implementations)
├── Controller/   JavaFX controllers
├── views/        FXML screens
└── utils/        DB connection, mailer
```

## Run it
1. Create the MySQL database with `sql.txt`
2. Set your DB and SMTP credentials in environment variables (`DB_URL`, `DB_USER`, `DB_PASSWORD`, `MAIL_USER`, `MAIL_APP_PASSWORD`)
3. Add the libraries (JavaFX, JFoenix, MySQL connector, iText, JavaMail) and run `Main.MainJavaFX`

## Screenshots
| | |
|---|---|
| ![](Screenshot/image2.PNG) | ![](Screenshot/image3.PNG) |
