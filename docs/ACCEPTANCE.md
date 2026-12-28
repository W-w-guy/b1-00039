# 验收说明（ACCEPTANCE）

订单编号：8318 · 题号 #00039 · SaaS 落地页 · Visual Coding 网站开发 · 中等

【验收证据（四元组）】

AC1 原文：一道完整的「SaaS 落地页·Visual Coding 网站开发·中等」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库。
判定方式：一道完整的「SaaS 落地页·Visual Coding 网站开发·中等」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库。 —— 对交付目录做清单断言：brief.md ≥800 字（R1→R3 三轮、全部功能点 F01~F08）；data.json 结构（scene 专属 schema）；rubric.md 24 条 Q-01..Q-24；reference/ 文件非空；wireframes/ 三张 PNG ≥5KB。路径二：把包复制到全新临时目录再起服务，四部分在干净目录里都在。
复核命令：python tools/verify.py    # 34 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC1] V01 brief.md 存在且 ≥800 字 且含 R1-R3 与全部功能点 | brief.md=1257 字 feats=8/8
[PASS] [AC1] V02 data.json 结构完整（saas） | plans=3 quotas=[4, 4, 4] faqs=6 reviews=8
[PASS] [AC1] V03 rubric.md 24 条（Q-01..Q-24） | rows=24 first=Q-01 last=Q-24
[PASS] [AC1] V04 参考成品文件存在且非空 | index.html=2087B styles.css=1777B app.js=6953B
[PASS] [AC1] V05 3 张线框 PNG 存在且 ≥5KB | wf_hero.png=22552B wf_pricing.png=21521B wf_trial.png=15027B

AC2 原文：参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准。
判定方式：参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准。 —— 把包复制到全新临时目录起 http 服务（python3 标准库），Playwright 真开浏览器：http=200 首屏渲染、外网请求 0（只 127.0.0.1）、console 报错 0、375px 无横向滚动（scrollWidth ≤ 375）、可交互 ≤2000ms；再把 brief.md 的功能点逐条真点一遍：F01 首屏 CTA 滚到定价、F02 三档套餐按 data.json 渲染、F03 月付/年付整数分换算、F04 FAQ 一次只开一条、F05 表单必填与邮箱校验、F06 回执号 TR-20260302-0001 递增、F07 评价 8 条、F08 375px 无横滚。路径二：断言独立性来自两层——磁盘/JSON 依据（data.json 独立计算期望）vs 浏览器 DOM 读数（文本、data-price-fen、disabled、location.search）。
复核命令：python tools/verify.py    # 34 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC2] V06 全新目录 http=200 并渲染出 3 张套餐卡 | http=200 cards=3 fresh_dir=yes
[PASS] [AC2] V07 外网请求数 = 0 | requests=4 hosts=['127.0.0.1:54512'] external=0
[PASS] [AC2] V08 console 报错数 = 0 | console_errors=0
[PASS] [AC2] V09 375px 无横向滚动 | scrollWidth=375 <= 375
[PASS] [AC2] V10 首屏可交互 ≤ 2000 ms | interactive_ms=369
[PASS] [AC2] V11 F01 点 CTA 后 #pricing 进入视口 | pricing.top=-0 pricing.bottom=334 viewport_h=900
[PASS] [AC2] V12 F02 三张套餐卡 = data.json 的 3 档 | cards=[('starter', 0), ('team', 3900), ('business', 8900)]
[PASS] [AC2] V13 F03 年付价 = 整数分换算的结果 | annual=[0, 39780, 90780] expect=[0, 39780, 90780]
[PASS] [AC2] V14 F03 反向：切回月付恢复月价 | monthly=[0, 3900, 8900] expect=[0, 3900, 8900]
[PASS] [AC2] V15 F04 FAQ 一次只开一条 | open1=[True, False, False, False, False, False] open2=[False, True, False, False, False, False]
[PASS] [AC2] V16 F05 非法邮箱被阻断 | formErr='请填写正确的邮箱地址' receipt_hidden=True
[PASS] [AC2] V17 F06 合法提交出现回执号 TR-20260302-0001 | receipt='回执号：TR-20260302-0001（已收到您的试用申请，我们会在 1 个工作日内联系您）' hidden=False cleared=True
[PASS] [AC2] V18 F06 第二次提交序号 +1 到 -0002 | receipt='回执号：TR-20260302-0002（已收到您的试用申请，我们会在 1 个工作日内联系您）'
[PASS] [AC2] V19 F07 客户评价 8 条 | reviews=8
[PASS] [AC2] V20 F04 FAQ 6 条按 data.json 渲染 | faq=6 first='工时宝 有免费版吗？'
[PASS] [AC2] V21 F05 反向：姓名空也被阻断 | formErr='请填写姓名' receipt_hidden=True

