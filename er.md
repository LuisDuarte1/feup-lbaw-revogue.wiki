# Project Requirements

# ER: Requirements Specification Component

> Revogue empowers users to breathe new life into their wardrobe treasures, while cultivating a community where fashion is sustainable. It's about reimagining the lifecycle of fashion, where your garments become the catalyst for incredible second-hand discoveries.

## A1: ReVogue

The goal of ReVogue is to create an environment where users can take part in a community interested in the second hand market, by either buying or selling their clothes. This business sustains itself, since the users introduce the product into the market while also creating the demand for it.

The main page of the application displays a curation of items for sale, which can be viewed by a non-authenticated user - the Visitor. Each item has a description, a price, the item’s condition and hashtags, which allow the users to find them more easily through the search engine and filters, as well as pictures, to showcase the item and any damages that it might have. Besides the main page, Visitors can access the log in page, to log into their account and recover the password to an existing account, or the sign up page, to create a new account.

When the Visitor logs in, they become an Authenticated-User. An Authenticated-User is, at the same time, a buyer and a seller at ReVogue, which means they can register items for sale, but also buy items from other users. To register an item for sale, the Authenticated-User has to upload pictures, set a price and provide several other details about the product, such as pictures, descriptions, categories and other important details.

Furthermore, the Authenticated-User can interact with a product for sale by adding it to their wishlist and organizing it, adding it to their shopping cart and buying them, sharing it on other platforms and bargaining the price with the seller. To buy a product, after adding it to the cart, the Authenticated-User can go to the shopping cart page to confirm the items that they are buying, then go to a checkout page to fill a form with their address information and such, and finally the Authenticated-User will be taken to an external page powered by a Payment API to go through with the payment. Regarding shipping, the buyer and the seller come to an agreement about the

The interactions of the Authenticated-User with other users include bargaining prices, direct messaging through a product, reviewing a purchase. A user is only allowed to contact another user in the context of a product, which means only the buyer can iniate a conversation. A potential buyer can also message the seller asking for a bargain, which means they can ask the seller to sell them the product for a lower price. When a seller receives a bargain request, they can send the potential buyer a counter-bargain. If a seller agrees with the bargain, they can accept it and the platform generates a voucher that the buyer can redeem as they are checking out.

With each purchase, a buyer has the possibility of leaving a review regarding the seller’s costumer service and the products received. All the reviews left by customers about a seller can be seen by other users in the seller’s personal page.

Every Authenticated-User has a personal page where they can customize with a profile picture and a bio, displaying all the products the user is currently selling or has already sold, as well as the reviews from costumers.

Apart from these types of users, there are the Administrators. They are not allowed to buy or sell items like the Authenticated-Users nor have profiles. However, they have access to a dashboard to control the products being sold by Authenticated-Users, in case they don’t follow the platform’s guidelines. They can also manage users accounts if they are disrespecting rules, whether it’s through products being sold, messages they sent or directly through their profile. They can also manage reviews and, in case there are any issues with orders, the Administrators can also see the users purchase history.

The platform will have a responsive design, allowing the user to have a delightful experience regardless of the device. The interface will also be simple, functional and appropriate for the business, as well as aesthetically pleasing.

---

## A2: Actors and User stories

This artifact contains the specification of the actors and their user stories, describing the interaction of these actors with the system, serving as a support to the future development of the application. There will also be an explanation of supplementary requirements, such as business rules, and technical and other non-functional requirements of the system.

### 1\. Actors

> Diagram identifying actors and their relationships.
>
> Table identifying actors, including a brief description.

![Untitled](images/Untitled.png)

| Actor | Description |
|-------|-------------|
| User | A User has access to the public information of the system (eg.: searching for listings, discounted items) |
| Visitor | Unauthenticated User that can log in or sign up to the system |
| Authenticated User | It has access to the system's public information and can interact with it: buy and sell products, review sellers, and send messages. |
| Administrator | It can manage every aspect of the system, remove users, manage users’ products, add product tags, see users’ history |
| OAuth API | External API that can be used to authenticate users into the system. The federated providers will be: Google |
| Share API | External API that can be used to share products on social media platforms: Instagram and X |
| Payments API | External API that can be used to integrate multiple payment options and details on the system |

