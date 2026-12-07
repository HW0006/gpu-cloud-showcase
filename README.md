# GPU cloud — renting out GPUs / GPU 雲端出租平台

**A small GPU cloud I built: people rent GPUs through an API, a scheduler decides who gets which GPU, usage is billed by the second, and every job runs locked in its own container.**

**我自己做的小型 GPU 雲端：使用者透過 API 租 GPU，排程器決定誰用哪張 GPU，按秒計費，每個工作都鎖在自己的容器裡執行。**

**Author:** Han Yu (Heidi) Wang · **Date:** 2026-12-07 · **License:** All rights reserved
Built by Heidi in partnership with Claude. This page is a summary; the code is in a private repository.
本頁是摘要；程式碼放在私人儲存庫。

## What it is / 這是什麼

The behind-the-scenes system of a GPU rental company. Customers ask for "2 A100 GPUs for one hour". The system finds free GPUs, starts their job, stops it when time is up, and sends a bill. Most GPUs are simulated (16 A100 + 8 H100), but one is real: my Mac's Apple M5 GPU, which customers can rent for tasks from a menu. Everything around the GPUs is real too: the API, the scheduler, the billing, the containers and the dashboard.

GPU 出租公司背後的系統。客人說「我要 2 張 A100 GPU，用一小時」，系統找出空的 GPU、啟動工作、時間到就停止，然後開帳單。大部分 GPU 是模擬的（16 張 A100 + 8 張 H100），但有一張是真的：我 Mac 上的 Apple M5 GPU，客人可以租來跑選單上的任務。GPU 以外的部分也都是真的：API、排程器、計費、容器和管理儀表板。

**Picture it / 想像一下:** a parking garage. Small cars and big trucks arrive all day. If you let small cars grab every spot that opens, a truck needing a whole row may wait forever. The scheduler is the attendant deciding who parks where.
就像一座停車場：一整天都有小車和大卡車進來。如果每空出一格就讓小車先停，需要一整排的卡車可能永遠等不到。排程器就是那位決定誰停哪裡的管理員。

![Operator dashboard: every GPU on every machine, which ones are real, who is using them, utilization and revenue](images/dashboard.jpg)

## What it can do / 能做什麼

- Rent, check and release GPUs through an API, one key per customer / 用 API 租、查、退 GPU，每位客人一把金鑰
- Free and paid plans with limits on GPUs and hours / 免費與付費方案，限制 GPU 數量和時數
- Four scheduling rules, compared side by side / 四種排程規則，並排比較
- Billing by the second, with an invoice per customer / 按秒計費，每位客人有帳單
- Each job runs in a locked-down container: no internet, can't see the host's files, memory and CPU caps / 每個工作在上鎖的容器裡跑：沒有網路、看不到主機檔案、限制記憶體和 CPU
- A real GPU: the Mac's M5 trains a small neural network through the same API / 一張真的 GPU：Mac 的 M5 透過同一個 API 訓練小型神經網路
- Jobs that run past their time limit are stopped automatically / 超過時限的工作會自動停止
- Survives restarts: jobs keep running while the server is down and are picked back up / 伺服器重啟也不怕：工作繼續跑，重開後自動接回來
- Live dashboard for the operator / 營運者即時儀表板

## Results / 結果

Which rule should decide who gets GPUs next? 600 jobs per run, 10 different random workloads, 24 GPUs.
該用哪種規則決定下一個誰拿到 GPU？每次 600 個工作，10 組不同的隨機工作量，24 張 GPU。

| | First come, first served / 先到先用 | Small jobs skip ahead / 小工作插隊 | Paid first / 付費優先 | **Backfill / 保留加補位** |
|---|---|---|---|---|
| GPUs in use / GPU 使用率 | 69% | 79% | 78% | **80%** |
| Paid customer average wait / 付費客人平均等待 | 204 min | 68 min | 70 min | **30 min** |
| Worst wait for an 8-GPU job / 8 張 GPU 工作最久等待 | 8.4 h | 15.3 h | 15.7 h | **4.4 h** |
| Free customer average wait / 免費客人平均等待 | 210 min | **27 min** | 38 min | 102 min |

- **First come, first served wastes GPUs:** one big job at the front blocks everyone. / 先到先用會浪費 GPU：前面一個大工作就擋住所有人。
- **Letting small jobs skip ahead starves big jobs**, and putting paid customers first didn't help them, because their jobs are the big ones. / 讓小工作插隊會餓死大工作；付費優先也沒幫到付費客人，因為大工作正是他們的。
- **Backfill fixes both:** it holds a machine for the job at the front of the line, and others may jump ahead only if they are sure to finish before then. It won in all 10 workloads for paid customers and big jobs. / 保留加補位兩個問題都解決：先替排第一的工作保留一台機器，其他工作只有確定會在那之前結束才能插隊。10 組工作量裡，付費客人和大工作每一組都比較好。
- **The cost:** free customers waited longer in all 10. That trade-off is a business choice. / 代價：10 組裡免費客人都等比較久。這是商業上的取捨。

**Checks / 驗證:** 27 automated tests. On the real M5 GPU, a training job rented through the API cut its error more than 10×. From inside a job, tests confirm it can't see host files, can't reach the internet and can't change the system. A live server was restarted in the middle of a running job, and the job still finished with its output kept.
27 個自動測試。在真的 M5 GPU 上，透過 API 租用的訓練工作把誤差降低超過 10 倍。從工作內部測試確認它看不到主機檔案、連不上網路、改不了系統。正在跑工作時重啟真的伺服器，工作仍然完成，輸出也都保留。

## Limits / 限制

- Only one GPU is real, and it runs menu tasks only, not customers' own code / 只有一張 GPU 是真的，而且只跑選單任務，不能跑客人自己的程式
- The other GPUs are simulated; real NVIDIA GPUs need hardware or a cloud account / 其他 GPU 是模擬的，真的 NVIDIA GPU 需要硬體或雲端帳號
- Billing records only, no real payments / 只有計費紀錄，沒有真的收款
- Containers share one operating system kernel; a public cloud would add microVMs per customer / 容器共用一個系統核心；公開的雲端會再為每位客人加微型虛擬機
- Sized for dozens of jobs at once, not thousands / 適合同時幾十個工作，不是幾千個
- Workloads in the comparison are synthetic; real traffic will differ / 比較用的工作量是合成的，真實流量會不同
