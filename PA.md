# PA

# **PA: Product and Presentation**

> Revogue empowers users to breathe new life into their wardrobe treasures, while cultivating a community where fashion is sustainable. It's about reimagining the life cycle of fashion, where your garments become the catalyst for incredible second-hand discoveries.
> 

## **A9: Product**

> ReVogue is an online second hand shop for anyone interested in building a sustainable wardrobe. It allows users to sell items that they no longer wear, as well as buy products that other users listed. 
Users can list a product by inserting its details, such as name, photo, condition, and many more. Other users can save such products on a wishlist, or add them to cart and buy them.
Potential buyers can send messages to the sell about a product, in order to get more details or bargain the price of the item. They can also check the seller’s profile for other products or reviews of their shop.
When checking out, users have several payment options and can easily insert their information so their order can be shipped.
After receiving an order, a buyer can review their seller, so that the review will be displayed on their shop for future buyers.
> 

### **1. Installation**

> Link to the release with the final version of the source code in the group's Git repository.
> 
> 
> Include the full Docker command to start the image available at the group's GitLab Container Registry using the production database.
> 
- Docker command to start the latest image:

```jsx
docker run -p 80:80 -t git.fe.up.pt:5050/lbaw/lbaw2324/lbaw23107
```

- Repository to the final version of the code:

[https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/tags/PA](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/tags/PA)

### **2. Usage**

