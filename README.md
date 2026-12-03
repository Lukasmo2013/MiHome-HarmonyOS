# MiHome · HarmonyOS

> HarmonyOS NEXT 上的第三方米家客户端。默认通过小米官方网页完成登录，App 只读取登录结果，不接触明文账号密码；登录后即可管理家庭、房间与设备。
> 基于 [米居 MiJu](https://github.com/SKL-666666/MiHome-Client) 二次开发，上游基于 [鸿米家 miha_hm](https://github.com/MrCashmere/miha_hm)，两者均为 GPL-3.0-or-later。

![HarmonyOS](https://img.shields.io/badge/HarmonyOS-NEXT-3B6FED)
![API](https://img.shields.io/badge/API-26-3B6FED)
![ArkTS](https://img.shields.io/badge/ArkTS-ArkUI-3B6FED)
![License](https://img.shields.io/badge/License-GPL--3.0-6A737D)

---

## 下载

> 当前版本 **2.1.0**（versionCode 2010004），包名 `com.mihome.client`，品牌名 **MiHome**。
> 仓库只提供源码与构建方式，不含任何签名材料，也不随仓库提交安装包。真机安装请按「安装说明」自行签名。

---

## 截图

| 首页 | 我的（桌面卡片入口） | 桌面卡片管理中心 |
| --- | --- | --- |
| <img src="docs/images/home.png" width="235"> | <img src="docs/images/mine.png" width="235"> | <img src="docs/images/card-manager.png" width="235"> |

![桌面卡片四种规格](docs/images/widgets.png)

| 网页授权登录 | 家庭选择 |
| --- | --- |
| <img src="docs/images/login.png" width="235"> | <img src="docs/images/family.png" width="235"> |

> 截图由 `tools/gen_docs_previews.py` 按工程真实设计 token 绘制，不含真实账号、设备或网络信息。
> 完整图文介绍见 [docs/系统介绍.html](docs/系统介绍.html)，本地打开即可。

---

## 功能

- **设备与控制**：按家庭 / 房间分组，支持搜索、排序、收藏置顶、隐藏离线设备；设备详情按 MIoT-Spec V2 动态渲染，电源 / 模式挡位 / 滑块 / 读数 / 「更多功能」分区布局，对齐米家原生体验
- **快捷开关**：首页设备卡片右上角电源按钮，状态持久化，冷启动立即可见；状态定时轮询并在控制下发后回读真值
- **智能场景**：本地场景创建与一键执行、云端场景、定时任务、动作参数编辑
- **概览与提醒**：温湿度 / PM2.5 范围统计、设备异常与耗材提醒、消息中心、温湿度历史曲线
- **家庭与房间**：多家庭切换、共享设备、房间增删改、首页房间名长按拖动排序
- **桌面卡片**：1x2 / 2x2 / 2x4 / 4x4 四种规格；「我的 → 桌面卡片」可搜索设备、实时预览、添加到桌面、单张或全局刷新；首页长按设备卡片同样可添加
- **网页登录**：ArkWeb 打开小米官方页面完成账号密码 / 验证码 / 二次验证，从 Cookie、跳转地址与 `extension-pragma` 提取凭据并注入米居原生数据服务；保留扫码登录作为切换项
- **外观与数据**：HarmonyOS 7 雾玻璃、浅蓝绿主题、深色模式、自定义背景与字体、全页面下拉刷新、数据备份与恢复

## 设计

- 浅蓝绿 `#3E9AA6` 主色 + 纯白底色，白底黑字卡片、`#E2EDED` 浅描边与柔和阴影，素雅清爽
- HarmonyOS 7 雾玻璃材质，系统符号图标，普通图标与自适应前景 / 背景同步生成
- 响应式适配手机与平板，统一的状态栏安全区与页面头部

## 技术栈

| 项目 | 说明 |
| --- | --- |
| 语言 | ArkTS（严格模式） |
| UI | ArkUI 声明式语法 |
| 目标平台 | HarmonyOS NEXT，API 26 |
| 构建 | hvigor / DevEco Command Line Tools |
| 登录 | ArkWeb 官方网页登录 + Cookie / pragma 凭据解析 |
| 设备 | MIoT-Spec V2 动态渲染，原生 `xiaomiDataService` 控制链路 |

## 实现要点

- 网页登录走小米官方 `serviceLogin` 页面，二次验证由官方 JS 完成，避免自造一次性 `serviceLoginAuth2/end` 被拒（`code=10017`）
- 登录完成识别有四路兜底：`onLoadIntercept` / `onPageEnd` / `progress=100` / 定时轮询；回调页只显示 `ok` 时也能提取令牌
- 凭据取值优先级：跳转地址 query > `extension-pragma` > Cookie
- 设备控制按 spec `format` 下发正确类型；下发后回读真值覆盖乐观更新，失败回滚并提示
- 卡片状态写入共享存储后调用 `formProvider.updateForm` 同步桌面上已添加的卡片

## 构建

需要 HarmonyOS Command Line Tools（或 DevEco Studio）与 JDK 17。

```bash
hvigorw assembleHap
```

产物位于 `entry/build/default/outputs/default/`。自检：`node verify/check_fusion.mjs`。

## 安装说明

本仓库**不包含任何签名文件**，签名证书与私钥由开发者本地保管。未签名 HAP 无法直接安装，这是 HarmonyOS 的安全机制。

1. 用 DevEco Studio 打开工程，在 **File → Project Structure → Signing Configs** 中开启自动签名（需登录华为开发者账号）；
2. 连接手机点击 Run，或对已签名 HAP 执行 `hdc install -r <hap 文件>`；
3. 首次打开后选择「网页登录」，在小米官方页面完成验证即可。

> 详细图文步骤、无线安装与常见问题排查见 [侧载安装指南](docs/侧载安装指南.md)。
> 无线调试请勿直接 `hdc install -r`，改用 `hdc file send` 传包后再 `hdc shell bm install -r -p` 安装。

## 目录结构

```
.
├── AppScope/                # 应用级配置与图标
├── entry/src/main/ets/
│   ├── pages/               # 登录、首页、我的、设备详情、桌面卡片管理等页面
│   ├── components/          # WebLoginView 等界面组件
│   ├── oauth/               # WebLoginService 凭据解析
│   ├── services/            # 设备与控制服务
│   ├── widget/              # 桌面卡片页面
│   └── storage/             # 卡片配置与状态存储
├── docs/                    # 截图、系统介绍、侧载安装指南
├── tools/                   # 图标生成、预览图生成、版本脚本
└── verify/                  # 工程自检脚本
```

## 版本

当前版本 **2.1.0**（versionCode 2010004）。

## 已知限制

- 不支持添加新设备，新设备需先用官方米家 App 配网绑定
- 红外遥控虚拟设备为单向通信，无法显示实时状态
- 目前仅支持手机

## 致谢

- [米居 MiJu](https://github.com/SKL-666666/MiHome-Client) 与 [鸿米家 miha_hm](https://github.com/MrCashmere/miha_hm)：本项目的功能基础

## 许可证

本项目以 [GPL-3.0](LICENSE) 开源发布，上游项目版权归其贡献者所有。

## 免责声明

本项目仅供学习交流，与小米官方无关。使用本项目产生的账号、设备与数据安全风险请自行承担。米家及相关名称版权归各自所有者所有。

---

版权所有 © 2026 莫洁安。保留所有权利。
