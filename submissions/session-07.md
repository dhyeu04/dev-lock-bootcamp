# Session 07 - DApps, Wallet & Testnet Transactions

- **Student:** Đỗ Duy Hiếu
- **GitHub:** https://github.com/<TÊN_GITHUB_CỦA_BẠN>
- **Submitted:** 2026-12-01
- **Commit:** https://github.com/<TÊN_GITHUB_CỦA_BẠN>/dev-lock-bootcamp

---

## 1. Summary

- **Mạng thử nghiệm (Testnet):** <Tự viết bằng lời của bạn: testnet là gì, khác Mainnet ở điểm nào, token thử nghiệm có giá trị thật không, dùng để làm gì.>
- **Ví tự lưu ký (Self-custodial Wallet):** <Ví bạn dùng (Eternl, Lace, Nami...), ai giữ khóa bí mật, vì sao không được chia sẻ seed phrase.>
- **Luồng hoạt động của dApp:**
  1. **Frontend:** <Vai trò của giao diện dApp.>
  2. **Wallet:** <Vai trò của ví: quản lý tài sản, ký giao dịch.>
  3. **Smart Contract & Blockchain:** <Xử lý logic và ghi trạng thái lên sổ cái.>

---

## 2. Practice & Evidence

### 2.1. Tạo ví Testnet

- **Công cụ:** <Tên ví + phiên bản>
- **Cấu hình mạng:** <Ví dụ: Pre-production (Preprod)>
- **Tên tài khoản:** <Tên tài khoản trong ví>
- **Địa chỉ ví nhận (Testnet Address):**

  ```
  <Dán địa chỉ ví testnet của bạn, bắt đầu bằng addr_test...>
  ```

- *Lưu ý bảo mật:* Tuyệt đối không chia sẻ hay chụp ảnh cụm từ khôi phục (Seed Phrase) và khóa bí mật (Private Key).

### 2.2. Nhận token từ Faucet & Giao dịch thử nghiệm

- **Nguồn nhận:** <Tên faucet bạn dùng>
- **Số lượng nhận:** <Số tADA nhận được>
- **Trạng thái:** <Success / Pending>

### 2.3. Kiểm tra giao dịch (Transaction & Explorer)

- **Transaction Hash (TxID):**

  ```
  <Dán TxID giao dịch của bạn>
  ```

- **Thời gian ghi nhận:** <Ngày giờ + epoch nếu có>
- **Chi tiết trên ví & Explorer:** <Mô tả bạn đã đối chiếu hash trên ví / explorer như thế nào, số dư sau giao dịch.>

### 2.4. Kết nối ví (Connect Wallet) vào dApp

- **dApp sử dụng:** <Tên dApp + link testnet>
- **Phương thức kết nối:** <Dùng dApp Browser trong ví hay extension trên trình duyệt?>
- **Kết quả:** <dApp hiển thị gì sau khi kết nối: địa chỉ ví, số dư...>

---

## 3. Checklist hoàn thành yêu cầu

- [ ] Tạo ví testnet
- [ ] Nhận token faucet
- [ ] Thực hiện/nhận transaction thành công
- [ ] Xem và đối chiếu transaction hash trên lịch sử ví / Explorer
- [ ] Connect wallet vào một dApp đơn giản

---

## 4. Attachments

1. `01-faucet-success.png`: <Mô tả ảnh>

   ![01](./images/01-faucet-success.png)

2. `02-wallet-transactions.png`: <Mô tả ảnh>

   ![02](./images/02-wallet-transactions.png)

3. `03-dapp-browser.png`: <Mô tả ảnh>

   ![03](./images/03-dapp-browser.png)

4. `04-dapp-connected.png`: <Mô tả ảnh>

   ![04](./images/04-dapp-connected.png)
