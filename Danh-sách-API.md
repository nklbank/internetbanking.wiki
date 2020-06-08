### Mục lục
- [1. Phan he customer](#1-phan-he-customer)
  * [1.1 Dang nhap](#11-dang-nhap)
  * [1.0 Xem thong tin ca nhan](#10-xem-thong-tin-ca-nhan)
  * [1.2 Liet ke danh sach tai khoan cua nguoi dung](#12-liet-ke-danh-sach-tai-khoan-cua-nguoi-dung)
  * [1.3 Thiet lap danh sach nguoi nhan](#13-thiet-lap-danh-sach-nguoi-nhan)
  * [1.4 Chuyen khoan](#14-chuyen-khoan)
    + [1.4.1 Chuyen khoan noi bo](#141-chuyen-khoan-noi-bo)
    + [1.4.2 Chuyen khoan lien ngan hang](#142-chuyen-khoan-lien-ngan-hang)
  * [1.5 Quan ly nhac no](#15-quan-ly-nhac-no)
    + [1.5.1 Tao nhac no](#151-tao-nhac-no)
    + [1.5.2 Xem danh sach no](#152-xem-danh-sach-no)
    + [1.5.3 Huy nhac no](#153-huy-nhac-no)
    + [1.5.4 Thanh toan nhac no](#154-thanh-toan-nhac-no)
  * [1.6 Xem lich su giao dich cua 1 tai khoan](#16-xem-lich-su-giao-dich-cua-1-tai-khoan)
  * [1.7 Doi mat khau](#17-doi-mat-khau)
  * [1.8 Quen mat khau](#18-quen-mat-khau)
- [2. Phan he employee](#2-phan-he-employee)
  * [2.1 Tao tai khoan khach hang](#21-tao-tai-khoan-khach-hang)
  * [2.2 Nap tien vao 1 tai-khoan bat ky](#22-nap-tien-vao-1-tai-khoan-bat-ky)
  * [2.3 Xem lich su giao dich cua 1 tai khoan khach hang](#23-xem-lich-su-giao-dich-cua-1-tai-khoan-khach-hang)
- [4. Phan he quan tri vien - administrator](#4-phan-he-quan-tri-vien---administrator)
  * [4.1 Quan ly danh sach nhan vien](#41-quan-ly-danh-sach-nhan-vien)
  * [4.2 Xem danh sach giao dich trong thang voi cac ngan hang khac](#42-xem-danh-sach-giao-dich-trong-thang-voi-cac-ngan-hang-khac)

## 1. Phân hệ customer
### 1.1 Đăng nhập
POST - http://localhost:3000/api/auth

**req.headers**: none

**req.body**:

```js
const { username, password } = req.body
```
**response (succeed)**
```js
res.status(200).json({accessToken, refreshToken});
```

Ví dụ
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MTYwOTkxNCwiZXhwIjoxNTkxNjEwNTE0fQ.0qErq3xIwbWKXWn_Dl7ueowfpN51VNr0YyipXIfI4aY",
    "refreshToken": "hZ5PahVJp2gOL4sV3Aoh5A24k6qGRF51yMGDovFA5pp9ZKT1ImlASS3mqEemQEg56xx7yWix8IeHAGqY"
}
```
**response (fail)**
```js
res.status(403).send("Wrong username.");
res.status(403).send("Wrong password.");
res.status(401).send(error.message); // lỗi trong quá trình query
``` 
### 1.0 Xem thông tin cá nhân
GET - http://localhost:3000/api/customer/

**req.headers**:
```js
req.headers['x-access-token'] = accessToken
```
Ví dụ
```json
"x-access-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MTYwOTkxNCwiZXhwIjoxNTkxNjEwNTE0fQ.0qErq3xIwbWKXWn_Dl7ueowfpN51VNr0YyipXIfI4aY"
```
**response (succeed)** 
```js
res.status(200).json({username, password, fullname, email});
```
Ví dụ
```json
{
        "username": "ngankhanh",
        "password": "$2a$08$Y7ByEvhbQBt4LsO/95znouhmE..W3C0rb7kG0Dua2a5HhxTBvtGbS",
        "fullname": "NGUYEN THI NGAN KHANH",
        "email": "ngankhanh98@hcmus.com"
}
```
### 1.2 Liệt kê danh sách tài khoản của người dùng
GET - http://localhost:3000/api/customer/accounts

**req.headers**:
```js
req.headers['x-access-token'] = accessToken
```
Ví dụ
```json
"x-access-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MTYwOTkxNCwiZXhwIjoxNTkxNjEwNTE0fQ.0qErq3xIwbWKXWn_Dl7ueowfpN51VNr0YyipXIfI4aY"
```
**response (succeed)**
```js
res.status(200).json({account_number, account_balance, type, customer_username, close_date, open_date});
```
Ví dụ
```json
[
    {
        "account_number": "69324",
        "account_balance": "20000",
        "type": {
            "type": "Buffer",
            "data": [
                0
            ]
        },
        "customer_username": "ngankhanh",
        "open_date": "0000-00-00 00:00:00",
        "close_date": "0000-00-00 00:00:00"
    }
]
```
**response (fail)**
```js
res.status(401).json(error);
```
### 1.3 Thiết lập danh sách người nhận
POST - http://localhost:3000/api/customer/add-beneficiary

**req.headers**:
```js
req.headers['x-access-token'] = accessToken
```
Ví dụ
```json
"x-access-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MTYwOTkxNCwiZXhwIjoxNTkxNjEwNTE0fQ.0qErq3xIwbWKXWn_Dl7ueowfpN51VNr0YyipXIfI4aY"
```
**response (succeed)**
```js
res.status(200).json(ret);
```
Ví dụ
```json
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "",
    "protocol41": true,
    "changedRows": 0
}
```
**response (fail)**
```js
res.status(401).json(error);
res.status(403).json({""msg"":""Not found such beneficiary account""});
```
### 1.4 Chuyển khoản
#### 1.4.1 Chuyển khoản nội bộ
#### 1.4.2 Chuyển khoản liên ngân hàng
### 1.5 Quản lý nhắc nợ
#### 1.5.1 Tạo nhắc nợ
#### 1.5.2 Xem danh sách nợ
#### 1.5.3 Huỷ nhắc nợ
#### 1.5.4 Thanh toán nhắc nợ
### 1.6 Xem lịch sử giao dịch của 1 tài khoản
### 1.7 Đổi mật khẩu
### 1.8 Quên mật khẩu
## 2. Phân hệ employee
### 2.1 Tạo tài khoản khách hàng
### 2.2 Nạp tiền vào 1 tài-khoản bất kỳ
### 2.3 Xem lịch sử giao dịch của 1 tài khoản khách hàng
## 4. Phân hệ quản trị viên - administrator
### 4.1 Quản lý danh sách nhân viên
### 4.2 Xem danh sách giao dịch trong tháng với các ngân hàng khác