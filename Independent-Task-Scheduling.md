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
- 所有 job 繼承了 task 的固定優先權。
- task 的優先權與 task rate 成反比。
  - 更小的 period 會有更高的 priority

### Critical instant of Task
- Task 不一定永遠趕上它的 deadline
- 假設一個 Task `T(i)`，如果在 `T(i)` 的 Critical instant 釋出 job `J(i,c)`，則它會有最長的回應時間。
- 在這個 Case 下，要趕上 `J(i,c)` 的難度是最大的。
- 也就是說，如果 `J(i,c)` 能在這個 Case 下趕上 deadline，那之後釋放 `T(i)` 的 job 都能夠被順利完成。

### Theorem
`T(i)` 的 critical instance 會在所有更高優先權的 job 與它的 job 被釋出時出現，比如說，現在有 3 個 Task，分別是：
- Task A(1, 3)
- Task B(3, 6)
- Task C(2, 9)

對 priority 最小的 Task B 來說，它的 critical instance 會在 Time t = 18 時出現。
 
