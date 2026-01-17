# GetSmartPost API Documentation v1.2
## Create Shipping Order Endpoint

This document describes the API for creating shipping orders through the GetSmartPost system. The API automatically routes orders to the appropriate service provider (MyOrder, Thailand Post, or MiddleMile) based on customer configuration and package weight.

---

## Quick Reference

| Item | Details |
|------|---------|
| **Endpoint** | `POST /api/webservice/additem_senddata_new.php` |
| **Authentication** | HTTP Basic Auth (username:password) |
| **Content-Type** | `application/json; charset=UTF-8` |
| **Success Code** | `201 Created` |
| **Weight Range** | 1g - 30,000g |
| **Barcode** | Auto-assigned (DO NOT send in request) |
| **Service Types** | M (MyOrder), L (ThaiPost), MM (MiddleMile) |

### Key Points

✅ **DO:**
- Send all required fields with proper validation
- Use UTF-8 encoding for Thai characters
- Include `referenceId` for your own tracking
- Handle HTTP status codes properly

❌ **DON'T:**
- Send `barcode` field (auto-assigned)
- Send weight > 30,000g
- Send invalid JSON format
- Reuse `referenceId` values

---

## Endpoint Information

| Property | Value |
|----------|-------|
| **URL** | `https://your-domain.com/api/webservice/additem_senddata_new.php` |
| **Method** | `POST` |
| **Content-Type** | `application/json; charset=UTF-8` |
| **Authentication** | HTTP Basic Authentication |
| **API Version** | 1.2 |

---

## Authentication

This API uses **HTTP Basic Authentication**.

### Headers Required

```
Authorization: Basic {base64_encoded_credentials}
Content-Type: application/json
```

### How to Generate Credentials

1. Combine your username and password with a colon: `username:password`
2. Encode the string using Base64
3. Add the prefix `Basic ` before the encoded string

**Example:**
```
Username: myuser
Password: mypassword
Combined: myuser:mypassword
Base64: bXl1c2VyOm15cGFzc3dvcmQ=
Header: Authorization: Basic bXl1c2VyOm15cGFzc3dvcmQ=
```

---

## Request Body

### Required Fields

| Field | Type | Max Length | Description |
|-------|------|------------|-------------|
| `shipperName` | string | 120 | Sender's name |
| `shipperAddress` | string | 300 | Sender's address |
| `shipperSubdistrict` | string | 70 | Sender's subdistrict (ตำบล/แขวง) |
| `shipperDistrict` | string | 100 | Sender's district (อำเภอ/เขต) |
| `shipperProvince` | string | 100 | Sender's province (จังหวัด) |
| `shipperZipcode` | string | 5 | Sender's postal code |
| `shipperEmail` | string | 255 | Sender's email |
| `shipperMobile` | string | 200 | Sender's phone number |
| `cusName` | string | 120 | Recipient's name |
| `cusAdd` | string | 300 | Recipient's address |
| `cusSub` | string | 70 | Recipient's subdistrict (ตำบล/แขวง) |
| `cusAmp` | string | 70 | Recipient's district (อำเภอ/เขต) |
| `cusProv` | string | 70 | Recipient's province (จังหวัด) |
| `cusZipcode` | string | 5 | Recipient's postal code |
| `cusTel` | string | 12 | Recipient's phone number |
| `productPrice` | number | - | Product price (0 = NON-COD, >0 = COD) |
| `productInbox` | string | 400 | Product description |
| `productWeight` | number | - | Product weight in grams (1-30,000) |
| `insuranceRatePrice` | number | - | Insurance declared value (0 = no insurance) |

### Optional Fields

| Field | Type | Max Length | Description |
|-------|------|------------|-------------|
| `cusEmail` | string | 255 | Recipient's email (default: "-" if not provided) |
| `referenceId` | string | - | Your reference ID for tracking (must be unique per customer) |
| `items` | string | 5000 | Product items detail (JSON string format, must be a string, not array) |

### Important Notes

- **DO NOT send `barcode` field** - Barcodes are automatically assigned by the system based on service type
- All text fields use UTF-8 encoding and support Thai characters
- String length validation uses multi-byte character counting (mb_strlen)
- `items` field must be a JSON string, not a JSON object/array

