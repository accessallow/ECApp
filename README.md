# ECApp - Sanchaar ERP (Retail Edition)

A purchase, inventory and supplier management ERP built for an electronics retail store in Bhopal, India.

![PHP](https://img.shields.io/badge/PHP-5.x-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-2.1.4-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![AngularJS](https://img.shields.io/badge/AngularJS-1.3-E23237?logo=angularjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-3-7952B3?logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?logo=jquery&logoColor=white)

## Overview

ECApp is a freelance project I built and delivered between January and April 2015 for a local electronics store. It runs under the **Sanchaar ERP** brand and replaced paper registers for purchases, supplier price lists, stock tracking and the Form 49 transit paperwork that goods arriving from outside Madhya Pradesh need.

The commit history shows real client work: delivery milestones, issue lists from the customer ("Delivery 17 March, address issues slip: 15 cleared") and changes made at the client's request.

## Features

- **Product catalogue**: products, categories (AngularJS list with live search and alphabetical sorting), product variants, image attachments and a printable catalogue view.
- **Seller (supplier) management**: contact, e-mail and TIN details, plus a count of active sellers.
- **Product-seller price mapping**: which sellers supply which product and at what price, in both directions. Includes "sellers who don't yet sell this product" helpers for adding new mappings.
- **Inventory / purchase entries**: purchases linked to a product and seller, with file attachments and filters by product or seller.
- **Stock warnings**: mark products as out of stock (stock zero) and a wizard to pick a seller to reorder from.
- **Shopping lists**: build reorder lists that are sorted and printed by seller, so each seller's part can be cut off the printout.
- **Form 49 register**: records invoice, TIN, transport, bilty, vehicle, CST and Form C details for goods coming into the state.
- **Billing**: a two-stage cart (draft list, then final list) for making bills.
- **Central file upload module**: one place for attachments on products, inventory entries, sellers and Form 49 records.
- **Working-date preset**: a key-value settings store that fixes the entry date and the default seller, which speeds up bulk data entry.
- **Licence activation**: lease-based product-key activation, with an admin panel (`Pg_admin`) to generate keys.
- Keyboard shortcuts (`accesskey`) on every menu item, searchable dropdowns and DataTables grids for fast desk use.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | PHP, CodeIgniter 2.1.4 (MVC) |
| Database | MySQL (CodeIgniter Active Record plus hand-written SQL in `application/sql/`) |
| Frontend | Bootstrap 3, AngularJS 1.3, jQuery, DataTables 1.10, bootstrap-datetimepicker, jQuery searchable dropdown |
| Tooling | NetBeans project (`nbproject/`) |

## Project Structure

```
application/
  controllers/   Product, Product_category, Seller, Product_seller_mapping,
                 Inventory, StockWarning, ShoppingList, Form49, Bill,
                 FileUpload, Set, Activation, Pg_admin, Front
  core/          MY_Controller.php - base controller: session, activation check, flash helpers
  models/        one model per domain table (product, seller, inventory, form49, cart, key_value ...)
  views/         Bootstrap views grouped by module, plus a print stylesheet
  sql/           reference queries (stock-zero, seller/product joins, Form 49 joins)
assets/          Bootstrap, AngularJS, jQuery, DataTables and custom styles
system/          CodeIgniter 2.1.4 framework
```

```mermaid
flowchart LR
  UI[Bootstrap + AngularJS views] --> C[CodeIgniter controllers]
  C --> MC[MY_Controller<br/>session + activation guard]
  C --> M[Models]
  M --> DB[(MySQL)]
```

## Getting Started

**Prerequisites:** PHP 5.x (CodeIgniter 2 targets PHP 5; it will not run unchanged on PHP 8), MySQL, Apache (XAMPP/WAMP is fine).

1. Clone into your web root, for example `htdocs/ECApp`.
2. Create a MySQL database named `ecapp`. No schema dump is included in this repository, so you have to create the tables from the models.
3. Set your credentials in the `local` group of `application/config/database.php`. It is already the active group.
4. Check `URL` / `URL_X` in `application/config/constants.php` (default `http://localhost/ECApp/`).
5. Open `http://localhost/ECApp/index.php/Product`.

## Author

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
