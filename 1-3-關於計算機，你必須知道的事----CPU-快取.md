CPU 的快取被設計來解決記憶體存取過慢的問題。

![記憶體階層](https://i.imgur.com/nD7jHhi.gif)


透過上圖的記憶體階層圖可以發現:

- 越快的記憶體容量越小
- 離 CPU 越遠，速度越慢

可能會有人問說: 那我幹嘛不加大 Cache 或是 Register 的大小?
答案很簡單: 價格太貴了。

筆者隨手抓了一顆 CPU (Intel i7-8700k) 的資料來看:
- Size of L1 Cache: 384 KiB
- Size of L2 Cache: 1.5 Mib
- Size of L3 Cache: 12 Mib

> Speed: L1 > L2 > L3

根據上面的數據就可以看出 Cache 大小大約是 MB 級，若要將大小擴充到 GB 級甚至是 TB 級，那計算機應該就是有錢人的玩具了。

> 以目前主流市場來看，記憶體為 GB 級，硬碟為 GB/TB 級。

回到開頭， CPU 中的 Register 數量不多且容量更小，只能供 CPU 做運算，無法再提供其他用途使用(儲存更多記憶體位址或是重要資料)。
若沒有快取的設計， CPU 就需要反覆的讀取記憶體 (RAM)以取得需要的資料。
![prefetch](https://zipcpu.com/img/zipcpu.png)
> 上圖為處理器流水線的設計，方便下文解說。
> 至於 CPU pipeline 我會額外用一篇文章詳細介紹。

有了 Cache ， CPU 就可以在指令執行之前進行 data prefetch ，將需要用到的資料事先取出來。不過，也因為 Cache 的成本關係，我們無法將所有資料都保存到 Cache 上。因此，下面也會提到 **Cache 如何選擇要存放的資料**。

![RISC-V_Arch](https://roalogic.github.io/RV12/assets/img/RV12_Arch.png)


## Cache 組成

- cache line
- cache set

```
cache_set = ["cache_line", "cache_line", "cache_line"]
```

- cache

```
cache = ["cache_set", "cache_set", "cache_set"]
```
## Cache 的存取

### Direct Mapped Cache

![](https://slidetodoc.com/presentation_image/305d71240482fec36405fd9fd7769371/image-12.jpg)
> 圖片取自該[連結](https://slidetodoc.com/memory-systems-chapter-12-memory-hierarchy-cache-memory/)。

### Fully Associative

### N-way Set Associative Cache


## Reference
- [Cache的基本原理](https://zhuanlan.zhihu.com/p/102293437)

- [NCTU OCW](https://ocw.nctu.edu.tw/course_detail-v.php?bgid=9&gid=0&nid=274&v5=AOR0P9AjkfA)

- [現代處理器設計: Cache 原理和實際影響](https://hackmd.io/@sysprog/HkW3Dr1Rb?type=view)