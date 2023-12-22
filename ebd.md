# EBD

# EBD: Database Specification Component

> Project vision.
> Revogue empowers users to breathe new life into their wardrobe treasures, while cultivating a community where fashion is sustainable. It's about reimagining the lifecycle of fashion, where your garments become the catalyst for incredible second-hand discoveries.

## A4: Conceptual Data Model

> This artifact provides the data modelling of the platform through a UML class diagram. It includes entities and their relationships with each other, as well as any additional restrictions needed.
> 

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.
For each class, the attributes, associations and constraints are included in the class diagram.
> 

![Figure 1: UML Class Diagram](images/ReVogueRelationalUML.svg)

    Figure 1: UML Class Diagram

### 2. Additional Business Rules

> Additional business rules are represented as UML notes in the Class Diagram.
> 

## A5: Relational Schema, validation and schema refinement

> This artifact contains the Relation Schema in order to represent the data to be introduced into the database and describe how the data is structured in tables.
> 

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.
> 
> 
> Relation schemas are specified in the compact notation:
> 

| Relation reference | Relation Compact Notation |
| --- | --- |
| R01 | User (<ins>id</ins>, username **UK NN**, display_name **NN**, email **UK** **NN**, profile_image_path, bio, creation_date **NN** **DF** Today **CK** creation_date ≤ Today, account_status **NN** **DF** needs_confirmation, password) |
| R02 | Product (<ins>id</ins>, slug **UK** **NN**, name **NN**, description, price **NN** **CK** price ≥ 0, creation_date **NN** **DF** Today **CK** creation_date ≤ Today, image_paths **NN** **CK** length ≥ 1, soldBy→User) |
| R03 | Order (<ins>id</ins>, creation_date **NN** **DF** Today **CK** creation_date ≤ Today, status **NN** **CK** status IN OrderStatus) |
| R04 | Attributes(<ins>text</ins> **NN**, <ins>value</ins> **NN**) |
| R05 | ProductAtributes(<ins>product_id</ins> → Product **NN**, <ins>key</ins> → Attribute **NN**, value **NN**) |
| R06 | FederatedAuthentication(<ins>provider</ins>, refresh_token **NN**, access_token **NN**, <ins>user</ins>→User **NN**) |
| R07 | Message(<ins>id</ins>, sent_date **NN** **DF** Today **CK** sent_date ≤ Today, message_type **NN** **CK** message_type IN MessageType, message_content, image_path, bargain_status, proposed_price, from→User **NN**, to→User **NN**, subject→Product **NN**) |
| R08 | Voucher(<ins>code</ins>, belongs_user→User **NN**, product→Product **NN**, bargain→Message **NN**) |
| R09 | Review(<ins>id</ins>, order_id→Order **NN**, reviewer→User **NN**, reviewed→User **NN**, stars **NN**, description, image_paths **NN** **CK** length ≥ 1) |
| R10 | Report(<ins>id</ins>, reason **NN**, creation_date **NN** **CK** creation_date ≤ Today, is_closed **NN** **DF** false, admin→Admin, report_type **NN** **CK** report_type IN ReportType, reporter→User **NN**, reported→User, product→Product, message→Message) |
| R11 | Notification(<ins>id</ins>, creation_date **NN** **DF** today **CK** ≤ today, read **NN** **DF** false, dismissed **NN** **DF** false, notification_type **NN**, order_id→Order, wishlist_product → Product, cart_product→Product, review→Review, message→Message, belongs_to→User **NN**) |
| R12 | ProductWishlist(<ins>user</ins>→User **NN**, <ins>product</ins>→Product **NN**) |
| R13 | CartProduct(<ins>user</ins>→User **NN**, <ins>product</ins>→Product **NN**, applied_voucher → Voucher) |
| R14 | Admin(<ins>id</ins>, email **UK** **NN**, profile_image_path, creation_date **NN** **DF** Today **CK** creation_date ≤ Today, password) |
| R15 | OrderProduct(<ins>product</ins>→Product **UK** **NN**, <ins>order</ins>→Order **NN**, discount **NN** **DF** 0 **CK** discount ≥ 0) |
| R16 | Payout(<ins>id</ins>, payout_date **NN** **CK** payout_date ≤ Today, tax **NN** **CK** 0 ≤ tax ≤ 1, user→User) |

Label:

- **UK**= UNIQUE KEY
- **NN** = NOT NULL
- **DF** = DEFAULT
- **CK** = CHECK.

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:
> 

| Domain Name | Domain Specification |
| --- | --- |
| Today | DATE DEFAULT CURRENT_DATE |
| Priority | ENUM ('High', 'Medium', 'Low') |
| ReportType | ENUM (’user’, ‘product’, ‘message’) |
| MessageType | ENUM (’bargain’, ‘text’) |
| AccountStatus | ENUM (’needsConfirmation’, ‘active’, ‘banned’) |
| BargainStatus | ENUM (’pending’, ‘rejected’, ‘accepted’) |
| NotificationType | ENUM (’wishlist’, ‘cart’. ‘orderStatus’, ‘review’, ‘message’) |
| OrderStatus | ENUM (’pendingPayment’, ‘requestCancellation’, ‘cancelled’, ‘pendingShipment’, ‘shipped’, ‘received’) |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.
> 

