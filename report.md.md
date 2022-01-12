# Computer
1. 資料由 0 跟 1 組成

2. 運算透過 0 跟 1 所形成

3. 0 跟 1 的運算，都可由 And / Or / Not 閘來達成

# nand2tetris

1. nand2tetris 所使用的 CPU 為 HackCPU

2. HackCPU 速度上的缺點 :

      (1.) nand2tetris 的 Memory 是由一堆 Register 及 control unit 組成

               -> 記憶體皆由 Register 組成 -> 價格昂貴

               -> 將記憶體換成價格較低的DRAM -> 速度下降

      (2.) 缺乏 「**乘法**」 及 「**除法**」 的硬體電路

      (3.) 沒有 「**浮點數**」 的硬體電路

               -> 兩者需使用組合語言來代替計算 -> 速度變慢

3. 改變 HackCPU 速度的缺點 :

      (1.) 加入 **乘法** / **除法** 器電路

      (2.) 加入 **浮點數** 電路
## 乘法
1. 最簡單的 直式運算
2. 加法器 + 移位運算

# RISC-V

# 快取管線多核心