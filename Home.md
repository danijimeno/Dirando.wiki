# Dirando Wiki
*Small description of the methods used*

## WebController Guide
### WebRestControllerCategory
 - Return the products of a category
   - Method: GET
   - URL: https://localhost:8443/rest/category
   - Result: 
     ```sh
       { "id": 1, "nombre": "Specialized Epic XCO 2017", "desProducto": "If you ask us, it had been too long since hardtails got their world shaken up. Well, our all-new Epic Hardtail Pro Carbon World Cup does just that. New geometry, crazy low frame weight", "precio": 3500, "valoracion": 0, "theBest": 5, "mustImprove": 3, "image": "img/ejemplo1.jpg",      "stock": 30, "comments": [{ "id": 1, "user": "user", "content": "0_1Lorem ipsum dolor sit amet, consectetur adipisicing elit. Velit omnis animi et iure laudantium vitae, praesentium optio, sapiente distinctio illo?", "rating": "XX"}],      "categoria": "xco", "referencia": 0,"bad": 1}|
     ```
    - Status code: 200 (OK)

### WebRestControllerComment
 - Add a comment
   - Method: PUT
   - URL: https://localhost:8443/rest/commentary
   - Result: 
     ```sh
       { Me da error}|
     ```
    - Status code: 200 (OK)

### WebRestControllerLog
 - Check if the user is logged in
   - Method: GET
   - URL: https://localhost:8443/rest/log
   - Result: 
      User logged in
     ```sh
       Logged in!
     ```
    - Status code: 200 (OK)
       User not logged in
      ```sh
       Not Logged !
      ```
    - Status code: 423 Locked (WebDAV)

### WebRestControllerOrder 
 - Pay an order
   - Method: PUT
   - URL: https://localhost:8443/rest/pay
   - Result: 
     Not empty car and logged in
     ```sh
       Finished payment
     ```
    - Status code: 200 (OK)
       Not empty car but logged out
      ```sh
        Logged required!
      ```
    - Status code: 401 Not Anauthorized
       Empty car 
      ```sh
       The cart is empty!
      ```
    - Status code: 206 Parcial Content

 - Return carriage size
   - Method: GET
   - URL: https://localhost:8443/rest/cartSize
   - Result: 
     ```sh
       1
     ```
    - Status code: 200 (OK)

 - Return carriage
   - Method: GET
   - URL: https://localhost:8443/rest/cartSize
   - Result: 
      Not empty car
     ```sh
       {"id": 2,"nombre": "Specialized Epic XCO 2017","desProducto": null,"precio": 2000,"valoracion": 0,"theBest": 0, "mustImprove": 0,"image": null,"stock": 0,"comments": null,"categoria": null,"bad": 0,"referencia": 0}
     ```
    - Status code: 200 (OK)
       Empty car
      ```sh
       
      ```
    - Status code: 204 No Content

 - Delete cart
   - Method: DELETE
   - URL: https://localhost:8443/rest/cart
   - Result: 
     ```sh
       The Cart is empty!
     ```
    - Status code: 200 (OK)

 - Add to cart
   - Method: PUT
   - URL: https://localhost:8443/rest/cart
   - Result: 
     ```sh
       Product added to cart
     ```
    - Status code: 200 (OK)
### WebRestControllerProduct
 - Show index
   - Method: GET
   - URL: https://localhost:8443/rest/indexItems
   - Result: 
     ```sh
       {"content": [{"id": 1,"nombre": "Specialized Epic XCO 2017","desProducto": "If you ask us, it had been too long since hardtails got their world shaken up. Well, our all-new Epic Hardtail Pro Carbon World Cup does just that. New metry, crazy low frame weight","precio": 3500,"valoracion": 0,"theBest": 5,"mustImprove": 3,"image": "img/ejemplo1.jpg",  "stock": 30, "comments": [ {"id": 1,"user": "user","content": "0_1Lorem ipsum dolor sit amet, consectetur adipisicing elit. Velit omnis animi et iure laudantium vitae, praesentium optio, sapiente distinctio illo?","rating": "XX" }]}
     ```
    - Status code: 200 (OK)

 - Show carrusel
   - Method: GET
   - URL: https://localhost:8443/rest/carrusel
   - Result: 
     ```sh
       [{"id": 1,"nomPublicidad": "Chania","imagen": "img/carousel1.jpg"},{"id": 2,"nomPublicidad": "Chania","imagen": "img/carousel2.jpg"},{"id": 3,"nomPublicidad": "Flower","imagen": "img/carousel3.jpg"}]
     ```
    - Status code: 200 (OK)

 - Item by search
   - Method: GET
   - URL: https://localhost:8443/rest/items/{Id}
   - Result: 
     ```sh
       {"content": [{"id": 2,"nombre": "Specialized XL 2017 2028","desProducto": "If you ask us, it had been too long since hardtails got their world shaken up. Well, our all-new Epic Hardtail Pro Carbon World Cup does just that. New geometry, crazy low frame weight","precio": 4600,"valoracion": 0,"theBest": 5, "mustImprove": 3,"image": img/ejemplo2.jpg","stock": 50,"comments": [],"categoria": "xco","bad": 1,"referencia": 0}]}
     ```
    - Status code: 200 (OK)

- Show product details
   - Method: GET
   - URL: https://localhost:8443/rest/productDetail/{Id}
   - Result: 
     ```sh
       {"id": 1,"nombre": "Specialized Epic XCO 2017","desProducto": "If you ask us, it had been too long since hardtails got their world shaken up. Well, our all-new Epic Hardtail Pro Carbon World Cup does just that. New geometry, crazy low frame weight","precio": 3500,"valoracion": 0,"theBest": 5,"mustImprove": 3,"image": "img/ejemplo1.jpg","stock": 30,
  "comments": [{"id": 1,"user": "user", "content": "0_1Lorem ipsum dolor sit amet, consectetur adipisicing elit. Velit omnis animi et iure laudantium vitae, praesentium optio, sapiente distinctio illo?","rating": "XX"}],"categoria": "xco",
  "bad": 1,"referencia": 0}
     ```
    - Status code: 200 (OK)

- Show product rating
   - Method: GET
   - URL: https://localhost:8443/rest/productRating/{Id}
   - Result: 
     ```sh
       [55.555557,33.333336,11.111112]
     ```
    - Status code: 200 (OK)

### WebRestControllerUser
 - Modify account
   - Method: PUT
   - URL: https://localhost:8443/rest/account
   - Result: 
     ```sh
       |
     ```
    - Status code: 200 (OK)

 - Show logged in user
   - Method: GET
   - URL: https://localhost:8443/rest/user
   - Result: 
     ```sh
       {"id": 3,"name": "admin","email": "adminser@dirando.com","password": $2a$10$9pJOe8TTv98WFKwn0Ps4VurM3v20Wz.QN3aAMVKsrFsnmDoqEyz0y","role": ["ROLE_USER","ROLE_ADMIN"],"address": "Thomas Nolan Kaszas II,5322 Otter Lane,Middleberge FL 32068","phone": 695698365,"comments": [],"pedidos": [],"fullName": "Con honor"}
     ```
    - Status code: 200 (OK)

 - 
Add new user
   - Method: POST
   - URL: https://localhost:8443/rest/user
   - Result: 
     ```sh
       |
     ```
    - Status code: 200 (OK)

## AdminController Guide
### 
 
