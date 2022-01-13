# nand2tetris 所使用的 CPU 為 HackCPU

## HackCPU 速度上的缺點 

1. nand2tetris 的 Memory 是由一堆 Register 及 control unit 組成

     *  記憶體皆由 Register 組成 -> 價格昂貴

     *  將記憶體換成價格較低的DRAM -> 速度下降

2. 缺乏 「**乘法**」 及 「**除法**」 的硬體電路

3. 沒有 「**浮點數**」 的硬體電路

     *  兩者需使用組合語言來代替計算 -> 速度變慢

4. ALU 使用的是「**鏈波進位加法器**」 

     * N 位元處理器，就必須串接 N 個全加器

     * 前一個運算完後，才會傳給下一個，因此需經過 N 層才可完成 -> 速度太慢

<hr/>

## 改變 HackCPU 速度的缺點

1. 加入 「**乘法** / **除法**」 器電路

2. 加入 「**浮點數**」 電路

3. 將 鏈波進位加法器 換成 「**前瞻進位加法器**」

## 硬體乘法器
1. 基礎為加法器結構
2. 乘法器的模型是基於 「**移位**」和「**加法**」的運算
3. 2 個 N 位元整數的乘法，需 N - 1 個加法運算及移位運算
![](https://github.com/yucing/co110a/blob/master/picture/a.png)
![](https://github.com/yucing/co110a/blob/master/picture/m.png)

## 浮點數乘加法
![](https://github.com/yucing/co110a/blob/master/picture/f.png)

1. 加法需根據**指數移位並對齊**的動作，乘法不用，因此浮點數的乘法比加法簡單

![](https://github.com/yucing/co110a/blob/master/picture/float.png)
![](https://github.com/yucing/co110a/blob/master/picture/float_2.png)

## 鏈波進位加法器
1. 前面的計算完後，下一個才可進行運算
2. 計算 N 位元處理器，就須 N 個全加法器
![](https://github.com/yucing/co110a/blob/master/picture/c.png)

## 鏈波進位加法器延遲
![](https://github.com/yucing/co110a/blob/master/picture/c_2.png)
1. 設每個閘延遲時間為 T
2. 由上圖可看出，最長的閘延遲時間為 (2*4+1)T
3. 歸納出假設有 N 個全加器，總延遲時間為 (2*N+1)T

## 前瞻進位加法器
1. 所有的數值皆是運算一開始就可以得到的數值
2. 不需依賴前面的運算結果就能運算
![](https://github.com/yucing/co110a/blob/master/picture/c_3.png)
![](https://github.com/yucing/co110a/blob/master/picture/c_4.png)
![](https://github.com/yucing/co110a/blob/master/picture/c_5.png)

<hr/>

# 資料來源
1. [陳鍾誠老師](https://www.slideshare.net/ccckmit/ss-85466673)
2. [乘法器](https://www.newton.com.tw/wiki/%E4%B9%98%E6%B3%95%E5%99%A8)
3. [乘法器](https://ithelp.ithome.com.tw/articles/10160710?sc=rss.iron)
4. [鏈波進位加法器](https://ithelp.ithome.com.tw/articles/10160337?sc=rss.iron)
5. [前瞻進位加法器](https://ithelp.ithome.com.tw/articles/10160513?sc=rss.iron)