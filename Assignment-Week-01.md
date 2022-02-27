## Flow
_(หมายเหตุ : สมมติให้ Flow การทำงานนี้มี user ทำการ login อยู่แล้ว username : nuttapong)_
1. ค้นหาสินค้าด้วยคำว่า "Camper beetle" หน้าเพจแสดงสินค้าทั้งหมด 4 ชิ้น **_(endpoint : /api/search/{title})_**
2. เลือกสินค้าชิ้นที่ 2 เพื่อดูรายละเอียดสินค้า (id:2, รหัสสินค้า : 002) _**(endpoint : /api/get_product/{id})**_
3. เพิ่มสินค้าลงตะกร้าสินค้า โดยเลือกสินค้าจำนวน 1 ชิ้น (product_available_id:4, quantity:1, username:"nuttapong")  **_(endpoint : /api/add_to_cart)_**
4. แสดงรายการสินค้าในตะกร้าสินค้า _**(/api/cart_detail/{username})**_
5. กด checkout เพื่อแสดงข้อมูลที่อยู่การจัดส่ง _**(endpoint : /api/shipping_address/{username})**_
6. กด "ดำเนินการต่อ" เพื่อเลือกวิธีชำระเงิน โดยกำหนดมีให้เลือก 3 ช่องทาง เก็บเงินปลายทาง, หักบัญชีธนาคาร และบัตรเครดิต
   โดยเลือกชำระเงินด้วยบัตรเครดิต
7. กดยืนยันสั่งซื้อสินค้า
8. สรุปผลการซื้อสินค้า


## RESTful API
|Method|Url|Description|Sample Valid Request Body|Sample Valid Response Body|
|------|---|-----------|-------------------------|--------------------------|
|GET|/api/userinfo/{username}|Get User Info|JSON|JSON|
|GET|/api/shipping_address/{username}|Get Shipping Address|JSON|JSON|
|GET|/api/search/{title}|Search product|JSON|JSON|
|GET|/api/get_product/{id}|Product detail|JSON|JSON|
|POST|/api/add_to_cart|Add product to cart|JSON|JSON|
|GET|/api/cart_detail/{username}|Show products in cart|JSON|JSON|
|GET|/api/checkout|Get customer's shipping info and order summary|JSON|JSON|
|GET|/api/payment_method|Get payment method|JSON|JSON|
|PUT|/api/confirm_order|Confirm order|JSON|JSON|
|GET|/api/order_summary|Get order summary|JSON|JSON|

## TestCase