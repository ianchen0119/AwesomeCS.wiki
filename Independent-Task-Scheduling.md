## 動機
- 有多項任務需要處理，每個任務都有它的時間壓力。
- 共享資源應該要能被排程

## Cyclic Executive
- 系統重複的執行固定排程
  - 類似按表操課，每個禮拜的每一堂課都是固定的。
- 目前仍有許多系統採用這種方式做排程
  - 它的好處是：容易除錯與實現，並且有很高的確定性（因為任務數量、長度、出現頻率都是固定的）。
  - 它的壞處是：不容易修改或是更新（也就是 programmable 的程度很低）。
### 定義
- hyper-period (h) 表達了任務集的 Time window，它的計算方式是取每一個任務的 period 的最小公倍數。
  - 假設： Task A(1,3) 與 Task B(2,5) 要做排程，它們的 hyper-period 就是 15，每 15 個時間單位一個 frame，每個 frame 裡面的任務順序都會是一樣的。
  > Task n(c,p) `p` 是 period，即任務出現的頻率、`c` 是 computation time，即處理時間。
### 定理
在 time interval [t,t+x] 以及 [t+h,t+h+X] 執行的 routines 是相同的。

## Rate-Monotonic Sheduling
Rate-Monotonic Sheduling (RM) 又稱 Fixed-Priority Scheduling。
### System Model
![](https://i.imgur.com/ijvoP0O.png)
 