| TABLE R01 | User |
| --- | --- |
| Keys | {id} |
| Functional Dependencies: |  |
| FD0101 | {id} → {email, username, displayName, profileImagePath, bio, creationDate,password, accountStatus}  |
| Normal Form | BCNF |

| TABLE R02 | Product |
| --- | --- |
| Keys | {id} |
| Functional 
Dependencies: |  |
| FD0201 | {id} →{slug,name, description, price, creationDate, imagePaths, soldBy} |
| FD0202 |  |
| Normal Form | BCNF |

| TABLE R03 | Order |
| --- | --- |
| Keys | { id } |
| Functional
Dependencies |  |
| FD0301 | {id} → {creationDate, status} |
| Normal Form | BCNF |

| TABLE R04 | Attributes |
| --- | --- |
| Keys | {text}, {values} |
| Functional
Dependencies: |  |
| Normal Form | BCNF |

| TABLE R05 | ProductAttributes |
| --- | --- |
| Keys | {productID},{text} |
| Functional
Dependencies: |  |
| FD0501 | {productID, key} → {value} |
| Normal Form | BCNF |

| TABLE R06 | FederatedAuthentication |
| --- | --- |
| Keys | {provider},{user} |
| Functional
Dependencies: |  |
| FD0601 | {provider, user} → {refreshToken, accessToken} |
| Normal Form | BCNF |

| TABLE R07 | Message |
| --- | --- |
| Keys | {id} |
| Functional
Dependencies: |  |
| FD0701 | {id} → {sentDate, messageType, messageContent, imagePath, bargainStatus, proposedPrice, from, to, subject} |
| Normal Form | BCNF |

| TABLE R08 | Voucher |
| --- | --- |
| Keys | {code} |
| Functional
Dependencies: |  |
| FD0801 | {code} → {belongs_user, product, bargain} |
| Normal Form | BCNF |

| TABLE R09 | Review |
| --- | --- |
| Keys | {id} |
| Functional
Dependencies: |  |
| FD0901 | {id} → {orderId, reviewer, reviewed, stars, description, imagePaths) |
| Normal Form  | BCNF |

| TABLE R10 | Report |
| --- | --- |
| Keys | {id} |
| Functional
Dependencies: |  |
| FD1001 | {id} → {reason, creationDate, isClosed, admin, reportType, reporter, reported, product, message} |
| Normal Form | BCNF |

| TABLE R11 | Notification |
| --- | --- |
| Keys | {id} |
| Functional
Dependencies: |  |
| FD1101 | {id}→ {creationDate, read, dismissed, notificationType, orderId, wishlistProduct, cartProduct, review, message, belongsTo} |
| Normal Form | BCNF |

| TABLE R12 | ProductWishlist |
| --- | --- |
| Keys | {user},{product} |
| Functional
Dependencies: |  |
| Normal Form | BCNF |

| TABLE R13 | CartProduct |
| --- | --- |
| Keys | {user},{product} |
| Functional
Dependencies: |  |
| FD1301 | {user, product} → {AppliedVoucher} |
| Normal Form | BCNF |

| TABLE R14 | Admin |
| --- | --- |
| Keys | {id} |
| Functional
Dependencies: |  |
| FD1401  | {id} → {email, profileImagePath,creationDate, password} |
| Normal Form | BCNF |

| TABLE R15 | OrderProduct |
| --- | --- |
| Keys | {product},{order} |
| Functional
Dependencies: |  |
| FD1501  | {product, order}→{discount}
 |
| Normal Form | BCNF |

| TABLE R16 | Payout |
| --- | --- |
| Keys | {id} |
| Functional
Dependencies: |  |
| FD1601  | {id}→{payoutDate,tax, user}
 |
| Normal Form | BCNF |

> If necessary, description of the changes necessary to convert the schema to BCNF.
> 
> 
> Justification of the BCNF.
> 

## A6: Indexes, triggers, transactions and database population

> This artifact encompasses the physical schema of the database, the specifics regarding index identification and characterization, the support of data integrity rules through triggers, and the establishment of user-defined functions within the database.
> 
> 
> Moreover, it provides a comprehensive view of the database transactions required to maintain data integrity when concurrent accesses occur. For each transaction, it explicitly outlines and justifies the chosen isolation level.
> 
> The artifact also incorporates the workload of the database and offers a full database creation script, inclusive of all SQL commands necessary to define integrity constraints, indexes, and triggers. Lastly, it includes a separate script with INSERT statements for populating the database.
> 

### 1. Database Workload

> A study of the predicted system load (database load).
Estimate of tuples at each relation.
> 

| Relation reference | Relation Name | Order of magnitude | Estimated growth |
| --- | --- | --- | --- |
| R01 | User | 10k | 100/day |
| R02 | Product | 10k | 100/day |
| R03 | Order | 1k | 50/day |
| R04 | Attributes | 100 | 10/month |
| R05 | ProductAttributes | 100k | 100/day |
| R06 | FederatedAuthentication | 10k | 50/day |
| R07 | Message | 100k | 1k/day |
| R08 | Voucher | 1k | 10/day |
| R09 | Review | 1k | 25/day |
| R10 | Report | 100 | 10/day |
| R11 | Notification | 100k | 100/day |
| R12 | ProductWishlist | 100k | 1k/day |
| R13 | CartProduct | 1k | 50/day |
| R14 | Admin | 10 | 1/month |
| R15 | OrderProduct | 10k | 50/day |
| R16 | Payout | 1k | 10/day |

