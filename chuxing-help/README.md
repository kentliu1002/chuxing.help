# 出行助手 · chuxing.help

> 为商务精英打造的智能差旅决策平台 · Mobile H5

一个高端商务风格的移动端 H5 应用，聚合携程、飞猪、航司与酒店数据，以 AI 预测价格走势，为用户提供机票、酒店的智能决策建议。

## ✨ 功能模块

| 页面 | 文件 | 路由 | 描述 |
|------|------|------|------|
| 首页 | `index.html` | `/` | 机票/酒店/高铁/用车聚合搜索 + AI 价格预测 |
| 登录注册 | `auth.html` | `/login` · `/register` | 手机号验证码 + 三方登录 |
| 订单详情 | `order.html` | `/order` | 航程信息、出行人、增值服务、里程抵扣 |
| 支付确认 | `payment.html` | `/pay` | 5 种支付方式 + PIN 码 + 成功动画 |
| 个人中心 | `profile.html` | `/me` | 会员等级、积分聚合、菜单入口 |
| 订单列表 | `orders.html` | `/my-orders` | 待支付/待出行/已完成/已取消筛选 |
| 里程兑换 | `rewards.html` | `/points` | 积分计算器 + 兑换商品 + 跨平台转换 |
| 电子登机牌 | `boarding.html` | `/boarding-pass` | 航司登机牌样式 + 行程时间线 + 服务聚合 |

## 🎨 设计风格

- **主色调**：海军蓝 `#0a1628` + 金色 `#c9a961`
- **字体**：Cormorant Garamond（衬线标题）+ Manrope（正文）+ JetBrains Mono（技术标签）
- **适配**：iPhone SE / 13 / 14 / 15 / Pro Max 全系（375–430px）
- **安全区**：完整支持刘海屏 `env(safe-area-inset-*)`
- **交互**：振动反馈、Toast 提示、渐入动画、吸顶导航

## 🚀 Vercel 部署（3 步完成）

### 方式一：Vercel CLI（推荐）

```bash
# 1. 安装 Vercel CLI
npm i -g vercel

# 2. 进入项目目录
cd chuxing-help

# 3. 部署
vercel

# 首次部署会询问：
# - Set up and deploy? → Y
# - Which scope? → 选择你的账号
# - Link to existing project? → N
# - Project name? → chuxing-help
# - In which directory is your code located? → ./
# - Want to override the settings? → N
```

部署成功后会得到一个 `.vercel.app` 的预览地址。

### 方式二：Vercel 网页端

1. 将所有文件上传到 GitHub 仓库（比如 `chuxing-help`）
2. 访问 [vercel.com/new](https://vercel.com/new)
3. 选择刚才的仓库 → Import
4. Framework Preset 选 `Other`（纯静态）
5. 点击 Deploy

### 方式三：拖拽部署（最快）

1. 访问 [vercel.com/new](https://vercel.com/new)
2. 将本目录整体拖到页面上
3. 自动部署完成

## 🌐 绑定自定义域名 chuxing.help

部署成功后，在 Vercel Dashboard 中：

1. 打开项目 → Settings → Domains
2. 输入 `chuxing.help` → Add
3. 根据提示配置 DNS（在你的域名注册商处）：

```
类型  名称  值
A     @     76.76.21.21
CNAME www   cname.vercel-dns.com
```

4. 等待 DNS 生效（通常 10 分钟内）
5. Vercel 会自动签发 HTTPS 证书

## 📱 在 iPhone 上预览

部署完成后：
1. 用 iPhone Safari 打开链接
2. 点击分享 → 添加到主屏幕
3. 即可获得接近原生 App 的体验（全屏 + 启动图 + 图标）

## 📂 文件结构

```
chuxing-help/
├── index.html        # 首页（搜索 + 结果 + 预测）
├── auth.html         # 登录注册
├── order.html        # 订单详情
├── payment.html      # 支付确认
├── profile.html      # 个人中心
├── orders.html       # 订单列表
├── rewards.html      # 里程兑换
├── boarding.html     # 电子登机牌
├── vercel.json       # Vercel 配置（路由重写 + 安全头）
├── package.json      # 项目元数据
└── README.md         # 本文档
```

## 🔄 页面跳转关系

```
首页 (index.html)
 ├─ 头像 → auth.html (登录)
 ├─ 立即预订 → order.html → payment.html → 成功页
 └─ 底部导航:
     ├─ 订单 → orders.html
     ├─ 里程 → rewards.html
     └─ 我的 → profile.html
         ├─ 即将出行 → boarding.html
         ├─ 会员积分 → rewards.html
         └─ 订单统计 → orders.html

orders.html
 ├─ 待支付订单 → payment.html
 └─ 已出票订单 → boarding.html
```

## 🔧 本地开发

```bash
# 方式 1：Python 内置服务器
python3 -m http.server 3000

# 方式 2：Node.js
npx serve .

# 方式 3：直接在浏览器打开 index.html
```

访问 http://localhost:3000

## ⚠️ 真实上线需补充

本版本为前端演示，真正上线至 chuxing.help 需要完成：

1. **ICP 备案**（国内访问必需，向工信部申请）
2. **API 对接**：携程开放平台 / 飞猪淘宝联盟 / 航司 NDC 接口
3. **支付接入**：微信支付 JS-SDK + 支付宝 H5
4. **后端服务**：Node.js/Python API 网关 + 数据库 + 缓存
5. **合规材料**：隐私政策、用户协议、差旅服务合同条款

## 📄 License

© 2026 chuxing.help · 保留所有权利
