## verilog introduction
```
reg : 暫存
wire : 線
兩者皆為區域變數，但只有 reg 可放在 = 左邊

$ : 呼叫函數
$monitor : 監測變數
#stime : 取得目前時間
```
## xor3.v
```md
製作真質表
a : 0 -> 1 50ns a = a + 1
b : 0 -> 1 100ns b = b + 1
c : 0 -> 1 200ns c = c + 1
```