### 2. Proposed Indices

### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.
> 

| Index | IDX01 |
| --- | --- |
| Relation | Notification |
| Attribute | belongsTo |
| Type | Hash |
| Cardinality | low |
| Clustering | None |
| Justification | This index serves a valuable purpose as it allows users to easily retrieve all their notifications, which are associated with a particular user. Consequently, there will be frequent searches conducted on this attribute. |

### SQL Code

```sql
CREATE INDEX notification_search_index ON Notifications USING hash(belongsTo);
```

| Index | IDX02 |
| --- | --- |
| Relation | ProductWishlist |
| Attribute | belongsTo |
| Type | Hash |
| Cardinality | low |
| Clustering | None |
| Justification | Given the high frequency at which users will desire to access their wishlist, this index will facilitate frequent and convenient access to it. |

### SQL Code

```sql
CREATE INDEX product_wishlist_user_search_index ON ProductWishlist USING hash(belongsTo);
```

| Index | IDX03 |
| --- | --- |
| Relation | Messages |
| Attribute | fromUser, toUser, subjectProduct |
| Type | Btree |
| Cardinality | medium |
| Clustering | None |
| Justification | Since messages are going to be queried frequently, it makes sense to add an index to speed up that search on a specific product. |

### SQL Code

```sql
CREATE INDEX message_thread_search_index ON Messages USING btree(fromUser, toUser, subjectProduct);
```

### 2.2. Full-text Search Indices

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.
> 

| Index | IDX01 |
| --- | --- |
| Relation | Products |
| Attribute | name, description, productattributes.value (not a value from this table) |
| Type | GIN |
| Clustering | None |
| Justification | The products table is very large. Several users will want to frequently search products based on their name, description or the value of the attributes. To provide with a better user experience when searching, we use Full Text Search to get a more consistent query. The index type is GIN, since these fields are not expected to change often, if at all. |

### SQL Code

```sql
ALTER TABLE Products ADD COLUMN fts_search TSVECTOR;

CREATE OR REPLACE FUNCTION product_fts_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.fts_search = (
            setweight(to_tsvector('english', NEW.name), 'A') ||
            setweight(to_tsvector('english',
                        coalesce(string_agg((SELECT value from ProductAttributes where product=NEW.id), ''), ' ')), 'B') ||
            setweight(to_tsvector('english', coalesce(NEW.description, '')), 'C')
            );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name OR NEW.description <> OLD.description) THEN
            NEW.fts_search = (
                setweight(to_tsvector('english', NEW.name), 'A') ||
                setweight(to_tsvector('english',
                        coalesce(string_agg((SELECT value from ProductAttributes where product=NEW.id), ''), ' ')), 'B') ||
                setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'C')
                );
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS product_search ON Products;
CREATE TRIGGER product_search BEFORE INSERT OR UPDATE ON Products
    FOR EACH ROW EXECUTE PROCEDURE product_fts_update();

CREATE OR REPLACE FUNCTION product_attributes_update() RETURNS TRIGGER AS $$
BEGIN
    UPDATE Products SET fts_search=(
        setweight(to_tsvector('english', (SELECT name FROM Products where id=NEW.product)), 'A') ||
        setweight(to_tsvector('english',
                    coalesce((SELECT string_agg(value, ' ') FROM ProductAttributes WHERE product=NEW.product GROUP BY product), '')), 'B') ||
        setweight(to_tsvector('english', coalesce((SELECT description FROM Products where id=NEW.product), '')), 'C'))
        WHERE id=NEW.product;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS product_attributes_search ON ProductAttributes;
CREATE TRIGGER product_attributes_search AFTER INSERT OR DELETE ON ProductAttributes
    FOR EACH ROW EXECUTE PROCEDURE product_attributes_update();

CREATE INDEX product_search ON Products USING GIN(fts_search);

```

### 3. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.
> 

| Trigger | TRIGGER01 |
| --- | --- |
| Description | This trigger validates the inserted voucher to determine its authenticity. This involves checking if the message containing the bargain offer has been accepted. |

### SQL Code

```sql
CREATE OR REPLACE FUNCTION has_accepted_bargain() RETURNS TRIGGER AS $$
BEGIN
   IF (SELECT bargainStatus FROM Messages WHERE id=NEW.bargainMessage) <> 'accepted' THEN
        RAISE EXCEPTION 'Invalid bargain message status...';
   end if;
   RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS voucher_has_accepted_bargain ON Vouchers;
CREATE TRIGGER voucher_has_accepted_bargain BEFORE INSERT OR UPDATE ON Vouchers
    FOR EACH ROW EXECUTE PROCEDURE has_accepted
```

---

| Trigger | TRIGGER02 |
| --- | --- |
| Description | This trigger verifies if the voucher applied to the cart truly belongs to the user. |

### SQL Code