> URL to the product: [https://lbaw23107.lbaw.fe.up.pt/](https://lbaw23107.lbaw.fe.up.pt/)
> 

### **2.1. Administration Credentials**

> Administration URL: `/admin/login`
> 

| Username | Password |
| --- | --- |
| joseph.waldor@revogue.com | alface-torrada-149 |

### **2.2. User Credentials**

| Type | Username | Password |
| --- | --- | --- |
| chloehall@example.com | @chloehall | cenoura-cozida-321 |

### **2.3. Payment Method - Stripe**

> Cards: [https://stripe.com/docs/testing](https://stripe.com/docs/testing)
> 
- Example of a valid card:

| Card number | Expiry Date | CVC | Country |
| --- | --- | --- | --- |
| 4242 4242 4242 4242 | 12/34 | Any 3-digits | Portugal |

### **3. Application Help**

> Various approaches were employed to assist users in navigating our application. Some were subtly integrated into the design using colors and layouts, while others were presented in a more overt manner.
> 
- **Notifications**
    - Dedicated page and tab for user notifications.
    - It was triggered by multiple events relevant to the common user.
    - Sellers receive a notification when their product is bought.
    - Buyers receive a notification when another user buys a product they like/is on their wishlist

![Captura de ecrã 2023-12-21, às 21.59.06.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_21.59.06.png)

![Captura de ecrã 2023-12-21, às 21.56.06.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_21.56.06.png)

- **Error pages/messages**
    - In response to diverse user contexts and the range of permissions within the application, error messages take the form of models and toasts. These messages are presented to users attempting actions outside their authorized permissions or engaging in nonsensical actions, such as proceeding to checkout without any products in their cart.
    
    ![Captura de ecrã 2023-12-21, às 22.04.45.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_22.04.45.png)
    

![Captura de ecrã 2023-12-21, às 22.05.04.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_22.05.04.png)

- **Tooltips**
    - Tooltips have been used to provide valuable information which is not present on the UI.
    - For instance, on the admin page, tooltips accompany each action icon available to the administrator, providing information on actions such as blocking or banning users and deleting reports.
    
    ![Captura de ecrã 2023-12-21, às 22.11.30.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_22.11.30.png)
    

- **Contextual Help**
    - Visual cues have been incorporated to alert users to specific information.
    - Forms include distinct and explicit error messages for invalid input, ensuring clarity in user feedback.
    - A badge is displayed over the cart to let the users know how many items they have added.
    - A badge is displayed over the notifications bell to let the users know they have unread notifications.
    
    ![Captura de ecrã 2023-12-21, às 22.27.42.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_22.27.42.png)
    

![Captura de ecrã 2023-12-21, às 22.28.03.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_22.28.03.png)

### **4. Input Validation**

> Describe how input data was validated, and provide examples to scenarios using both client-side and server-side validation.
> 
- In terms of validating user input on the client side, we've utilized the inherent form validation features provided by HTML and sometimes Javascript to do so.
- On the server side, we've employed Laravel Validators. Notably, certain forms, such as the registration form, demonstrate the integration of both client-side and server-side validation mechanisms.

### **5. Check Accessibility and Usability**

> Accessibility: 16/18
> 

[https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/Acessibilidade.pdf?ref_type=heads](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/Acessibilidade.pdf?ref_type=heads)

> Usability: 25/28
> 

[https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/Usabilidade.pdf?ref_type=heads](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/Usabilidade.pdf?ref_type=heads)

### **6. HTML & CSS Validation**

> Provide the results of the validation of the HTML and CSS code using the following tools. Include the results as PDF files in the group's repository. Add individual links to those files here.
> 
> 
> HTML: [https://validator.w3.org/nu/](https://validator.w3.org/nu/)
> 
> CSS: [https://jigsaw.w3.org/css-validator/](https://jigsaw.w3.org/css-validator/)
> 
- HTML
    - Landing Page: [https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/LandingPageHTML.pdf?ref_type=heads](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/LandingPageHTML.pdf?ref_type=heads)
    - Messages: [https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/MessagesHTML.pdf?ref_type=heads](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/MessagesHTML.pdf?ref_type=heads)
    - Product Page: [https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/ProductHTML.pdf?ref_type=heads](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/ProductHTML.pdf?ref_type=heads)
- CSS
    - [https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/CSSValidation.pdf?ref_type=heads](https://git.fe.up.pt/lbaw/lbaw2324/lbaw23107/-/blob/main/reports/CSSValidation.pdf?ref_type=heads)
    - We use newer CSS syntax that is not yet implemented on the provided CSS Validator, like `Container Queries` or some CSS short-hands.

### **7. Revisions to the Project**

> Describe the revisions made to the project since the requirements specification stage.
> 
- Switched the priority of some User Stories
- Changed EBD to better reflect our current database, and to implement some feedback given.
- Changed EBD to reflect the current implementation of messages and payments.

### **8. Implementation Details**

### **8.1. Libraries Used**

- [Swiper.js](https://swiperjs.com/) — employed to construct a carousel showcasing product photos and facilitating scrollable user reviews, both situated on the product page.

![Captura de ecrã 2023-12-21, às 22.53.59.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_22.53.59.png)

- [Stripe](https://stripe.com/en-pt) — we used Stripe to streamline the integration of payment processing. Its versatility and support for a wide range of payment types were instrumental in this implementation.

![Captura de ecrã 2023-12-21, às 22.57.45.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-21_as_22.57.45.png)

- [Pusher](https://pusher.com/) — we employed it to develop and sustain a real-time messaging system.
- [SweetAlert2](https://sweetalert2.github.io/) — we utilized it to showcase error and success messages through modal pop-ups and toasts.

### **8.2 User Stories**

| US Identifier | Name | Module | Priority | Team Members | State |
| --- | --- | --- | --- | --- | --- |
| US01 | See Landing Page | M02 | High | Luís Duarte | 100% |
| US02 | Sign-up | M01 | High | Luís Duarte, Tomás Ramos | 100% |
| US03 | Sign-in | M01 | High | Luís Duarte | 100% |
| US04 | Change Profile Details | M01 | High | Luís Duarte | 100% |
| US05 | See Product Page | M02 | High | Madalena Ye | 100% |
| US06 | See Product Details | M02 | High | Madalena Ye, Rita Cachaldora | 100% |
| US07 | Browse Products | M02 | High | Madalena Ye | 100% |
| US08 | Search Products using Full-Text | M02 | High | Luís Duarte, Tomás Ramos | 100% |
| US09 | Sell Products | M02 | High | Madalena Ye | 100% |
| US10 | Add item to shopping cart | M03 | High | Madalena Ye, Luís Duarte | 100% |
| US11 | Add item to wishlist | M02 | High | Luís Duarte | 100% |
| US12 | Purchase History | M01 | High | Luís Duarte, Madalena Ye | 100% |
| US13 | Logout | M01 | High | Luís Duarte | 100% |
| US14 | Checkout with payment on delivery | M03 | High | Madalena Ye | 100% |
| US15 | Manage Order Status | M06 | High | Madalena Ye, Tomás Ramos, Luís Duarte | 100% |
| US16 | Manage Users | M06 | High | Madalena Ye | 100% |
| US17 | Manage Items from Wishlist | M02 | High | Luís Duarte | 100% |
| US18 | Recover Password | M01 | Medium | Tomás Ramos | 100% |
| US19 | Review the Vendor of an item | M03 | Medium | Madalena Ye | 100% |
| US20 | Checkout by card payment | M04 | Medium | Luís Duarte | 100% |
| US21 | Order Status Update | M03 | Medium | Luís Duarte | 75% |
| US22 | Exchange messages with other Authenticated Users | M03 | Medium | Luís Duarte | 100% |
| US23 | Bargain prices with the vendor | M03 | Medium | Luís Duarte | 100% |
| US24 | Pay for my purchase | M04 | Medium | Luís Duarte, Madalena Ye | 100% |
| US25 | Report other Authenticated Users | M05 | Medium | Madalena Ye | 100% |
| US26 | Message received | M03 | Medium | Luís Duarte | 25% |
| US27 | Item sold | M03 | Medium | Luís Duarte, Madalena Ye | 100% |
| US28 | Wishlist item sold | M03 | Medium | Luís Duarte | 100% |
| US29 | Payout details | M04 | Medium | Tomás Ramos | 40% |
| US30 | Cancel order | M04 | Medium | Luís Duarte | 100% |
| US31 | Manage Reviews | M06 | Medium | Madalena Ye | 100% |
| US32 | Manage Messages | M06 | Medium | Madalena Ye | 100% |
| US33 | Manage Payouts | M06 | Medium | Luís Duarte | 100% |
| US34 | Manage Product Categories | M06 | Medium | Luís Duarte | 100% |
| US35 | FAQ | M06 | Low | Rita Cachaldora, Madalena Ye | 90% |
| US36 | About Us | M06 | Medium | Madalena Ye | 100% |
| US37 | Search Products using Filters | M02 | Medium | Tomás Ramos | 100% |
| US38 | Manage Products | M06 | Medium |  | 0% |

---

## **A10: Presentation**

> This artifact corresponds to the presentation of the product.
> 

### **1. Product presentation**

> URL to the product: [http://lbaw2023107.lbaw.fe.up.pt](http://lbaw2023107.lbaw.fe.up.pt/)
> 
- Revogue enables users to rejuvenate their wardrobe essentials while fostering a community committed to sustainable fashion. It involves redefining the fashion life cycle, allowing users to sell unused clothes and explore new ones. Through negotiations with fellow users, individuals can secure discounts and engage in post-purchase interactions through reviews.

### **2. Video presentation**

> Video: [https://youtu.be/Q6b-EG3ag6Y](https://youtu.be/Q6b-EG3ag6Y)
> 

![Captura de ecrã 2023-12-22, às 04.37.02.png](PA%20eba518c2b3b64bf08776514cb801f2bf/Captura_de_ecra_2023-12-22_as_04.37.02.png)

---

## **Revision history**

Changes made to the first submission:

---

GROUP23107, 22/11/2023

- Madalena Ye, up202108795@g.uporto.pt (Editor)
- Luís Duarte, up202108734@g.uporto.pt
- Rita Cachaldora, up202108798@g.uporto.pt
- Tomás Ramos, up202108687@g.uporto.pt