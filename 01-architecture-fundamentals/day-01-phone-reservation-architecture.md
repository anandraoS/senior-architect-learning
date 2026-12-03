Day 1, iPhone reservation system architecture. 
Problem statement: ten customers are trying to purchase three available iPhones simultaneously. The system must prevent overselling. Allow customers to add products to their carts without reserving stock. Reserve inventory when a customer starts checkout. Give the customer three minutes to complete payment. Release inventory when payment fails or the reservation expires. Confirm the order only after valid payment success.
Functional requirements: 
    1. Customers can view products, 
    2. add products to cart, 
    3. reserve inventory at checkout, 
    4. enforce three-minute payment deadline, 
    5. confirm order on valid payment, 
    6. release inventory on failure or expiry, 
    7. prevent duplicate orders from duplicate callbacks, 
    8. prevent overselling with concurrency.
