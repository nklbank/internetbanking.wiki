## Luồng hoạt động

### Bước 1. Login

**Method**: POST /api/auth

**req.body**

```json
{
  "username": "ngankhanh",
  "password": "ngankhanh"
}
```

**response (success)**

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MjAwODEyOSwiZXhwIjoxNTkyMDA4NzI5fQ.OJgn4Vrcj9RFt0KZSHIoPokuv2UicEIxXnehzngvRy0",
  "refreshToken": "bKC2QN5mHEnUBQXPaLRecYbX8kp3ki9ty5CeDA5pGXP0rVBLogfamcMgH6J7e17eE3qrJ6fWWT1mpiJ9"
}
```

### Bước 2. Dùng `accessToken` get resource từ server

Ví dụ là get detail của username (chính mình)

**Method:** GET /api/customer

**req.headers**

```js
req.headers["x-access-token"] = accessToken;
```

```json
"x-access-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MjAwODEyOSwiZXhwIjoxNTkyMDA4NzI5fQ.OJgn4Vrcj9RFt0KZSHIoPokuv2UicEIxXnehzngvRy0",
```

### Bước 3. Hơn 10 phút sau, `accessToken` hết hạn, bước 2 error -> cần refresh lại token

**Method:** POST /api/auth/refresh

**req.body**

```js
const { accessToken, refreshToken } = req.body;
// lấy  accessToken, refreshToken từ response của login
// accessToken này hết hạn.
```

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MjAwODEyOSwiZXhwIjoxNTkyMDA4NzI5fQ.OJgn4Vrcj9RFt0KZSHIoPokuv2UicEIxXnehzngvRy0",
  "refreshToken": "bKC2QN5mHEnUBQXPaLRecYbX8kp3ki9ty5CeDA5pGXP0rVBLogfamcMgH6J7e17eE3qrJ6fWWT1mpiJ9"
}
```

**response (success)**

```js
// accessToken mới
res.json({ accessToken });
```

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MjAwODgyMywiZXhwIjoxNTkyMDA5NDIzfQ.OSmlHHoK7KXu0K6f1OAm8lDtvxH2AWp81I2357a0sv0"
}
```

### Bước 4. Quay lại bước 2 với `accessToken` mới

accessToken cũ (req.headers)

```json
{
  "x-access-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MjAwODEyOSwiZXhwIjoxNTkyMDA4NzI5fQ.OJgn4Vrcj9RFt0KZSHIoPokuv2UicEIxXnehzngvRy0"
}
```

accessToken mới (req.headers)

```json
{
  "x-access-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MjAwODgyMywiZXhwIjoxNTkyMDA5NDIzfQ.OSmlHHoK7KXu0K6f1OAm8lDtvxH2AWp81I2357a0sv0"
}
```

## Thông tin cần thiết
1. accessToken hết hạn trong 10 phút (nhưng có thể chỉnh sửa trong code)
```json
config/default.json
-----------
"auth": {
    "key": "secretKey",
    "expiresIn": "10m",
    "RFSZ": 80
  },
```