---

## Request Examples

### Example 1: NON-COD Order (No Cash on Delivery)

```json
{
  "shipperName": "บริษัท ABC จำกัด",
  "shipperAddress": "123 ถนนสุขุมวิท",
  "shipperSubdistrict": "คลองตัน",
  "shipperDistrict": "คลองเตย",
  "shipperProvince": "กรุงเทพมหานคร",
  "shipperZipcode": "10110",
  "shipperEmail": "sender@company.com",
  "shipperMobile": "0812345678",
  "cusName": "คุณสมชาย ใจดี",
  "cusAdd": "456 ถนนพหลโยธิน",
  "cusSub": "จตุจักร",
  "cusAmp": "จตุจักร",
  "cusProv": "กรุงเทพมหานคร",
  "cusZipcode": "10900",
  "cusTel": "0898765432",
  "cusEmail": "customer@email.com",
  "productPrice": 0,
  "productInbox": "เสื้อผ้า 2 ชิ้น",
  "productWeight": 500,
  "insuranceRatePrice": 0
}
```

### Example 2: COD Order (Cash on Delivery)

```json
{
  "shipperName": "ร้านค้าออนไลน์",
  "shipperAddress": "789 ถนนลาดพร้าว",
  "shipperSubdistrict": "จอมพล",
  "shipperDistrict": "จตุจักร",
  "shipperProvince": "กรุงเทพมหานคร",
  "shipperZipcode": "10900",
  "shipperEmail": "shop@example.com",
  "shipperMobile": "0812345678",
  "cusName": "คุณสมหญิง รักษ์ดี",
  "cusAdd": "321 ถนนรัชดาภิเษก",
  "cusSub": "ดินแดง",
  "cusAmp": "ดินแดง",
  "cusProv": "กรุงเทพมหานคร",
  "cusZipcode": "10400",
  "cusTel": "0876543210",
  "productPrice": 1500,
  "productInbox": "โทรศัพท์มือถือ",
  "productWeight": 300,
  "insuranceRatePrice": 0,
  "items": "{\"name\":\"iPhone Case\",\"qty\":\"1\",\"price\":\"1500\",\"weight\":\"300\"}",
  "referenceId": "ORDER-2024-001234"
}
```

### Example 3: MiddleMile (MM) Order

```json
{
  "shipperName": "บริษัท MM จำกัด",
  "shipperAddress": "999 ถนนรัชดาภิเษก",
  "shipperSubdistrict": "ดินแดง",
  "shipperDistrict": "ดินแดง",
  "shipperProvince": "กรุงเทพมหานคร",
  "shipperZipcode": "10400",
  "shipperEmail": "mm@company.com",
  "shipperMobile": "0812345678",
  "cusName": "คุณทดสอบ MM",
  "cusAdd": "888 ถนนสุขุมวิท",
  "cusSub": "คลองตัน",
  "cusAmp": "คลองเตย",
  "cusProv": "กรุงเทพมหานคร",
  "cusZipcode": "10110",
  "cusTel": "0898765432",
  "productPrice": 2500,
  "productInbox": "สินค้า MM",
  "productWeight": 15000,
  "insuranceRatePrice": 0,
  "referenceId": "MM-ORDER-001"
}
```

> **Note:** This example works only for customers pre-configured with `api_type = "MM"`. The system will automatically route to MiddleMile service regardless of weight.

### Example 4: Order with Insurance

```json
{
  "shipperName": "ร้านเครื่องประดับ",
  "shipperAddress": "555 ถนนสีลม",
  "shipperSubdistrict": "สีลม",
  "shipperDistrict": "บางรัก",
  "shipperProvince": "กรุงเทพมหานคร",
  "shipperZipcode": "10500",
  "shipperEmail": "jewelry@shop.com",
  "shipperMobile": "0891234567",
  "cusName": "คุณวิภา มีทรัพย์",
  "cusAdd": "999 ถนนเพชรบุรี",
  "cusSub": "มักกะสัน",
  "cusAmp": "ราชเทวี",
  "cusProv": "กรุงเทพมหานคร",
  "cusZipcode": "10400",
  "cusTel": "0823456789",
  "productPrice": 0,
  "productInbox": "สร้อยคอทองคำ",
  "productWeight": 100,
  "insuranceRatePrice": 50000
}
```

