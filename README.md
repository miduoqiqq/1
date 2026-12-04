弹幕控制键盘
观众发弹幕 → 实时解析 → 模拟本机按键。直播间互动玩法：观众发「翻滚」「定身」等弹幕，直接控制主播正在玩的游戏。
适合操作简单的游戏（超级马里奥、跑酷、俄罗斯方块等），或追求节目效果的整活直播。
快速开始
# 1. 安装依赖
pip install -r requirements.txt

# 2. 复制示例配置并填入你的直播间号
cp config.example.json config.json
# 编辑 config.json 的 websocket.room_id 为你的直播间号

# 3. 启动（测试用，会打开浏览器控制台）
python app.py
打开控制台后点「启动模拟弹幕源」→「连接弹幕」，即可看到完整效果，不需要真开直播。
直播用：python app.py --live，控制台开放到局域网，可用手机查看，不抢游戏窗口焦点。详见 直播使用说明.md。
接入真实抖音弹幕
软件连接的是本地弹幕转发服务，默认地址 ws://127.0.0.1:1088/ws/<房间号>。任选一种方式提供：
1. douyinLive（推荐，个人娱乐）：下载 jwwsjlm/douyinLive 的 windows-amd64 版本，双击运行即可监听 1088 端口并转发弹幕。
2. 官方开放平台：申请「直播小玩法」权限后桥接，合规稳定但需企业资质和审核。
3. 自己改造：改 core/danmaku.py 的 _dispatch_one 适配任意数据源。
转发消息格式：
{"method": "WebcastChatMessage", "user": {"nickname": "小明"}, "content": "翻滚"}
也兼容 type: "ChatMessage" / "danmaku" 和 text 字段。
配置
复制 config.example.json 为 config.json 后编辑（config.json 含个人信息，已加入 .gitignore）：
- mode：realtime（默认，弹幕到达立即执行，带防抖）或 vote（3 秒多数决）
- realtime.cooldown_seconds：实时模式防抖间隔，默认 0.15 秒；设为 0 表示不防抖
- vote.window_seconds / min_votes / tie_break：投票窗口、最低票数、平局规则
- commands：指令映射
  - keywords：触发词，长词优先；纯数字串（如 666）不触发
  - keys：按键，支持 w/a/s/d、space、1-6、mouse_left、mouse_right、f 等
  - keys: [] 表示释放所有按键（STOP）
  - hold_seconds：按住时长；repeat + gap_seconds 实现连发（如翻滚 ×6）
- 改完配置后重启程序生效；运行中的服务也可调用 POST /api/reload 热重载
模块结构
app.py                 Flask 控制台 + 主逻辑
core/
  config.py            配置加载
  danmaku.py           本地 WebSocket 弹幕接收（自动重连）
  parser.py            关键词解析（含防误触发）
  voter.py             3 秒滑动窗口多数决
  keyboard_ctl.py      键盘/鼠标模拟（按下-保持-松开，连发）
mock_server.py         测试用模拟弹幕源
make_command_card.py   生成直播间指令图
make_stream_card.py    生成开播备忘卡
start-live.bat         Windows 双击启动脚本（直播模式）
注意事项
- 游戏需在前台运行；部分带反作弊的游戏会拦截模拟按键，先用小号测试
- 部分游戏需以管理员身份运行本程序才能发送模拟按键
- 本地抓取属于非官方路径，有平台协议与账号风控风险，仅用于个人娱乐和技术验证
- 正式商用请走官方开放平台授权
