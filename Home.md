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
   - Method: 
   - URL: 
   - Result: 
     ```sh
       { Me da error}
     ```
    - Status code: 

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
       Cart Empty
     ```
    - Status code: 200 (OK)

 - add to cart
   - Method: PUT
   - URL: https://localhost:8443/rest/cart
   - Result: 
     ```sh
       Product added to cart
     ```
    - Status code: 200 (OK)

## AdminController Guide
### 
 