---

## CURL Examples

### Basic CURL Request

```bash
curl -X POST "https://your-domain.com/api/webservice/additem_senddata_new.php" \
  -H "Content-Type: application/json" \
  -u "your_username:your_password" \
  -d '{
    "shipperName": "Test Shipper",
    "shipperAddress": "123 Test Street",
    "shipperSubdistrict": "Bang Rak",
    "shipperDistrict": "Bang Rak",
    "shipperProvince": "Bangkok",
    "shipperZipcode": "10500",
    "shipperEmail": "shipper@test.com",
    "shipperMobile": "0812345678",
    "cusName": "Test Customer",
    "cusAdd": "456 Customer Road",
    "cusSub": "Chatuchak",
    "cusAmp": "Chatuchak",
    "cusProv": "Bangkok",
    "cusZipcode": "10900",
    "cusTel": "0898765432",
    "productPrice": 0,
    "productInbox": "Test Product",
    "productWeight": 500,
    "insuranceRatePrice": 0
  }'
```

---

## Response Format

### Success Response (HTTP 201)

```json
{
  "statuscode": "201",
  "message": "Create successful",
  "data": {
    "smartpost_trackingcode": "NO48-001-20240115123456-abc123",
    "barcode": "JB123456789TH",
    "service_type": "M",
    "productInbox": "Test Product",
    "productWeight": 500,
    "productPrice": 0,
    "shipperName": "Test Shipper",
    "shipperAddress": "123 Test Street",
    "shipperSubdistrict": "Bang Rak",
    "shipperDistrict": "Bang Rak",
    "shipperProvince": "Bangkok",
    "shipperZipcode": "10500",
    "shipperEmail": "shipper@test.com",
    "shipperMobile": "0812345678",
    "cusName": "Test Customer",
    "cusAdd": "456 Customer Road",
    "cusSub": "Chatuchak",
    "cusAmp": "Chatuchak",
    "cusProv": "Bangkok",
    "cusZipcode": "10900",
    "cusTel": "0898765432",
    "cusEmail": "-",
    "customer_code": "NO48-001",
    "cost": 25,
    "finalcost": 25,
    "order_status": "ลงทะเบียน",
    "items": "-",
    "insuranceRatePrice": 0,
    "referenceId": ""
  }
}
```

### Response Fields Explanation

| Field | Description | Notes |
|-------|-------------|-------|
| `smartpost_trackingcode` | GetSmartPost internal tracking code | Unique identifier for your reference |
| `barcode` | Tracking number | Use this for tracking on carrier website |
| `service_type` | Service type | `M` = MyOrder, `L` = ThaiPost, `MM` = MiddleMile |
| `cost` | Shipping cost | Base shipping cost (excluding COD fee) |
| `finalcost` | Total cost | Includes shipping + COD fee (if applicable) |
| `order_status` | Order status | "ลงทะเบียน" = Registered |
| `insuranceFee` | Insurance fee | Calculated if `insuranceRatePrice > 2000` |
| `referenceId` | Your reference ID | Echoed back if provided in request |

### Response Consistency

All service types (M, L, MM) return the same response structure. The only differences are:
- `service_type` field value (M, L, or MM)
- `barcode` format (varies by carrier)
- `cost` and `finalcost` (calculated based on customer pricing)

---

## Service Type Routing

The system automatically routes orders based on customer configuration (`api_type`) and package weight:

### Routing Logic

1. **MiddleMile (MM) Customers** - Pre-configured by GetSmartPost
   - **Weight Range:** All weights (1g - 30,000g)
   - **Service Type:** `MM`
   - **Barcode:** Auto-assigned from MM barcode bank
   - **Payment:** Credit only (no Prepaid option)
   - **Note:** MM customers are identified by `api_type = "MM"` in the system

2. **Standard Customers** - Based on weight
   - **Weight 1g - 14,000g:** Routes to **MyOrder (M)** - e-Parcel service
   - **Weight 14,001g - 30,000g:** Routes to **ThaiPost (L)** - Direct service
   - **Weight > 30,000g:** Not supported (returns error)

### Service Type Summary

