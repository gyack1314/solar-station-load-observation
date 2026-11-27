# 峡谷太阳能箱的供电分配与有效观测

时间单位秒，电流 A，电量区间 Wh，电压 V。relay_received 是收单，relay_state 与 load_current 是独立的设备事实；持久在线后各设备自己报告完成。

## 设备资料

`inputs/site.json` 保存场地和设备的合成参数。`inputs/device-events.jsonl` 每行一条设备或值守消息。外层字段 `received` 为接收时间，`kind` 是类型，`source` 是发出方，`data` 为该类消息的业务字段。消息可有较早的现场观察时刻。接收时间相同的消息仍按行序读取。

## 本机运行

兼容 Python 3.11，依赖由标准库提供。按照接收顺序输出设备消息，不使用真实时间等待。添加 `--port` 和本机监听端口后可以将同样的消息直接送至监听程序。

```sh
python3 device_feed.py inputs/device-events.jsonl
python3 -m unittest discover -s tests -v
```