### 2\. User Stories

> User stories organized by actor.
>
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).

### 2.1. User

| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US101 | See Landing Page | High | As a User, I want to see a page that shows me a bit of the way the website works and that is easy to sign up/in |
| US102 | See Product Page | High | As a User, I want to access the product information, so I can better understand if the product fits my requirements. |
| US103 | See Product Details | High | As a User, I want to access the product details, so I have more information to make a decision that fits my requirements |
| US104 | Browse Products | High | As a User, I want to be able to browse the website so I can find the products I am looking for. |
| US105 | Browse Products using Full-Text Search | High | As a User, I want to be able to browse products whose names match the text I insert |
| US106 | Browse Products using Filters | Medium | As a User, I want to be able to browse products filtered by different categories so I can browse through the type of product I am searching for |
| US107 | About us | Medium | As a User, I want to be able to see information about the platform itself so that, I can learn more about the company and platform |
| US108 | Contact Us | Medium | As a User, I want to be able to easily access a Contact Us page so that I can contact the platform if needed |
| US109 | FAQ | Low | As a User, I want to access the Frequently Asked Questions page so that I can find answers to the most common questions |

### 2.2. Visitor

| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US201 | Sign-up | High | As a Visitor, I want to register on the website, so that I can authenticate myself into the system and become an authenticated user |
| US202 | Sign-in | High | As a Visitor, I want to authenticate myself into the system, so that I can use all the features that are only available to authenticated users |
| US203 | Recover Password | medium | As a Visitor, I want to be able to recover my password, so that, in case I forget my password, I can reclaim my account |
| US204 | Sign-up with OAuth API | low | As a Visitor, I want to register a new account through an external API, so that I do not need to create a whole new account to use the platform |
| US205 | Sign-in with OAuth API | low | As a Visitor, I want to sign in through an external API, so that I can be easily authenticated |

### 2.3. Authenticated User

| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US301 | Add item to shopping cart | High | As an Authenticated User, I want to add an item to the shopping cart, so that I can buy many things at once |
| US302 | Checkout | High | As an Authenticated User, I want to easily checkout, so that I can buy products |
| US303 | Sell products | High | As an Authenticated User, I want to sell products, so that I can give them a new life |
| US304 | Promotions | High | As an Authenticated User, I want to give my products promotions, so that I can sell them more easily |
| US305 | Add item to Wishlist | High | As an Authenticated User, I want to be able to add items to a wishlist, so that I can track my favorite items easily |
| US306 | Manage Items from Wishlist | High | As an Authenticated User, I want to be able to manage my wishlist, so that I can remove/reorder my favorite items. |
| US307 | Exchange messages with other Authenticated Users | High | As an Authenticated User, I want to be able to exchange private messages with another authenticated users, so that I can get further details about an item. |
| US308 | Review the Vendor of an item | High | As an Authenticated User, I want to be able to review my experience with a Vendor, so that I can help other people to buy or not buy from them |
| US310 | Change Profile Details | High | As an Authenticated User, I want to be able to alter my profile, so that people can know more about me and be more easily recognized on the platform |
| US311 | Report other Authenticated Users | High | As an Authenticated User, I want to report other users, whether it's directly through their profile,  so that I can help Administrators find behavior that I don’t like on this platform |
| US324 | Purchase History | High | As an Authenticated Used, I want to be able to see my purchase history, so that I can see the status of my orders |
| US312 | Bargain prices with Vendor | Medium | As an Authenticated User, I want to be able to bargain with Vendors, so that I can try to buy products at a more fair price |
| US326 | Counter-bargain prices with potential Buyer | Medium | As an Authenticated User, I want to be able to give a counter offer when another user tries to bargain one of my products. |
| US327 | Accept a bargain | Medium | As an Authenticated User, I want to be able to accept a bargain that a potential buyer makes. |
| US313 | Share my products on social media | Medium | As an Authenticated User, I want to be able to share my products on social media, so that they can have more visibility from my followers |
| US314 | Pay for my purchase | Medium | As an Authenticated User, I want to be able to pay for my purchase with my preferred method of payment and get notified as soon as its confirmed |
| US315 | Order status update | Medium | As an Authenticated User, I want to be notified when my order status changes so that I can be aware of my order status |
| US316 | Shopping cart price change | Medium | As an Authenticated User, I want to be receive a notification when the items inside my shopping cart change so that I can be aware of their current price and change if necessary |
| US317 | Message received | Medium | As an Authenticated User, I want to be notified when I receive a message and the o |
| US318 | Item sold | Medium | As an Authenticated User, I want to be know when a product is sold and receive a notification for it so that I can keep track of my items easily |
| US319 | Wishlist item sold notification | Medium | As an Authenticated User, I want to be notified when an item on my wishlist is sold so that, I can check out other wishlist items before they’re gone |
| US320 | Wishlist item promotion notification | Medium | As an Authenticated User, I want to be notified when an item on my wishlist has a promotion so that, I can consider buying it while the promotion lasts |
| US321 | Statistics on own listings | Medium | As an Authenticated User, I want to be able to see how many people interact with my listing, so that I can see what other people like about my listings |
| US325 | Payout details | Medium | As an Authenticated User, I want to be able to set my payout details, so that I can receive the money from selling items. |
| US322 | Group discount | Low | As an Authenticated User, I want to be able to allow a bulk buying discount on my profile settings so that, I can incentivize buyers to buy other products too |
| US323 | Holiday Mode | Low | As an Authenticated User, I want to be able to make my listings invisible, so that I can go on holiday/out of work without worrying about my listing |