```sql
CREATE OR REPLACE FUNCTION voucher_belongs_to_user() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT belongsToUser FROM Vouchers WHERE code=NEW.appliedVoucher) <> NEW.belongsToUser THEN
        RAISE EXCEPTION 'Voucher doesnt belong to current user...';
    end if;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;
DROP TRIGGER IF EXISTS cart_voucher_validity ON CartProduct;
CREATE TRIGGER cart_voucher_validity BEFORE INSERT OR UPDATE ON CartProduct
    FOR EACH ROW EXECUTE PROCEDURE voucher_belongs_
```

---

| Trigger | TRIGGER03 |
| --- | --- |
| Description | This trigger ensures that if a product has been placed in multiple orders, only one of those orders is active while the others have been canceled. |

### SQL Code

```sql
CREATE OR REPLACE FUNCTION order_product_unique_if_not_cancelled() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM OrderProduct op JOIN Orders O on O.id = op.orderId WHERE O.status <> 'cancelled'
                                                                                  AND op.product=NEW.product) <> 0 THEN
        RAISE EXCEPTION 'Product has already a active order';
    end if;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;
DROP TRIGGER IF EXISTS order_product_validity ON OrderProduct;
CREATE TRIGGER order_product_validity BEFORE INSERT OR UPDATE ON OrderProduct
    FOR EACH ROW EXECUTE PROCEDURE order_product_unique_if_not_c
```

---

| Trigger | TRIGGER04 |
| --- | --- |
| Description | This trigger checks whether the user has added the product to either their wishlist or their cart. |

### SQL Code

```sql
CREATE OR REPLACE FUNCTION notification_wishlist_cart_valid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.type = 'wishlist' AND (SELECT COUNT(*) FROM ProductWishlist WHERE product=NEW.wishlistProduct AND belongsTo=NEW.belongsTo) <> 1 THEN
        RAISE EXCEPTION 'User doesnt have product in his wishlist...';
    END IF;
    IF NEW.type = 'cart' AND (SELECT COUNT(*) FROM CartProduct WHERE product=NEW.wishlistProduct AND belongsTo=NEW.belongsTo) <> 1 THEN
        RAISE EXCEPTION 'User doesnt have product in his cart...';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS notification_wishlist_cart_validity ON Notifications;
CREATE TRIGGER notification_wishlist_cart_validity BEFORE INSERT OR UPDATE ON Notifications
    FOR EACH ROW EXECUTE PROCEDURE notification_wishlist_cart_valid();
```

| Trigger | TRIGGER05 |
| --- | --- |
| Description | Confirms whether the order linked to the review has been successfully delivered to its destination in order to create/edit the review. |

```sql
CREATE OR REPLACE FUNCTION review_check_if_order_is_received() RETURNS TRIGGER AS $$
BEGIN

    IF (SELECT status FROM Orders WHERE id=NEW.reviewedOrder) <> 'received' THEN
        RAISE EXCEPTION 'Order has not been received therefore it couldnt create a review';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS review_check_order_validity ON Reviews;
CREATE TRIGGER review_check_order_validity BEFORE INSERT OR UPDATE ON Reviews
    FOR EACH ROW EXECUTE PROCEDURE review_check_if_order_is_received();
```

---

| Trigger | TRIGGER06 |
| --- | --- |
| Description | Verifies if the product has already been sold and only allows bargains if the product is available. If the order was cancelled it is considered available to purchase. |

### SQL Code

```sql
CREATE OR REPLACE FUNCTION bargain_message_order_validity() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM OrderProduct WHERE product=NEW.subjectProduct) = 0 THEN
        RETURN NEW;
    END IF;
    IF (SELECT COUNT(*) FROM OrderProduct op JOIN Orders O on O.id = op.orderId WHERE op.product=NEW.subjectProduct AND O.status <> 'cancelled') = 0 THEN
        RETURN NEW;
    END IF;
    RAISE EXCEPTION 'Product has pending or delivered order, so we cant create/edit a bargain';
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS bargain_message_order_status_validity ON Messages;
CREATE TRIGGER bargain_message_order_status_validity BEFORE INSERT OR UPDATE ON Messages
    FOR EACH ROW EXECUTE PROCEDURE bargain_message_order_validity();
```

---

| Trigger | TRIGGER07 |
| --- | --- |
| Description | Verifies if a bargain proposed price is lower than the current product price.  |

### SQL Code

```sql
CREATE OR REPLACE FUNCTION bargain_message_price_validity() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT price FROM Products WHERE id=NEW.subjectProduct) <= NEW.proposedPrice THEN
        RAISE EXCEPTION 'You cant bargain a higher price than the current price of the product';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS bargain_message_price_valid ON Messages;
CREATE TRIGGER bargain_message_priceV_valid BEFORE INSERT OR UPDATE ON Messages
    FOR EACH ROW EXECUTE PROCEDURE bargain_message_price_validity();
```

### 4. Transactions

> Transactions needed to assure the integrity of the data.
> 

| TSX101 | Insert order transaction |
| --- | --- |
| Isolation level | Serializable Read Write |
| Justification | We need to conduct this transaction to ensure that each purchase is processed individually, and that relevant information is updated prior to any other actions that may impact it. In the event of an error, such as failing to insert a new order into the Order or OrderProduct table, a ROLLBACK operation will be initiated. The number of inserts in the OrderProduct table varies depending on the quantity of different products being inserted. To maintain the orderId and product in case of concurrent transactions, we employ a serializable isolation level. It’s also serialized, since it can’t run in parallel. Otherwise you can get two purchases to the same product. |

