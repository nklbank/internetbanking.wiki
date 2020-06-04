# Cách kiểm tra NKL bank API (WebNC GK)
Hướng dẫn cách kiểm tra API của NKL bank, sử dụng client mẫu là của MPBank

## Chuẩn bị 
### Source code
Bạn cần 2 source code: **API NKLBank code** và **MPBank client-side code**

```bash
# Clone, install, run API NKLBank
$ git clone https://github.com/hhoangluu/internetbanking
$ cd internetbanking
$ git checkout master
$ npm i
$ npm start

```
API NKLBank đang chạy ở http://localhost:3000

```bash
# Clone, install, run MPBank client-side code
$ git clone https://github.com/ngankhanh98/internet-banking-parner
$ cd internet-banking-parner
$ git checkout mpbank
$ npm i
$ npm start

```
Server giả lập của MPBank đã được dựng ở http://localhost:5000

### Postman file

```bash
$ cd internet-banking-parner
```
Tìm tập tin **mpbank.postman_collection.json**, import vào Postman, chạy. Kết quả nên là thế này:

![](https://i.imgur.com/MMhpMTt.png)