| Customer Type | Weight Range | Service Type | Barcode Source | API Integration |
|---------------|--------------|--------------|----------------|-----------------|
| MiddleMile (MM) | 1g - 30,000g | **MM** | Auto-assigned (MM bank) | MiddleMile API |
| Standard | 1g - 14,000g | **M** | Auto-assigned (MyOrder) | MyOrder API |
| Standard | 14,001g - 30,000g | **L** | Auto-assigned (ThaiPost) | Thailand Post API |

> **Important:** 
> - **Do NOT send `barcode` field** in the request. Barcodes are automatically assigned by the system.
> - MiddleMile (MM) service must be pre-configured by GetSmartPost support team.
> - The system checks Thailand Post service availability before processing orders.

---

## Error Responses

### HTTP 400 - Bad Request

```json
{
  "statuscode": "400",
  "message": "Error description"
}
```

**Common 400 Errors:**

| Error Message | Cause | Solution |
|---------------|-------|----------|
| `Invalid JSON format` | Request body is not valid JSON or cannot be decoded | Check JSON syntax, ensure proper encoding |
| `shipperName invalid` | Missing, empty, or exceeds 120 characters | Provide valid shipper name (max 120 UTF-8 chars) |
| `shipperAddress invalid` | Missing, empty, or exceeds 300 characters | Provide valid address (max 300 UTF-8 chars) |
| `shipperSubdistrict invalid` | Missing, empty, or exceeds 70 characters | Provide valid subdistrict (max 70 UTF-8 chars) |
| `shipperDistrict invalid` | Missing, empty, or exceeds 100 characters | Provide valid district (max 100 UTF-8 chars) |
| `shipperProvince invalid` | Missing, empty, or exceeds 100 characters | Provide valid province (max 100 UTF-8 chars) |
| `shipperZipcode invalid` | Missing, empty, or exceeds 5 characters | Provide valid postal code (max 5 chars) |
| `shipperEmail invalid` | Missing, empty, or exceeds 255 characters | Provide valid email (max 255 chars) |
| `shipperMobile invalid` | Missing, empty, or exceeds 200 characters | Provide valid mobile number (max 200 chars) |
| `cusName invalid` | Missing, empty, or exceeds 120 characters | Provide valid customer name (max 120 UTF-8 chars) |
| `cusAdd invalid` | Missing, empty, or exceeds 300 characters | Provide valid address (max 300 UTF-8 chars) |
| `cusSub invalid` | Missing, empty, or exceeds 70 characters | Provide valid subdistrict (max 70 UTF-8 chars) |
| `cusAmp invalid` | Missing, empty, or exceeds 70 characters | Provide valid district (max 70 UTF-8 chars) |
| `cusProv invalid` | Missing, empty, or exceeds 70 characters | Provide valid province (max 70 UTF-8 chars) |
| `cusZipcode invalid` | Missing, empty, or exceeds 5 characters | Provide valid postal code (max 5 chars) |
| `cusTel invalid` | Missing, empty, or 13+ characters | Provide valid phone (max 12 chars) |
| `productPrice invalid` | Missing or not numeric | Provide numeric value (0 or positive number) |
| `productInbox invalid` | Missing, empty, or exceeds 400 characters | Provide valid description (max 400 UTF-8 chars) |
| `productWeight invalid` | Missing, not numeric, or out of range | Provide numeric value (1-30000 grams) |
| `insuranceRatePrice invalid` | Missing or not numeric | Provide numeric value (0 or positive) |
| `items invalid` | Not a string or exceeds 5000 characters | Provide JSON string format (max 5000 chars) |
| `referenceId is duplicate, Please use another referenceId` | referenceId already exists for this customer | Use a unique referenceId |
| `Don't Send Barcode anymore, Please follow new API-Document` | `barcode` field included in request | Remove barcode field - it's auto-assigned |
| `Error empty barcode - No available barcodes in barcode bank...` | MM customer but no barcodes available | Contact support to seed barcode tables |
| `MiddleMile API Error: Invalid response` | MM API returned invalid response | Contact support |
| `MiddleMile : {message}` | MM API error | Check error message details |
| `productWeight invalid.` | Weight is 0, negative, or > 30,000g | Provide weight between 1-30,000 grams |