### Complete SQL Code

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ WRITE;

--- Insert Order
INSERT INTO Orders (id, creationDate, status) VALUES ($id, $creationDate, $status);

--- Insert association OrderProduct
INSERT INTO OrderProduct (product, orderId, discount) VALUES ($id, $creationDate, $discount);
END TRANSACTION ;
```

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
> 
> The complete code of each script must be included in the group's git repository and links added here.
> 

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.
> 

```sql
SET search_path TO lbaw23107;

DROP TABLE IF EXISTS
    Users,
    Products,
    Orders,
    Attributes,
    ProductAttributes,
    FederatedAuthentications,
    Messages,
    Vouchers,
    Reviews,
    Reports,
    Notifications,
    ProductWishlist,
    CartProduct,
    Admins,
    OrderProduct,
    Payouts CASCADE;

DROP TYPE IF EXISTS
    AccountStatus, OrderStatus, MessageType, BargainStatus, ReportType, NotificationType;

CREATE TYPE AccountStatus AS ENUM('needsConfirmation', 'active', 'banned');
CREATE TYPE OrderStatus AS ENUM(
    'pendingPayment', 'requestCancellation', 'cancelled', 'pendingShipment', 'shipped', 'received'
);
CREATE TYPE MessageType AS ENUM(
  'bargain',
  'text'
);
CREATE TYPE BargainStatus AS ENUM(
  'pending',
  'rejected',
  'accepted'
);

CREATE TYPE ReportType AS ENUM (
    'user',
    'product',
    'message'
);

CREATE TYPE NotificationType AS ENUM (
    'wishlist',
    'cart',
    'orderStatus',
    'review',
    'message'
);

CREATE TABLE Users(
    id INT PRIMARY KEY NOT NULL,
    username TEXT UNIQUE NOT NULL,
    displayName TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    profileImagePath TEXT,
    bio TEXT,
    password TEXT,
    creationDate TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK ( creationDate <= CURRENT_TIMESTAMP ),
    settings JSON NOT NULL,
    accountStatus AccountStatus NOT NULL DEFAULT 'needsConfirmation'::AccountStatus
);

CREATE TABLE FederatedAuthentications(
  provider TEXT NOT NULL,
  refreshToken TEXT NOT NULL,
  accessToken TEXT NOT NULL,
  userId int NOT NULL,
  PRIMARY KEY (provider, userId),
  FOREIGN KEY (userId) REFERENCES Users(id) ON DELETE CASCADE
);

CREATE TABLE Products(
    id INT PRIMARY KEY NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    price NUMERIC NOT NULL CHECK ( price >= 0 ),
    creationDate TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK ( creationDate <= CURRENT_TIMESTAMP ),
    imagePaths TEXT[] check ( array_length(imagePaths, 1) >= 1 ),
    soldBy INT,
    FOREIGN KEY (soldBy) REFERENCES Users(id) ON DELETE SET NULL
);

CREATE TABLE Attributes(
    key TEXT NOT NULL,
    value TEXT NOT NULL,
    PRIMARY KEY (key, value)
);

CREATE TABLE ProductAttributes(
  product INT NOT NULL,
  key TEXT NOT NULL,
  value TEXT NOT NULL,
  PRIMARY KEY (product, key),
  FOREIGN KEY (product) REFERENCES Products(id) ON DELETE CASCADE,
  FOREIGN KEY (key, value) REFERENCES Attributes(key, value) ON DELETE CASCADE
);

CREATE TABLE Orders(
    id INT PRIMARY KEY,
    creationDate TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK ( creationDate <= CURRENT_TIMESTAMP ),
    status OrderStatus
);

CREATE TABLE Messages(
    id INT PRIMARY KEY,
    sentDate TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK ( sentDate <= CURRENT_TIMESTAMP ),
    messageType MessageType NOT NULL,
    textContent TEXT,
    imagePath TEXT,
    proposedPrice NUMERIC,
    bargainStatus BargainStatus,
    fromUser INT,
    toUser INT,
    subjectProduct INT,
    FOREIGN KEY (fromUser) REFERENCES Users(id) ON DELETE SET NULL,
    FOREIGN KEY (toUser) REFERENCES Users(id) ON DELETE SET NULL,
    FOREIGN KEY (subjectProduct) REFERENCES Products(id) ON DELETE SET NULL,
    CHECK ((messageType = 'text' AND
            (textContent IS NOT NULL OR imagePath IS NOT NULL)) OR
           (messageType = 'bargain' AND
            (bargainStatus IS NOT NULL AND proposedPrice IS NOT NULL AND proposedPrice >= 0))
        )
);

CREATE TABLE Vouchers(
    code TEXT PRIMARY KEY,
    belongsTo INT NOT NULL,
    product INT NOT NULL,
    bargainMessage INT NOT NULL,
    FOREIGN KEY (belongsTo) REFERENCES Users(id) ON DELETE CASCADE,
    FOREIGN KEY (product) REFERENCES Products(id) ON DELETE CASCADE,
    FOREIGN KEY (bargainMessage) REFERENCES Messages(id) ON DELETE CASCADE
);

