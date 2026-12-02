# King Kicks: Sneaker E-commerce Website

A sneaker store built with **HTML, CSS, PHP and MySQL**, running locally on Laragon. Team project for *Software Engineering* (Year 2, TU Dublin) with **Luke Douglas, Favour Godson and Nathan Lynch**. Built for the premise of selling hard-to-get sneakers in Europe.


## Features

- Browse by brand (Nike, Jordan, New Balance, Yeezy), plus *new* and *sale* pages
- Individual product pages with **size selection and a stock check** before adding to cart
- **Session-based shopping cart** built with PHP classes (`Cart`, `ShoeProduct`)
- User **sign-up and login**, with passwords hashed using bcrypt (`password_hash` / `password_verify`)
- Products loaded from a MySQL database with prepared statements

## Run it locally

1. Install [Laragon](https://laragon.org/) (or any PHP + MySQL stack) and copy `src/` into its web root.
2. Create a MySQL database and the tables the code uses (`products`, plus a `users` table with `id`, `username`, `email`, `password`).
3. Copy `src/DBconfig.example.php` to `src/DBconfig.php` and fill in your database details.
4. Open `homepage.php` in your browser.

## Project status

This is a coursework prototype and not production-ready:

- Checkout, order management and the admin stock panel were designed (see `database/kingkicks_design_schema.sql`) but are not implemented in this version.
- The design schema in `database/` is an early plan, so it doesn't exactly match the tables the final code reads.
- Product pages are copied per shoe (`shoe1.php` to `shoe8.php`, `yshoe1.php` to `yshoe8.php`), so a single template page would be the first thing to refactor.

## Tech

PHP · MySQL · HTML · CSS · JavaScript · Laragon
