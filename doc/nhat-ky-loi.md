# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS 206/206.
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta: 13 x 11; canh len 45 ns, mplier[0]=1, mcand=0x0D nhung acc van bang 0 thay vi 0x0D.
- Vi sao smoke test khong thay: Smoke test giu nguyen a, b trong qua trinh tinh.
- Dong RTL sai va cach sua: Dong 57: thay if (b[cnt]) bang if (mplier[0]). Sau sua: Verilator va Icarus PASS 308/308, smoke PASS 206/206.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS (206/206) | FAIL (305 loi) |
| 2   | PASS (206/206) | FAIL (363 loi) |
| 3   | FAIL (91/206 sai) | FAIL (453 loi) |
| 4   | FAIL (204/206 sai) | FAIL (307 loi) |
| 5   | PASS (206/206) | FAIL (182 loi) |

Smoke test chi gui yeu cau khi bo nhan ranh va resp_ready luon bang 1, nen khong thu backpressure va yeu cau phai cho.

## Ban 1

- Dong LOI dau tien: LOI A1 t=395000: resp_valid=0 p=0x00000000, p_truoc=0x00000000
- Kiem tra nao bat duoc: A1
- Tren dang song: 385 ns: state chuyen DONE sang IDLE khi resp_ready=0, resp_valid bi ha xuong 0. A1 bao loi tai 395 ns.
- Gia thuyet: Dong 44: FSM roi DONE khong cho resp_ready.
- Xac nhan: diff xac nhan thieu if (resp_ready).

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc: A2
- Tren dang song: 195-205 ns: state=DONE, req_ready=1 va resp_valid=1. A2 bao loi tai 205 ns.
- Gia thuyet: Dong 65: req_ready duoc gan bang state != CALC.
- Xac nhan: diff xac nhan dieu kien dung la state == IDLE.

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta 16
- Kiem tra nao bat duoc: A3
- Tren dang song: 185 ns: state chuyen sang DONE khi moi xu ly 15 chu ky. A3 bao loi tai 195 ns.
- Gia thuyet: Dong 23: LAST = W - 2.
- Xac nhan: diff xac nhan gia tri dung la LAST = W - 1.

## Ban 4

- Dong LOI dau tien: LOI t=395000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000
- Kiem tra nao bat duoc: Scoreboard
- Tren dang song: 215 ns: bat dau phep nhan 0 x 0 nhung acc van bang 0x0000008f. Tai 395 ns, p=143 thay vi 0.
- Gia thuyet: Thieu lenh xoa acc khi nhan yeu cau moi.
- Xac nhan: diff xac nhan thieu acc <= '0; trong nhanh nap du lieu.

## Ban 5

- Dong LOI dau tien: LOI A1 t=945000: resp_valid=1 p=0x00000000, p_truoc=0x00010000
- Kiem tra nao bat duoc: A1 va Scoreboard
- Tren dang song: 935 ns: state=DONE, resp_ready=0 nhung acc va p doi tu 0x00010000 thanh 0x00000000. Bao loi tai 945 ns.
- Gia thuyet: Dong 51: state != CALC && req_valid cho phep nap du lieu trong DONE.
- Xac nhan: diff xac nhan dieu kien dung la state == IDLE && req_valid.

## Do phu chuc nang (buoc 5)
Do phu: backpressure 133, yeu cau phai cho 5235, b[15]=1 146, co so 0 3, 0xFFFF x 0xFFFF 1