CREATE TABLE Reviews(
    id INT PRIMARY KEY,
    stars NUMERIC NOT NULL CHECK ( stars >= 0 AND stars <= 5 ),
    description TEXT,
    imagePaths TEXT[] NOT NULL CHECK (array_length(imagePaths, 1) >= 1),
    reviewedOrder INT NOT NULL,
    reviewer INT NOT NULL,
    reviewed INT NOT NULL,
    FOREIGN KEY (reviewedOrder) REFERENCES Orders(id) ON DELETE CASCADE,
    FOREIGN KEY (reviewed) REFERENCES Users(id) ON DELETE CASCADE,
    FOREIGN KEY (reviewed) REFERENCES Users(id) ON DELETE CASCADE
);

CREATE TABLE Admins(
    id INT PRIMARY KEY NOT NULL,
    email TEXT UNIQUE NOT NULL,
    profileImagePath TEXT,
    creationDate TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK ( creationDate <= CURRENT_TIMESTAMP ),
    password TEXT
);

CREATE TABLE Reports(
    id INT PRIMARY KEY NOT NULL,
    type ReportType NOT NULL,
    creationDate TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK ( creationDate <= CURRENT_TIMESTAMP ),
    isClosed BOOLEAN NOT NULL DEFAULT FALSE,
    closedBy INT,
    reporter INT,
    reported INT,
    product INT,
    message INT,
    FOREIGN KEY (closedBy) REFERENCES Admins(id) ON DELETE SET NULL,
    FOREIGN KEY (reporter) REFERENCES Users(id) ON DELETE SET NULL,
    FOREIGN KEY (reported) REFERENCES Users(id) ON DELETE SET NULL,
    FOREIGN KEY (product) REFERENCES Products(id) ON DELETE SET NULL,
    FOREIGN KEY (message) REFERENCES Messages(id) ON DELETE SET NULL,
    CHECK ( (type = 'message' AND message IS NOT NULL) OR
            (type = 'user' AND reported IS NOT NULL) OR
            (type = 'product' AND product IS NOT NULL) )
);

CREATE TABLE Notifications(
    id INT PRIMARY KEY,
    creationDate TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK ( creationDate <= CURRENT_TIMESTAMP ),
    read BOOLEAN NOT NULL DEFAULT FALSE,
    dismissed BOOLEAN NOT NULL DEFAULT FALSE,
    type NotificationType NOT NULL,
    belongsTo INT NOT NULL,
    orderId INT,
    wishlistProduct INT,
    cartProduct INT,
    review INT,
    message INTEGER,
    FOREIGN KEY (belongsTo) REFERENCES Users(id) ON DELETE CASCADE,
    FOREIGN KEY (orderId) REFERENCES Orders(id) ON DELETE CASCADE,
    FOREIGN KEY (wishlistProduct) REFERENCES Products(id),
    FOREIGN KEY (cartProduct) REFERENCES Products(id),
    FOREIGN KEY (review) REFERENCES Reviews(id),
    FOREIGN KEY (message) REFERENCES  Messages(id),
    CHECK ( (type = 'orderStatus' AND orderId IS NOT NULL) OR
            (type = 'wishlist' AND wishlistProduct IS NOT NULL) OR
            (type = 'cart' AND cartProduct IS NOT NULL) OR
            (type = 'review' AND review IS NOT NULL) OR
            (type = 'message' AND message IS NOT NULL)
    )
);

CREATE TABLE ProductWishlist(
    product INT NOT NULL,
    belongsTo INT NOT NULL,
    PRIMARY KEY (product, belongsTo),
    FOREIGN KEY (product) REFERENCES Products(id) ON DELETE CASCADE,
    FOREIGN KEY (belongsTo) REFERENCES Users(id) ON DELETE CASCADE
);

CREATE TABLE CartProduct(
    product INT NOT NULL,
    belongsTo INT NOT NULL,
    appliedVoucher TEXT,
    PRIMARY KEY (product, belongsTo),
    FOREIGN KEY (product) REFERENCES Products(id) ON DELETE CASCADE,
    FOREIGN KEY (belongsTo) REFERENCES Users(id) ON DELETE CASCADE,
    FOREIGN KEY (appliedVoucher) REFERENCES Vouchers(code) ON DELETE SET NULL
);

CREATE TABLE OrderProduct(
    product INT NOT NULL,
    orderId INT NOT NULL,
    discount NUMERIC NOT NULL DEFAULT 0 check ( discount >= 0 ),
    PRIMARY KEY (product, orderId),
    FOREIGN KEY (product) REFERENCES Products(id),
    FOREIGN KEY (orderId) REFERENCES Orders(id)
);

CREATE TABLE Payouts(
    id TEXT PRIMARY KEY NOT NULL,
    creationDate DATE NOT NULL DEFAULT CURRENT_DATE CHECK ( creationDate <= CURRENT_DATE ),
    tax NUMERIC NOT NULL CHECK ( tax <= 1 AND tax >= 0 ),
    paidTo INT,
    FOREIGN KEY (paidTo) REFERENCES Users(id) ON DELETE SET NULL
);

