# Mục lục

- [1. Lấy danh sách người nhận](#1-Lấy-danh-sách-người-nhận)
- [2. Xóa/sửa danh sách người nhận](#1-Xóa-sửa-danh-sách-người-nhận)

---

### 1. Lấy danh sách người nhận

GET - http://localhost:3000/api/customer/beneficiaries

**req.headers**:

```js
req.headers["x-access-token"] = accessToken;
```

Ví dụ

```json
"x-access-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im5nYW5raGFuaCIsImlhdCI6MTU5MTYwOTkxNCwiZXhwIjoxNTkxNjEwNTE0fQ.0qErq3xIwbWKXWn_Dl7ueowfpN51VNr0YyipXIfI4aY"
```

**response (succeed)**

```json
[
  {
    "customer_username": "ngankhanh",
    "beneficiary_account": "00051027",
    "beneficiary_name": "USER 2",
    "partner_bank": "s2qbank",
    "key": 1
  },
  {
    "customer_username": "ngankhanh",
    "beneficiary_account": "12345",
    "beneficiary_name": "luu",
    "partner_bank": null,
    "key": 2
  }
]
```

### 2. Xóa/sửa danh sách người nhận

GET - http://localhost:3000/api/customer/update-beneficiary

**req.body**

```json
{
  "array": [
    {
      "beneficiary_account": "97433",
      "type": "del"
    },
    {
      "beneficiary_account": "75675",
      "new_name": "HOANG LUU",
      "type": "update"
    },
    {
      "beneficiary_account": "159167952513",
      "type": "update",
      "new_name": "Linh best friend"
    }
  ]
}
```

**response**

```js
// if succeed
res.status(200).json({ msg: "Changes saved" });
// if error
res.status(401).json(error);
```
