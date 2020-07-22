### ⚠ Update

#### ⚒ [Response vấn tin tài khoản](#response-succeed)

##### Cũ

```json
{
  "fullname": "luu",
  "email": "hlluu@gmail.com",
  "account_number": "12345",
  "type": {
    "type": "Buffer",
    "data": [1]
  }
}
```

##### Mới

```json
{
  "fullname": "luu",
  "email": "hlluu@gmail.com",
  "account_number": "12345",
  "type": 1
}
```

#### ⚒ API chuyển tiền NKLBank

##### 1. transaction_type = '-' không còn khả dụng.

Chỉ còn `transaction_type = '+'` để chuyển tiền và `transaction_type = '?'` vấn tin tài khoản.

##### 2. Gửi thêm `note`, `charge_include` trong axios.post(data)

Ví dụ:

```js
// trước đây bạn có
const data = {
  transaction_type: "+",
  source_account:"",
  target_account:"",
  amount_money:,
};

await axios.post(url, { data, signed_data }, headers).then().catch();

// bây giờ bạn thêm note, charge_include vào data thế này
const data = {
  transaction_type: "+",
  source_account:"",
  target_account:"",
  amount_money:,
  note: "thanks for helping me out",
  charge_include: true,
};

await axios.post(url, { data, signed_data }, headers).then().catch();

// charge_include: phí trong, người chuyển trả phí. Phí được trả cho ngân hàng thực hiện giao dịch.

// amount_money: số tiền thực target_account (của nklbank) nhận được. Chắc bạn nên xử lý `amount_money` trước:
// if(charge_include) target_account+=amount_money
// else amount_money-=your fee, target_account+=amount_money

// NKL nhận được `data` sẽ cộng một cục tiền cho `target_account`, không trừ phí gì cả. Vì ngân hàng nào trừ phí, ngân hàng đó hưởng tiền phí. 
// charge_include: để mark cho vui thôi chứ vô dụng bên nklbank : ))


```


***
### 1. Response from API

#### **response (error)**

```js
// Nếu request quá hạn (2 phút) - bạn không cần quá bận tâm
res.status(401).json({ msg: "Request expired" });

// Nếu hash trong req.headers sai - bạn không cần quá bận tâm
res.status(401).json({ msg: "Unoriginal package warning" });

// Nếu không tồn tại account trong database nklbank
res.status(403).json({ msg: "Cannot find such account" });

// Trong giao dịch $
// Nếu chuyển tiền từ nklbank account sang mpbank/sq2bank
// và nklbank account không đủ tiền chuyển
res.status(403).json({ msg: "Not enough money to process transaction" });

// Trong giao dịch $ có chữ ký,
// Nếu chữ ký không hợp lệ
res.status(401).json({ msg: "Signature could not be verified" });

// Với lỗi 500 - internal error. Lỗi này nklbank không nhả, (không có res.status(500).send() nào cả)
// Một ví dụ ccuar internal error là khi partner_code không chính xác -> quăng lỗi:
// "Cannot destructure property 'secret_key' of 'rows[0]' as it is undefined."
```

#### **response (succeed)**

```js
// transaction_type = "?" -> truy vấn thông tin tài khoản
res.status(200).json({ fullname, email, account_number, type });
// type = 0, tài khoản thanh toán; else
```

Ví dụ

```json
{
  "fullname": "luu",
  "email": "hlluu@gmail.com",
  "account_number": "12345",
  "type": 1
}
```

```js
// transaction_type != "?" -> giao dịch tiền

const info = {
  msg: `Transaction succeeded. Online contract stored with keyID = ${keyid}`,
  ret: ret,
};
const sign = await signpgp.sign(info);
res.status(200).json({ info, sign });
```

Ví dụ

```json
{
  "info": {
    "msg": "Transaction succeeded. Online contract stored with keyID = 40cead4368ba4bef",
    "ret": {
      "fieldCount": 0,
      "affectedRows": 1,
      "insertId": 0,
      "serverStatus": 34,
      "warningCount": 0,
      "message": "(Rows matched: 1  Changed: 1  Warnings: 0",
      "protocol41": true,
      "changedRows": 1
    }
  },
  "sign": "\r\n-----BEGIN PGP SIGNED MESSAGE-----\r\nHash: SHA512\r\n\r\n{\"msg\":\"Transaction succeeded. Online contract stored with keyID = 40cead4368ba4bef\",\"ret\":{\"fieldCount\":0,\"affectedRows\":1,\"insertId\":0,\"serverStatus\":34,\"warningCount\":0,\"message\":\"(Rows matched: 1  Changed: 1  Warnings: 0\",\"protocol41\":true,\"changedRows\":1}}\r\n-----BEGIN PGP SIGNATURE-----\r\nVersion: OpenPGP.js v4.10.4\r\nComment: https://openpgpjs.org\r\n\r\nwpwEAQEKAAYFAl7gy3AACgkQVY+hc4Qg8oJA0AP+O+V8CUfIObx+vB+2XP2a\r\n263E5LJfloJ4+tuNB8uYQisWhoW7/7luue48BJfXQ4WpMBhQ6bWeEj3HRiy/\r\n2bYtFF+bENgI8jgoU9e50rzRvh7OXz3HgWC4FeKG5nMFjJADvkmozq6SEl3Q\r\ngdf9OmOYPRDTLwTKcXDo0lH8ALD7Mvo=\r\n=4pd6\r\n-----END PGP SIGNATURE-----\r\n"
}
```

### 2. Tài khoản mẫu để kiểm tra

| account_number | username  |
| -------------- | --------- |
| 69324          | ngankhanh |
| 98454          | hoangnhi  |
| 82729          | admin     |
| 97433          | admin     |

# Phụ lục

### S2QBank sample accounts

| account_number |
| -------------- |
| 1592951381     |
| 1596891106     |
| 1601982442     |
| 1592399787     |


### MPBank sample accounts

| account_number |
| -------------- |
| 1592383172566|
| 1592383172112|
