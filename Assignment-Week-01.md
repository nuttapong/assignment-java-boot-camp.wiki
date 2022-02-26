## Flow
1. ค้นหาสินค้าด้วยคำว่า "Camper beetle" หน้าเพจแสดงสินค้าทั้งหมด 4 ชิ้น
2. กดเลือกสินค้าชิ้นที่ 2 เพื่อดูรายละเอียดสินค้า (รหัสสินค้า : 002)
3. กดเพิ่มสินค้าลงตะกร้าสินค้า โดยเลือกสินค้า 1 ชิ้น หน้าเพจแสดงรายการสินค้าในตะกร้า
4. กดปุ่ม checkout เพื่อแสดงข้อมูลที่อยู่การจัดส่ง (หมายเหตุ:ระบบมีข้อมูลที่อยู่จัดส่งของสมาชิกอยู่แล้ว)
5. กดปุ่ม "ดำเนินการต่อ" เพื่อเลือกวิธีชำระเงิน โดยกำหนดมีให้เลือก 3 ช่องทาง เก็บเงินปลายทาง, หักบัญชีธนาคาร และบัตรเครดิต
   โดยเลือกชำระเงินด้วยบัตรเครดิต
6. กดยืนยันสั่งซื้อสินค้า
7. สรุปผลการซื้อสินค้า


## RESTful API
|Method|Url|Description|Sample Valid Request Body|Sample Valid Response Body|
|------|---|-----------|-------------------------|--------------------------|
|GET|/api/userinfo/{username}|Get User Info|JSON|JSON|
|GET|/api/shipping_address/{username}|Get Shipping Address|JSON|JSON|
|GET|/api/search/{title}|Search product|JSON|JSON|
|GET|/api/get_product/{id}|Product detail|JSON|JSON|
|POST|/api/add_order|Add product to cart|JSON|JSON|
|GET|/api/cart_detail|Show products in cart|JSON|JSON|
|GET|/api/checkout|Get customer's shipping info and order summary|JSON|JSON|
|GET|/api/payment_method|Get payment method|JSON|JSON|
|PUT|/api/confirm_order|Confirm order|JSON|JSON|
|GET|/api/order_summary|Get order summary|JSON|JSON|

## TestCase