-- INDICES

CREATE INDEX notification_search_index ON Notifications USING hash(belongsTo);

CREATE INDEX product_wishlist_user_search_index ON ProductWishlist USING hash(belongsTo);

CREATE INDEX message_thread_search_index ON Messages USING btree(fromUser, toUser, subjectProduct);

-- FTS

ALTER TABLE Products ADD COLUMN fts_search TSVECTOR;

CREATE OR REPLACE FUNCTION product_fts_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.fts_search = (
            setweight(to_tsvector('english', NEW.name), 'A') ||
            setweight(to_tsvector('english',
                        coalesce(string_agg((SELECT value from ProductAttributes where product=NEW.id), ''), ' ')), 'B') ||
            setweight(to_tsvector('english', coalesce(NEW.description, '')), 'C')
            );
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name OR NEW.description <> OLD.description) THEN
            NEW.fts_search = (
                setweight(to_tsvector('english', NEW.name), 'A') ||
                setweight(to_tsvector('english',
                        coalesce(string_agg((SELECT value from ProductAttributes where product=NEW.id), ''), ' ')), 'B') ||
                setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'C')
                );
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS product_search ON Products;
CREATE TRIGGER product_search BEFORE INSERT OR UPDATE ON Products
    FOR EACH ROW EXECUTE PROCEDURE product_fts_update();

CREATE OR REPLACE FUNCTION product_attributes_update() RETURNS TRIGGER AS $$
BEGIN
    UPDATE Products SET fts_search=(
        setweight(to_tsvector('english', (SELECT name FROM Products where id=NEW.product)), 'A') ||
        setweight(to_tsvector('english',
                    coalesce((SELECT string_agg(value, ' ') FROM ProductAttributes WHERE product=NEW.product GROUP BY product), '')), 'B') ||
        setweight(to_tsvector('english', coalesce((SELECT description FROM Products where id=NEW.product), '')), 'C'))
        WHERE id=NEW.product;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS product_attributes_search ON ProductAttributes;
CREATE TRIGGER product_attributes_search AFTER INSERT OR DELETE ON ProductAttributes
    FOR EACH ROW EXECUTE PROCEDURE product_attributes_update();

CREATE INDEX product_search ON Products USING GIN(fts_search);

-- trigger01

CREATE OR REPLACE FUNCTION has_accepted_bargain() RETURNS TRIGGER AS $$
BEGIN
   IF (SELECT bargainStatus FROM Messages WHERE id=NEW.bargainMessage) <> 'accepted' THEN
        RAISE EXCEPTION 'Invalid bargain message status...';
   end if;
   RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS voucher_has_accepted_bargain ON Vouchers;
CREATE TRIGGER voucher_has_accepted_bargain BEFORE INSERT OR UPDATE ON Vouchers
    FOR EACH ROW EXECUTE PROCEDURE has_accepted_bargain();

-- trigger02

CREATE OR REPLACE FUNCTION voucher_belongs_to_user() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT belongsTo FROM Vouchers WHERE code=NEW.appliedVoucher) <> NEW.belongsTo THEN
        RAISE EXCEPTION 'Voucher doesnt belong to current user...';
    end if;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;
DROP TRIGGER IF EXISTS cart_voucher_validity ON CartProduct;
CREATE TRIGGER cart_voucher_validity BEFORE INSERT OR UPDATE ON CartProduct
    FOR EACH ROW EXECUTE PROCEDURE voucher_belongs_to_user();

-- trigger03

CREATE OR REPLACE FUNCTION order_product_unique_if_not_cancelled() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM OrderProduct op JOIN Orders O on O.id = op.orderId WHERE O.status <> 'cancelled'
                                                                                  AND op.product=NEW.product) <> 0 THEN
        RAISE EXCEPTION 'Product has already a active order';
    end if;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;
DROP TRIGGER IF EXISTS order_product_validity ON OrderProduct;
CREATE TRIGGER order_product_validity BEFORE INSERT OR UPDATE ON OrderProduct
    FOR EACH ROW EXECUTE PROCEDURE order_product_unique_if_not_cancelled();

-- trigger04

CREATE OR REPLACE FUNCTION notification_wishlist_cart_valid() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.type = 'wishlist' AND (SELECT COUNT(*) FROM ProductWishlist WHERE product=NEW.wishlistProduct AND belongsTo=NEW.belongsTo) <> 1 THEN
        RAISE EXCEPTION 'User doesnt have product in his wishlist...';
    END IF;
    IF NEW.type = 'cart' AND (SELECT COUNT(*) FROM CartProduct WHERE product=NEW.wishlistProduct AND belongsTo=NEW.belongsTo) <> 1 THEN
        RAISE EXCEPTION 'User doesnt have product in his cart...';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS notification_wishlist_cart_validity ON Notifications;
CREATE TRIGGER notification_wishlist_cart_validity BEFORE INSERT OR UPDATE ON Notifications
    FOR EACH ROW EXECUTE PROCEDURE notification_wishlist_cart_valid();

-- trigger05

CREATE OR REPLACE FUNCTION review_check_if_order_is_received() RETURNS TRIGGER AS $$
BEGIN

    IF (SELECT status FROM Orders WHERE id=NEW.reviewedOrder) <> 'received' THEN
        RAISE EXCEPTION 'Order has not been received therefore it couldnt create a review';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS review_check_order_validity ON Reviews;