### HTTP 401 - Unauthorized

```
Not authorized
```

**Cause:** Invalid username or password

**Solution:** Check your credentials

### HTTP 403 - Forbidden

```json
{
  "statuscode": "403",
  "message": "Access denied"
}
```

**Cause:** Account is restricted

**Solution:** Contact GetSmartPost support

### HTTP 503 - Service Unavailable

```json
{
  "statuscode": "503",
  "message": "Error, Please contact your support."
}
```

**Common Causes:**
- Database connection error
- Order insertion failed after API call succeeded
- MyOrder token refresh failed
- Internal system error

**Solution:** 
- Retry the request
- If persistent, contact support with the `smartpost_trackingcode` if available
- Note: If order was created in external API but failed in database, it will be automatically cancelled

### HTTP 504 - Gateway Timeout

```json
{
  "message": "ขณะนี้ระบบไปรษณีย์ไทยมีปัญหาไม่สามารถเชื่อมต่อได้ ลูกค้าสามารถติดต่อสอบถามที่เบอร์ Call Center 0814878448"
}
```

**Cause:** Thailand Post system is temporarily unavailable

**Solution:** Wait and retry later

---

## COD vs NON-COD

| Type | productPrice | Description |
|------|--------------|-------------|
| **NON-COD** | `0` | No cash collection, delivery only |
| **COD** | `> 0` | Cash on Delivery - collect payment from recipient |

### COD Requirements

When `productPrice > 0`, it is recommended to include the `items` field:

```json
{
  "productPrice": 1500,
  "items": "{\"name\":\"Product Name\",\"qty\":\"1\",\"price\":\"1500\",\"weight\":\"500\"}"
}
```

---

## Insurance

| insuranceRatePrice | Insurance Status |
|--------------------|------------------|
| `0` - `2000` | No insurance |
| `> 2000` | Insurance enabled |

When insurance is enabled, you declare the value of items for insurance coverage.

---

## Items Field Format

The `items` field accepts a **JSON string** (not a JSON object/array) with product details.

### Important
- The `items` field must be a **string**, not a JSON object
- Maximum length: 5,000 characters
- If not provided, defaults to `"-"`

### Single Item Example

```json
{
  "items": "{\"name\":\"Product Name\",\"qty\":\"1\",\"price\":\"500\",\"weight\":\"200\"}"
}
```

### Multiple Items Example

```json
{
  "items": "[{\"name\":\"Item 1\",\"qty\":\"2\",\"price\":\"100\",\"weight\":\"50\"},{\"name\":\"Item 2\",\"qty\":\"1\",\"price\":\"300\",\"weight\":\"100\"}]"
}
```

### Items Field Structure

The JSON string can contain:
- `name` - Product name (string)
- `qty` - Quantity (string or number)
- `price` - Price per item (string or number)
- `weight` - Weight per item in grams (string or number)

**Note:** The exact structure may vary. The system stores this as-is for reference purposes.

---

## Reference ID (Optional)

The `referenceId` field allows you to track orders using your own order ID:

- Must be unique across all your orders
- If duplicate, API returns error
- Useful for matching orders with your system

```json
{
  "referenceId": "YOUR-ORDER-ID-12345"
}
```

---

## Weight Limits and Validation

| Weight Range | Service Type | Notes |
|--------------|-------------|-------|
| 1g - 14,000g | **M** (MyOrder) | Standard customers only |
| 14,001g - 30,000g | **L** (ThaiPost) | Standard customers only |
| 1g - 30,000g | **MM** (MiddleMile) | MM customers only (all weights) |
| 0g or negative | ❌ Error | Invalid weight |
| > 30,000g | ❌ Error | Not supported |

### Weight Validation Rules

- Must be a numeric value
- Must be greater than 0
- Must be 30,000g or less
- Decimal values are accepted (e.g., 500.5)

---

## Integration Code Examples

### PHP Example