### 2.4. Administrator

| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US401 | Manage Product | Medium | As an Administrator, I want to be able to have a dashboard to manage user’s products, so that I can remove incorrect, unlawful and misleading products |
| US402 | Manage Product Categories | Medium | As an Administrator, I want to be able to manage product categories, so that I can organize and maintain the product catalog effectively |
| US403 | View Users’ Purchase History | Medium | As an Administrator, I want to be able to view a user’s purchase history, so that I can assist users with their orders inquiries and provide better customer support |
| US404 | Manage Order Status | Medium | As an Administrator, I want to be able to manage order statuses, so that I can keep track of the progress of customer orders and ensure timely delivery and customer satisfaction |
| US405 | Manage Users | Medium | As an Administrator, I want to be able to manage users, so that I can keep a friendly environment on the platform and be able to see payout details and amounts |
| US406 | Manage Reviews | Medium | As an Administrator, I want to be able to manage reviews, so that I can keep a friendly environment on the platform |
| US407 | Manage platform-wide discounts | Low | As an Administrator, I want to be able to manage platform-wide discounts with promotional codes, so that I can boost engagement within the platform |

### 3\. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.
>
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

### 3.1. Business Rules

| Identifier | Name | Description |
|------------|------|-------------|
| BR01 | Cancelling orders | The order can be cancelled if the seller agrees to it |
| BR02 | Deleted Users | Users deleted from the website will have their credentials deleted from the database |
| BR03 | Banned Users | Banned users from the website will have their information saved permanently in the database and won’t be able to enter the website using their account’s credentials |
| BR04 | User interaction with own product | Users won’t be able to buy their own products or review themselves |
| BR05 | Minimum age | Users below 18 years old won’t be able to create an account in the website |
| BR06 | 1 review per purchase | Users can’t write more than one review per purchase |
| BR07 | 1 value per descriptive category | Each product must have only one option selected per category |
| BR08 | Limited number of tags | Each article can have a maximum of 10 tags |
| BR09 | Platform fees | When an Authenticated User sells an item the platform keeps 1.5% of the sale so that it can use it for revenue and to grow the platform futher(by incentivizing purchases with platform-wide discounts) |
| BR10 | Voucher generation | A product can have several vouchers associated, but each voucher can only have an Authenticated-User associated. |
| BR11 | Product bargaining | An Authenticated-User (potential buyer) can't propose a price through a bargain that is higher than the current price of the product. |

### 3.2. Technical requirements

