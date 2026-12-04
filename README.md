# 赛事与公众共道的计时观测及赛段提交

## 现场口径

gates 的 seq 只在 boot 内，tag 指赛事轮或 public。map 给支路兼容，sessions 的 started 是现场实际发令。clock 的 delta 是误差界。results 的 received 为已签收，middleProof 为裁判/实际中途读头独立证据。

middleProof 的 missed 只代表缺门；judge-local 由独立裁判实际提交。分支各自有现场入道来件。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 下一次办理的合成资料

handover-scenario.json 中 before 是共用前序。每次单独选一组后续，和已有历史资料分开回放。at 为同一合成时钟。相同的缺门事实在两组分支都于同一时点收到。赛事允许用兼容的补采证明结算原轮，但已经实开新一轮时不可把旧迟报写入新轮。赛事赛段和公众的独立入口分别占用。