```php
<?php
$url = "https://your-domain.com/api/webservice/additem_senddata_new.php";
$username = "your_username";
$password = "your_password";

$data = [
    "shipperName" => "Test Shipper",
    "shipperAddress" => "123 Test Street",
    "shipperSubdistrict" => "Bang Rak",
    "shipperDistrict" => "Bang Rak",
    "shipperProvince" => "Bangkok",
    "shipperZipcode" => "10500",
    "shipperEmail" => "shipper@test.com",
    "shipperMobile" => "0812345678",
    "cusName" => "Test Customer",
    "cusAdd" => "456 Customer Road",
    "cusSub" => "Chatuchak",
    "cusAmp" => "Chatuchak",
    "cusProv" => "Bangkok",
    "cusZipcode" => "10900",
    "cusTel" => "0898765432",
    "productPrice" => 0,
    "productInbox" => "Test Product",
    "productWeight" => 500,
    "insuranceRatePrice" => 0
];

$ch = curl_init($url);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($data));
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    'Content-Type: application/json'
]);
curl_setopt($ch, CURLOPT_USERPWD, "$username:$password");

$response = curl_exec($ch);
$httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
curl_close($ch);

$result = json_decode($response, true);

if ($httpCode == 201) {
    echo "Order created successfully!";
    echo "Tracking Number: " . $result['data']['barcode'];
} else {
    echo "Error: " . $result['message'];
}
?>
```

### JavaScript/Node.js Example

```javascript
const axios = require('axios');

const url = 'https://your-domain.com/api/webservice/additem_senddata_new.php';
const username = 'your_username';
const password = 'your_password';

const orderData = {
    shipperName: "Test Shipper",
    shipperAddress: "123 Test Street",
    shipperSubdistrict: "Bang Rak",
    shipperDistrict: "Bang Rak",
    shipperProvince: "Bangkok",
    shipperZipcode: "10500",
    shipperEmail: "shipper@test.com",
    shipperMobile: "0812345678",
    cusName: "Test Customer",
    cusAdd: "456 Customer Road",
    cusSub: "Chatuchak",
    cusAmp: "Chatuchak",
    cusProv: "Bangkok",
    cusZipcode: "10900",
    cusTel: "0898765432",
    productPrice: 0,
    productInbox: "Test Product",
    productWeight: 500,
    insuranceRatePrice: 0
};

axios.post(url, orderData, {
    headers: {
        'Content-Type': 'application/json'
    },
    auth: {
        username: username,
        password: password
    }
})
.then(response => {
    console.log('Order created successfully!');
    console.log('Tracking Number:', response.data.data.barcode);
})
.catch(error => {
    console.error('Error:', error.response.data.message);
});
```

### Python Example

```python
import requests
import json

url = "https://your-domain.com/api/webservice/additem_senddata_new.php"
username = "your_username"
password = "your_password"

order_data = {
    "shipperName": "Test Shipper",
    "shipperAddress": "123 Test Street",
    "shipperSubdistrict": "Bang Rak",
    "shipperDistrict": "Bang Rak",
    "shipperProvince": "Bangkok",
    "shipperZipcode": "10500",
    "shipperEmail": "shipper@test.com",
    "shipperMobile": "0812345678",
    "cusName": "Test Customer",
    "cusAdd": "456 Customer Road",
    "cusSub": "Chatuchak",
    "cusAmp": "Chatuchak",
    "cusProv": "Bangkok",
    "cusZipcode": "10900",
    "cusTel": "0898765432",
    "productPrice": 0,
    "productInbox": "Test Product",
    "productWeight": 500,
    "insuranceRatePrice": 0
}

response = requests.post(
    url,
    json=order_data,
    auth=(username, password),
    headers={'Content-Type': 'application/json'}
)

if response.status_code == 201:
    result = response.json()
    print("Order created successfully!")
    print(f"Tracking Number: {result['data']['barcode']}")
else:
    result = response.json()
    print(f"Error: {result['message']}")
```

---

## Troubleshooting

### Common Integration Issues

1. **"Invalid JSON format" Error**
   - Ensure request body is valid JSON
   - Check for trailing commas
   - Verify Content-Type header is `application/json`
   - Use UTF-8 encoding for Thai characters

2. **"Not authorized" Error**
   - Verify username and password are correct
   - Check Base64 encoding of credentials
   - Ensure Basic Auth header format: `Authorization: Basic {base64_string}`

3. **"Don't Send Barcode anymore" Error**
   - Remove `barcode` field from request
   - Barcodes are auto-assigned by the system