AC3 原文：rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件。
判定方式：rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件。 —— 解析 rubric.md 表格 24 行 × 5 列（编号/类型/阈值/判定方法/是或否）：视觉 6、功能 12、定量 6；阈值列每条含数字；是否列只允许 是 或 否；判定方法列非空。路径二：另用正则从 rubric.md 原文重数三类条目（| 视觉 | 等），与解析结果逐条相等。
复核命令：python tools/verify.py    # 34 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC3] V22 rubric 24 行 × 5 列可解析 | rows=24 cols=[5]
[PASS] [AC3] V23 类型分布 视觉6/功能12/定量6 | 分布={'视觉': 6, '功能': 12, '定量': 6}
[PASS] [AC3] V24 阈值列全部非空 | 阈值空=0 条 []
[PASS] [AC3] V25 是否列只有 是 或 否 | 异常=0 条 []
[PASS] [AC3] V26 阈值列每条含数字 | 无数字=0 条 []
[PASS] [AC3] V27 另一段正则独立重数与解析一致 | 正则 视觉=6 功能=12 定量=6 合计=24
[PASS] [AC3] V28 判定方法列全部非空 | 判定方法空=0 条 []

AC4 原文：附素材来源与授权说明（覆盖训练并允许改写）。
判定方式：附素材来源与授权说明（覆盖训练并允许改写）。 —— SOURCES.md 逐条列 4 个素材（data.json + 3 张线框 PNG），每条含 训练 与 改写 两词；对 4 个文件重算 sha256 与 SOURCES.md 里记的 sha256 逐位比对。路径二：正则扫 SOURCES.md/brief.md/README.md/BUILD.md 的外链，除 127.0.0.1 本机地址外必须为 0。
复核命令：python tools/verify.py    # 34 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC4] V29 SOURCES.md 列全 4 个素材 | 缺失=[]
[PASS] [AC4] V30 每条素材含 训练 与 改写 | 素材行数=4 均含训练+改写
[PASS] [AC4] V31 sha256 与盘上文件逐位一致 | 不一致=[]
[PASS] [AC4] V32 无外链/第三方素材 | 链接=2（其中本机 2 不计）外部=0 []

AC5 原文：属指定场景与题型，不与其他单重复。
判定方式：属指定场景与题型，不与其他单重复。 —— metadata.json 断言 code=00039（五位前导零原样）、scene=SaaS 落地页、type=Visual Coding 网站开发、rubric_count=24；本单选关键词集合与 neighbors.json 里其余同场景单的关键词集合求交集，必须为空。路径二：逐单打印关键词交集结果与题号，逐对象核对不与他单重复。
复核命令：python tools/verify.py    # 34 条断言，逐条 [ACn] 锚点
实际输出原文：
[PASS] [AC5] V33 metadata 场景/题型/题号/24条 | code=00039 scene=SaaS 落地页 type=Visual Coding 网站开发 rubric_count=24
[PASS] [AC5] V34 与相邻单选题选题词交集=0 | keywords=3 个 交集={}

