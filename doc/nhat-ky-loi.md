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
| 1   | PASS (206/206) |                                          |
| 2   | PASS (206/206) |                                          |
| 3   | FAIL (91/206 sai) |                                          |
| 4   | FAIL (204/206 sai) |                                          |
| 5   | PASS (206/206) |                                          |

Smoke test chi gui yeu cau khi bo nhan ranh va resp_ready luon bang 1, nen khong thu backpressure va yeu cau phai cho.

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Do phu chuc nang (buoc 5)
Do phu: backpressure 133, yeu cau phai cho 5235, b[15]=1 146, co so 0 3, 0xFFFF x 0xFFFF 1
