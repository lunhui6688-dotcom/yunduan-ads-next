# yunduan-ads-next — 斗音获客 / 红薯获客 客户端广告位配置

改 `ads.json` 推上来即生效（客户端下次启动拉取，约 1 分钟 Pages 重建）。
字段：text（≤120字）/ image（图片直链，可空）/ link（http/https）/ kind（notice 公告、house 自家互推、third 第三方）/ audience（all 全部、unpaid 未付费、paid 已付费）/ enabled。
分人群：已付费用户只看 notice + house，永不看 third。配置只允许文本/图片/链接，无可执行内容。