CREATE TRIGGER review_check_order_validity BEFORE INSERT OR UPDATE ON Reviews
    FOR EACH ROW EXECUTE PROCEDURE review_check_if_order_is_received();

-- trigger06

CREATE OR REPLACE FUNCTION bargain_message_order_validity() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM OrderProduct WHERE product=NEW.subjectProduct) = 0 THEN
        RETURN NEW;
    END IF;
    IF (SELECT COUNT(*) FROM OrderProduct op JOIN Orders O on O.id = op.orderId WHERE op.product=NEW.subjectProduct AND O.status <> 'cancelled') = 0 THEN
        RETURN NEW;
    END IF;
    RAISE EXCEPTION 'Product has pending or delivered order, so we cant create/edit a bargain';
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS bargain_message_order_status_validity ON Messages;
CREATE TRIGGER bargain_message_order_status_validity BEFORE INSERT OR UPDATE ON Messages
    FOR EACH ROW EXECUTE PROCEDURE bargain_message_order_validity();

-- trigger07

CREATE OR REPLACE FUNCTION bargain_message_price_validity() RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT price FROM Products WHERE id=NEW.subjectProduct) <= NEW.proposedPrice THEN
        RAISE EXCEPTION 'You cant bargain a higher price than the current price of the product';
    END IF;
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS bargain_message_price_valid ON Messages;
CREATE TRIGGER bargain_message_priceV_valid BEFORE INSERT OR UPDATE ON Messages
    FOR EACH ROW EXECUTE PROCEDURE bargain_message_price_validity();
```

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.
> 

```sql
SET search_path TO lbaw23107;

INSERT INTO Attributes(key, value) VALUES
	('Size', 'S'),
	('Size', 'M'),
	('Size', 'L'),
	('Size', 'XL'),
	('Size', 'XXL'),
	('Size', '36'),
	('Size', '38'),
	('Size', '40'),
	('Brand', 'Zara'),
	('Brand', 'Adidas'),
	('Brand', 'Pull&Bear'),
	('Brand', 'Springfield'),
	('Brand', 'H&M'),
	('Brand', 'Nike'),
	('Brand', 'Bershka'),
	('Brand', 'Stradivarius'),
	('Brand', 'Primark'),
	('Brand', 'Shein'),
	('Color', 'Red'),
	('Color', 'Blue'),
	('Color', 'White'),
	('Color', 'Pink'),
	('Color', 'Orange');

INSERT INTO Users (id, username, displayName, email, profileImagePath, bio, password, creationDate, settings, accountStatus) VALUES
	(0, 'perezjacob', 'Jim Daniel', 'fosterzachary@gmail.com', '/images/profiles/0.png', 'Seem stock their toward trial car career. Possible conference civil understand. Develop expert them. Add continue hundred anyone budget find sell.','+_D)71Ex61', '2023-10-24T22:07:44.660233','{"settings": []}', 'active'),
	(1, 'bellbradley', 'Christina Garner', 'sarakim@gmail.com', '/images/profiles/1.png', 'News mind both identify medical government huge crime. Matter huge type machine still glass area account. Appear anything back man realize see.','vWrJjJWa+4', '2023-10-24T22:07:44.660233','{"settings": []}', 'active'),
	(2, 'scotttate', 'Justin Riley', 'lindsayjackson@gmail.com', '/images/profiles/2.png', 'Former evening public scene suddenly apply two. Forget shake which perform establish ability certain. List those third budget policy.\nCamera lay glass support experience. Interview sense might.','%2LMrFfNwD', '2023-10-24T22:07:44.660233','{"settings": []}', 'active'),
	(3, 'brittany74', 'Veronica Butler', 'michael44@hotmail.com', '/images/profiles/3.png', 'Evidence employee language travel. Everybody both get tonight. Hold however see green north deal management. Suffer group fight yard teach million speech.','d^9eGM+DGd', '2023-10-24T22:07:44.660233','{"settings": []}', 'active'),
	(4, 'camachopamela', 'Karen Krueger', 'justinsmith@yahoo.com', '/images/profiles/4.png', 'Home from resource. Surface name anyone kind head under. Herself apply ahead onto magazine four. Goal treat treat young.','zjE9Y1qo^2', '2023-10-24T22:07:44.660233','{"settings": []}', 'active'),
```

---

## Annex B. JSON Schema

### A.3. User settings JSON schema

In order to simplify the SQL schema and to make the process of adding new settings easier we decided to make it a JSON attribute on the user table which follows the following schema. (the type column is on **********TypeScript********** syntax).

| Attribute | Type |
| --- | --- |
| payoutSettings | {iban: string} | null |
| billingSettings | {street: string, postalCode: string, nif: number } | null |

---

## Revision history

Changes made to the first submission:

1. 

---

GROUP23107, 02/10/2023

- Luís Duarte, up202108734@g.uporto.pt (Editor)
- Madalena Ye, up202108795@g.uporto.pt
- Rita Cachaldora, up202108798@g.uporto.pt
- Tomás Ramos, up202108687@g.uporto.pt