4. **"Error empty barcode" (MM customers)**
   - Contact support to seed barcode tables
   - Tables: `tb_thaipostbarcodebank_MM_WA` (COD) or `tb_thaipostbarcodebank_MM_WB` (NON-COD)

5. **Field Validation Errors**
   - Check character limits (using UTF-8 multi-byte counting)
   - Ensure numeric fields are actual numbers, not strings
   - Verify all required fields are present

6. **Service Type Not Expected**
   - MM customers: Always get `MM` service type
   - Standard customers: Service type depends on weight
   - Contact support to verify customer configuration

### Testing Recommendations

1. **Start with NON-COD orders** (productPrice = 0)
2. **Test with minimal required fields** first**
3. **Gradually add optional fields** (items, referenceId, cusEmail)
4. **Test with different weights** to verify routing
5. **Save the `smartpost_trackingcode`** from responses for troubleshooting

### Response Handling Best Practices

1. **Always check HTTP status code** before processing response
2. **Parse JSON response** and check for `statuscode` field
3. **Save `barcode`** for tracking purposes
4. **Save `smartpost_trackingcode`** for internal reference
5. **Handle errors gracefully** and log error messages
6. **Implement retry logic** for 504 errors (Thailand Post unavailable)

---

## Support

For technical support or questions:

- **Call Center:** 0814878448
- **Email:** support@getsmartpost.com

When contacting support, please provide:
- `smartpost_trackingcode` (if available)
- `referenceId` (if you sent one)
- Error message and HTTP status code
- Request payload (without credentials)

---

## System Behavior

### Pre-Request Checks

1. **Thailand Post Status Check**
   - The system checks Thailand Post service availability before processing
   - If unavailable, returns HTTP 504 with Thai message
   - This check has a 5-second timeout

2. **JSON Validation**
   - Request body must be valid JSON
   - Returns HTTP 400 if JSON is invalid

3. **Authentication**
   - HTTP Basic Authentication required
   - Returns HTTP 401 if credentials are invalid

### Order Processing Flow

1. Validate all required fields
2. Check customer type (`api_type`)
3. Determine service routing (MM, MyOrder, or ThaiPost)
4. Auto-assign barcode based on service type and COD/NON-COD
5. Send order to appropriate external API (if applicable)
6. Save order to database
7. Return success response with tracking information

### Error Recovery

- If order is created in external API but database save fails, the system automatically cancels the order in the external API
- This prevents orphaned orders in external systems

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01-01 | Initial release |
| 1.1 | 2025-01-05 | Added MiddleMile (MM) service type support |
| 1.2 | 2025-01-XX | Enhanced documentation with detailed error messages and routing logic |

---

## Appendix: Field Validation Summary

| Field | Required | Type | Validation |
|-------|----------|------|------------|
| shipperName | ✅ | string | max 120 chars |
| shipperAddress | ✅ | string | max 300 chars |
| shipperSubdistrict | ✅ | string | max 70 chars |
| shipperDistrict | ✅ | string | max 100 chars |
| shipperProvince | ✅ | string | max 100 chars |
| shipperZipcode | ✅ | string | max 5 chars |
| shipperEmail | ✅ | string | max 255 chars |
| shipperMobile | ✅ | string | max 200 chars |
| cusName | ✅ | string | max 120 chars |
| cusAdd | ✅ | string | max 300 chars |
| cusSub | ✅ | string | max 70 chars |
| cusAmp | ✅ | string | max 70 chars |
| cusProv | ✅ | string | max 70 chars |
| cusZipcode | ✅ | string | max 5 chars |
| cusTel | ✅ | string | max 12 chars (< 13) |
| cusEmail | ❌ | string | max 255 chars |
| productPrice | ✅ | number | numeric, >= 0 |
| productInbox | ✅ | string | max 400 chars |
| productWeight | ✅ | number | numeric, 1-30000 |
| insuranceRatePrice | ✅ | number | numeric, >= 0 |
| items | ❌ | string | max 5000 chars, JSON string format (not object/array) |
| referenceId | ❌ | string | unique per customer, must be > 1 char if provided |
| barcode | ❌ | - | **DO NOT SEND** - Auto-assigned by system |

