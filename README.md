# 洗多郎自助控制台

一个纯前端的手机可用控制台，用于通过 m.leyaoyao.com 的洗衣页面进行余额、套餐、订单等操作。

## 功能

- **粘贴链接 / Token**：粘贴洗衣页完整链接或裸 JWT，解析出 token 和设备号，保存到浏览器 localStorage
- **领券**：一次或多次领取激励广告券（0.1~0.3 元/次），券余额单独记账
- **查询**：查看券余额、账户余额、设备信息、可用套餐列表
- **算价**：对选定套餐计算券后实际应付金额
- **下单启动**：一键下单并启动洗衣机（真实扣费 + 启动机器）
- **运行中控制**：暂停、继续、结束当前订单

## 使用步骤

1. 打开 `index.html`（或直接访问 `console.html`）
2. 在「粘贴链接 / Token」框中粘贴洗衣页链接（例如 `https://m.leyaoyao.com/pages/newWasher.html?equipmentValue=22590182&url_token=...`）
3. 点击「解析」自动提取 token 与设备号
4. 点击「保存」将 token 与设备号保存到浏览器
5. 根据需要使用其余功能（领券、查询、算价、下单）

## 部署到 GitHub

1. 在本地创建仓库，或克隆现有仓库
2. 将 `index.html`、`console.html`、`README.md` 复制到仓库根目录
3. 提交并推送到 GitHub
4. 访问 GitHub Pages（如果启用）或直接分享文件链接

## 注意事项

- 本页面是纯前端，所有请求都直接发送到 `https://m.leyaoyao.com`，带 `Authorization_Bar` 头
- 所有操作均在浏览器内完成，不涉及后端代码
- token 仅保存在浏览器 localStorage，不会在服务器保存
- 请确保在有网络的环境下使用，否则请求会失败

## 文件结构

```
washer-console/
├── index.html        # 主入口页面，包含导航和入口按钮
├── console.html      # 主控制台页面，包含所有功能模块
├── README.md         # 本文件，说明使用方法与部署步骤
└── (可选) assets/    # 可放置图片、样式文件等（当前无）