| Identifier | Name | Description |
|------------|------|-------------|
| TR01 | Scalability | The system must be able to grow to a large number of users and activity |
| TR02 | Performance | The system must be able to have fast request time, sub two seconds, in order to keep the user’s focus and improve the experience |
| TR03 | Usability | The system must be designed in a way that is intuitive and easy to use to the end user without having any technical experience |
| TR04 | Availability | The system must be available 99 percent of the time in each 24-hour period. |
| TR05 | Security | The system must protect users’ data from malicious or unauthorised parties. |
| TR06 | Portability | The system must work across many different operating systems and different types of devices. |
| TR07 | Web Application | The system must be implemented as a web application with dynamic and responsive pages (HTML/CSS/JS/PHP). It is crucial that the system is smoothly accessible from any machine without the need to install specific software, by working with standard technologies. |
| TR08 | Accessibility | The system must be implemented in a way that it’s usable with third-party accessibility tools e.g: screen readers, that can help people that that have any handicap or not. |

The most important technical requirements are: TR01, TR02, TR3. **Scalability** (TR01) is the most important one, the system must be able to scale with the increase with users, since the platform is completely driven by users, so the more users we have to sell items, the more users we can get to buy items, like a snowball effect. **Performance** (TR02) is also important to prevent **_Site abandonment_**_,_ when a user doesn’t complete a desired action due to a slow loading website (which in our case, the most important one is buying an item), this can impact the revenue of the platform and the user base of the platform. Finally we have **usability**, the UI must be responsive and intuitive so that we can retain the user on the platform and the user does not leave the platform because the website is confusing to use.

### 3.3. Restrictions

| Identifier | Name | Description |
|------------|------|-------------|
| R01 | Deadline | The system should be ready to be used by the end of the semester |
| R02 | Database | The database should use PostgreSQL |
| R03 | Team Size | The system must be developed by a team of no more than four students |

---

## A3: Information Architecture

This artifact allows us to experiment with the organization of the web application and help us identify if all user stories are complete to a functional web application. It also allows for quick iteration of the user interface allowing to get to a final intuitive and responsive web application. This artifact has two sections: the sitemap, which allows for a quick overview of the organization between the website pages, and the wireframes which allows to describe layout ideas and overall page-design.

### 1\. Sitemap

The **ReVouge** Website is divided in 5 main sections: the **Ecommerce** which is the “shop” section of the website, the **User area** where the user can see it’s own profile or interact with other users’ profile, the **Settings** handle all users’ preferences, the **Static pages** contain contact info, platform details and FAQs, and the **Admin area** which is a “back-office” that allows to manage all the platform.

![sitemap.drawio.svg](images/sitemap.drawio.svg)

### 2\. Wireframes

### UI01: Home Page

![Home page(1).svg](images/Home_page(1).svg)

### Reference Areas

1. Unauthenticated navbar - it only contains the login, home and the static pages (which are open on hoverm on the three points icon)
2. Trending products, can be the most visited this week or another algorithm (like a recommendation one)
3. Easy access to the most popilar product categories which allow for easy searching for a new user
4. Easy access to the wishlist or the current shopping cart, if unauthenticated it’s redirected to the login page and then to the shopping cart/wishlist

### UI02: Profile page

![Profile page cut.png](images/Profile_page_cut.png)

### Reference Areas

1. The chevron leads into a user’s review page which contains single comments
2. The navbar is the authenticated one, which contains more options, to see a profile you must be authenticated.
3. The product list, is always on a “infinite scrolling” form with lazy-loading

---

## UI13: Search page

![search page cut.png](images/search_page_cut.png)

### Reference Areas

1. The filters can be selected on a dropdown, and to deselect a current filter, you can click the cross
2. The products are on a “infinite scrolling” form being lazy-loaded

## UI24: Product Page

![Product information cut.png](images/Product_information_cut.png)

### Reference Areas

1. This is an image carousel which can be directly selected by clicking the image, or using the chevrons on the main iamge
2. You can directly ask a question to the vendor or bargain to the vendo, and it will reference the current product on the messages.

---

## Revision history

Changes made to the first submission:

* Added more context the messages, that are exclusively threads about products (A1)
* Changed the shipping model (A1)
* Specified what an Authenticated-User can report (A1 & A2)
* Added more details about how the bargain and vouchers work, including a business rule and more specific user stories (A1 & A2)

---

GROUP23107, 02/10/2023

- Luís Duarte, up202108734@g.uporto.pt (Editor)
- Rita Cachaldora, up202108798@g.uporto.pt
- Madalena Ye, up202108795@g.uporto.pt
- Tomás Ramos, up202108687@g.uporto.pt