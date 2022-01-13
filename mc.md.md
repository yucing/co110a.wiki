# Computer
1. 資料由 0 跟 1 組成

2. 運算透過 0 跟 1 所形成

3. 0 跟 1 的運算，都可由 And / Or / Not 閘來達成

# 快取
## 記憶體階層
![](https://github.com/yucing/co110a/blob/master/picture/R.png)

## DRAM v.s SRAM
### DRAM
1. 介紹 :
     * 動態隨機存取記憶體
     * 利用**電容**內儲存電荷的多寡來代表二進位位元
2. 缺點 :
     * 需週期性的充電
     * 電晶體有漏電現象，導致電容上儲存的電荷不足以正確的判別資料，導致資料損毀
     * 速度較慢
3. 優點 :
     * 價格較低
     * 與同體積的SRAM相比，容量更大
4. 運用 :
     * 內存條

![](https://github.com/yucing/co110a/blob/master/picture/R_2.png)

### SRAM
1. 介紹 :
     * 靜態隨機存取記憶體
     * 隨時保持充電，裡面的資料可以恆常保存
2. 缺點 :
     * 價格較高
     * 與同體積的DRAM相比，SRAM體積更大
3. 優點 :
     * 僅寫入時有充電的動作
     * 速度較快
4. 運用 :
     * 高速緩存

![](https://github.com/yucing/co110a/blob/master/picture/R_3.png)

<hr/>

# 管線pipeline
## 傳統處理器結構
![](https://github.com/yucing/co110a/blob/master/picture/MC.png)
1. 運作:
     * 虛線將 CPU 分為5個部分
     * 單一時間，僅有一個部分運作
2. 問題 :
     * 每次只有一個部份再執行程式，其餘部分處於沒事的狀態 -> 浪費時間
     * 我們希望 CPU 的5個部分同時執行不同動作
     * 電子的流動沒有區分
3. 解決 : 
     * 將 CPU 用 **牆** 分隔出來
     * **牆** -> 暫存器

![](https://github.com/yucing/co110a/blob/master/picture/MC_2.png)

4. 所以 : 
     * 5個部分不會互相干擾
     * 可同時進行不同動作
5. 然而 : 
     * 管線的平行動作會被跳躍指令打斷
     * 若資料不再第一級快取中，將無法順暢進行
<hr/>

# 多核心
1. 在單個計算元件中加入兩個或以上的獨立實體中央處理單元(core)
2. 這些核心可以獨立執行程式指令
3. 近看像哈佛，遠看像逢紐曼 -> 現在大部分電腦皆為哈佛及佛紐曼的混合
3. 優點 : 
     * 控制邏輯簡單
     * 擴充性好
     * 功耗低
     * 通訊延遲低
4. 缺點 : 
     * 應用程式若不支援多核心處理，就無法發揮優勢
     * 記憶體共用，速度通常無法達到 4 倍

![](https://github.com/yucing/co110a/blob/master/picture/core2.png)
![](https://github.com/yucing/co110a/blob/master/picture/core.png)

<hr/>

# GPU
1. 具有上百個 「**ALU**」
2. 為了顯示而誕生
3. GPU 的平行也會被跳躍影響

![](https://github.com/yucing/co110a/blob/master/picture/GPU.png)

## 多核心 v.s GPU
1. 兩者皆是用來加速的 
2. 差異 : 
     * GPU 的 擷取/解碼，都是使用一樣的
     * 多核心則是全都是不一樣的

![](https://github.com/yucing/co110a/blob/master/picture/GPU_2.png)

## 現在電腦架構
1. CPU 與 GPU 合併

![](https://github.com/yucing/co110a/blob/master/picture/GPU_3.png)

2. GPU 裡不只一個core

![](https://github.com/yucing/co110a/blob/master/picture/GPU_4.png)

<hr/>

# 資料來源
1. [陳鍾誠老師](https://www.slideshare.net/ccckmit/ss-85466673)
2. [RAM](http://www.csie.ntnu.edu.tw/~violet/edu92-1/RAM.htm)
3. [RAM](https://kknews.cc/zh-tw/digital/2523pee.html)
4. [DRAM](https://zh.wikipedia.org/wiki/%E5%8A%A8%E6%80%81%E9%9A%8F%E6%9C%BA%E5%AD%98%E5%8F%96%E5%AD%98%E5%82%A8%E5%99%A8)
5. [SRAM](https://zh.wikipedia.org/wiki/%E9%9D%99%E6%80%81%E9%9A%8F%E6%9C%BA%E5%AD%98%E5%8F%96%E5%AD%98%E5%82%A8%E5%99%A8)
6. [多核心](https://zh.wikipedia.org/wiki/%E5%A4%9A%E6%A0%B8%E5%BF%83%E8%99%95%E7%90%86%E5%99%A8)