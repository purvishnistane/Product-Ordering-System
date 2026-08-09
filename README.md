# Smart Product Ordering System

A console-based Java and MySQL project for product ordering, shared carts, order checkout, wallet/payment handling, bill splitting, reports, custom data structures, DBMS triggers/functions/procedures, and file-based invoice/activity logging.

## Technology

- Java 17+
- JDBC
- MySQL 8+
- Console-based application
- DAO pattern
- OOP principles
- Custom data structures
- PreparedStatement-based database access

## Main Features

### User Roles

- Admin
- Merchant
- Customer

### Admin

- View users
- View merchants
- View products
- View orders
- Manage categories
- Block/unblock merchants
- View reports using stored procedure fallback

### Merchant

- Register/login
- Add/update/delete products
- Search own products
- Update stock/price/discount
- View own orders
- View expiring/low-stock products

### Customer

- Register/login
- Browse/search/filter products
- Create multiple carts
- Join shared carts
- Add/remove/update cart items
- Undo last cart operation
- Checkout
- Payment menu
- View previous orders/payment history

### Payment Module

Supported payment methods:

1. UPI
2. Wallet
3. Credit/Debit Card
4. Cash on Delivery

Payment features:

- Transaction ID generation
- Wallet balance
- Wallet top-up through UPI
- Wallet transaction history
- COD pending payment that becomes successful after one minute when payment module is accessed
- Shared-cart split payment per member

### File Generation

The application generates runtime text files:

```text
user_files/
invoices/
```

These folders are ignored by Git because they are runtime-generated.

## Database Setup

Run the main SQL file first:

```bash
mysql -u root -p < sql/ProductOrderingSystem_All_In_One.sql
```

Optional: insert bulk test data:

```bash
mysql -u root -p < sql/ProductOrderingSystem_Bulk_Seed_50_60.sql
```

## Database Connection

The connection is created once in:

```text
src/main/java/main/Main.java
```

Update these values according to your local MySQL setup:

```java
String url = "jdbc:mysql://localhost:3306/ProductOrderingSystem?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC";
String user = "root";
String password = "root";
```

## How to Run in IntelliJ IDEA

1. Open the project folder.
2. Mark this folder as Sources Root:

```text
src/main/java
```

3. Add MySQL Connector/J jar as dependency.
4. Set Project SDK to JDK 17 or above.
5. Run main class:

```text
main.Main
```

## Manual Compile and Run on Windows

From the project root:

```cmd
javac -cp "C:\path\to\mysql-connector-j-9.3.0.jar" -d out src\main\java\dao\*.java src\main\java\datastructure\*.java src\main\java\exception\*.java src\main\java\model\*.java src\main\java\payment\*.java src\main\java\service\*.java src\main\java\util\*.java src\main\java\main\*.java
```

Run:

```cmd
java -cp "out;C:\path\to\mysql-connector-j-9.3.0.jar" main.Main
```

## Sample Login Data

If you run `ProductOrderingSystem_All_In_One.sql`, sample users are created.

Example admin:

```text
Email: admin@smartorders.com
Password: admin123
```

If you run the bulk seed file, sample admin users include:

```text
Purvish
Swapnil
Nyasa
Password: Test@123
```

## Project Structure

```text
smart-product-ordering-system/
├── sql/
│   ├── ProductOrderingSystem_All_In_One.sql
│   └── ProductOrderingSystem_Bulk_Seed_50_60.sql
└── src/main/java/
    ├── dao/
    ├── datastructure/
    ├── exception/
    ├── main/
    ├── model/
    ├── payment/
    ├── service/
    └── util/
```

## Git Notes

Do not commit generated folders:

```text
out/
user_files/
invoices/
```

They are ignored using `.gitignore`.
