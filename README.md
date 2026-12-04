# 峡谷气象中继的方向故障辨认和回传接续

峡谷站通过不同方向的本地合成中继上送风况。探测只在台架允许方向上进行。 所有设备标识、测量、时标和运行记录均为合成台架资料。

## 读取和验证来件

使用 Node.js 24.22.2 和随发行版提供的 npm。依赖只使用 Node.js 标准库，无需构建或访问外网。

```sh
npm ci --offline --no-audit --no-fund
npm test
npm start
```

`npm run --silent capture` 可逐行向标准输出重送原始来件。该入口只读取台架资料。

## 台架格式

`fixtures/frames.ndjson` 使用 UTF-8，每行一个 JSON 对象。外层 id 是采集来件的标识，source 表示原始报告方，kind 是来件类别，at 按台架接收顺序记录时间，data 是原始业务字段。没有另行注明单位时，at 使用毫秒。设备产生时间和送达时间分别记录。

links 是许可探测和转发的有向台架边。反向回执可从独立的本地管理信道返回，各边业务载荷按 roundBytes 计。一次收到 nonce 的探测证实该方向曾通，不保证达到持续吞吐。

break 类站切换生效时停止走旧路。trial 类站可试用备选路后再改变主用路径。path 具有实际标记，由设备报告配置世代及所用节点序列。

counter 的 tx 和 rx 各自按 boot 世代累计。buffer 的 from 与 through 为设备缓存中仍可申请的帧号区间，包含端点。measurement 的 boot 与 sequence 跨回传路径标识相同现场记录。

switch 是请求，bytesPerRound 是拟占用的回传承诺。field 是现场维修班操作记录，链路是否实际恢复仍可独立观察。
