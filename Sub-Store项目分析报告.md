# Sub-Store 项目分析报告

## 一、项目概述

### 1.1 项目定位
Sub-Store 是一个**高级代理订阅管理器**（Advanced Subscription Manager），专门用于管理和转换各种代理客户端的订阅配置。它是一个功能强大的订阅处理中间层，为用户提供统一的订阅管理接口。

### 1.2 目标用户
- **代理客户端用户**：使用 QuantumultX、Loon、Surge、Clash、Stash、Egern、Shadowrocket 等代理客户端的用户
- **多订阅源管理者**：需要整合和管理多个订阅源的用户
- **跨平台用户**：在不同设备和客户端之间需要同步配置的用户
- **高级用户**：需要对节点进行精细化过滤、排序、重命名等操作的用户

### 1.3 应用场景
- **订阅格式转换**：将一种客户端格式转换为另一种客户端格式
- **多订阅整合**：将多个订阅源合并为一个统一的订阅链接
- **节点管理**：对节点进行过滤、排序、重命名、去重等操作
- **配置同步**：通过 GitHub Gist 或 GitLab Snippets 实现跨设备配置同步
- **流量监控**：查看订阅的流量使用情况和到期时间
- **自动化处理**：通过定时任务自动同步和备份配置

---

## 二、核心功能详解

### 2.1 订阅格式转换

#### 支持的输入格式
- **URI 格式**：SS、SSR、VMess、VLESS、Trojan、Hysteria、Hysteria 2、TUIC v5、WireGuard 等
- **Clash 系列**：Clash、Clash.Meta YAML/JSON 格式
- **客户端格式**：
  - QuantumultX (QX)
  - Loon
  - Surge / Surfboard
  - Stash
  - Shadowrocket

#### 支持的输出平台
- **移动端客户端**：Surge、Loon、QuantumultX、Shadowrocket、Stash、Egern
- **桌面端**：SurgeMac（支持通过 mihomo 扩展协议支持）
- **通用格式**：
  - Plain JSON
  - Clash.Meta (mihomo)
  - sing-box
  - V2Ray / V2Ray URI
  - Surfboard

**技术实现**：
- 模块化的解析器（parsers）：支持多种格式解析
- 预处理器（preprocessors）：格式预处理和规范化
- 生成器（producers）：生成目标平台格式
- 位置：`backend/src/core/proxy-utils/`

### 2.2 订阅格式化与操作

#### 过滤功能
- **正则表达式过滤**：通过正则匹配节点名称
- **排除过滤**：排除不需要的节点
- **地区过滤**：按国家/地区筛选节点
- **类型过滤**：按代理协议类型（SS、VMess 等）筛选
- **无效节点过滤**：自动移除无效节点
- **脚本过滤**：使用自定义脚本进行高级过滤

#### 节点操作
- **属性设置**：批量设置节点属性（UDP、TFO、跳过证书验证等）
- **旗帜操作**：添加或移除国旗图标
- **排序操作**：
  - 按名称排序
  - 正则表达式排序（按关键词）
- **重命名操作**：使用正则表达式批量重命名
- **删除操作**：按正则表达式批量删除
- **脚本操作**：使用自定义脚本修改节点
- **域名解析**：将节点域名解析为 IP 地址

**技术实现**：
- 处理器系统（processors）：链式处理节点
- 位置：`backend/src/core/proxy-utils/processors/`

### 2.3 订阅管理（Subscriptions）

**单个订阅管理功能**：
- 创建、读取、更新、删除（CRUD）订阅
- 支持本地订阅和远程订阅
- 订阅合并（本地优先/远程优先）
- 流量信息查询
- 自定义 User-Agent
- 代理设置
- 缓存控制

**API 接口**：
```
GET    /api/subs                    # 获取所有订阅
POST   /api/subs                    # 创建订阅
PUT    /api/subs                    # 替换所有订阅
GET    /api/sub/:name               # 获取单个订阅
PATCH  /api/sub/:name               # 更新订阅
DELETE /api/sub/:name               # 删除订阅
GET    /api/sub/flow/:name          # 获取流量信息
```

**技术实现**：
- 位置：`backend/src/restful/subscriptions.js`
- 数据存储：JSON 文件持久化

### 2.4 组合订阅（Collections）

**功能说明**：
- 将多个单个订阅组合成一个订阅
- 统一管理多个订阅源
- 支持对组合后的节点进行统一操作

**API 接口**：
```
GET    /api/collections             # 获取所有组合订阅
POST   /api/collections             # 创建组合订阅
PUT    /api/collections             # 替换所有组合订阅
GET    /api/collection/:name        # 获取单个组合订阅
PATCH  /api/collection/:name        # 更新组合订阅
DELETE /api/collection/:name        # 删除组合订阅
```

**技术实现**：
- 位置：`backend/src/restful/collections.js`
- 自动级联更新：修改订阅名称时自动更新组合订阅中的引用

### 2.5 远程配置（Artifacts）

**功能说明**：
- 将订阅或组合订阅同步到 GitHub Gist 或 GitLab Snippets
- 生成远程访问链接
- 实现跨设备配置同步
- 配置版本管理

**主要功能**：
- 创建、读取、更新、删除远程配置
- 从 Gist/GitLab 恢复配置
- 自动同步到云端
- 文件名自动编码

**API 接口**：
```
GET    /api/artifacts               # 获取所有远程配置
POST   /api/artifacts               # 创建远程配置
PUT    /api/artifacts               # 替换所有远程配置
GET    /api/artifact/:name          # 获取单个远程配置
PATCH  /api/artifact/:name          # 更新远程配置
DELETE /api/artifact/:name          # 删除远程配置
GET    /api/artifacts/restore       # 从 Gist 恢复配置
```

**技术实现**：
- 位置：`backend/src/restful/artifacts.js`
- Gist 管理器：`backend/src/utils/gist.js`
- 支持 GitHub Gist 和 GitLab Snippets

### 2.6 同步机制（Sync）

**功能说明**：
- 自动生成和同步远程配置
- 批量同步所有配置
- 定时自动同步

**同步流程**：
1. 从远程订阅获取最新节点
2. 应用过滤和操作规则
3. 转换为目标平台格式
4. 上传到 GitHub Gist/GitLab
5. 返回远程访问链接

**API 接口**：
```
GET /api/sync/artifacts              # 同步所有远程配置
GET /api/sync/artifact/:name         # 同步单个远程配置
```

**技术实现**：
- 位置：`backend/src/restful/sync.js`
- 核心函数：`produceArtifact()` - 生成配置
- 核心函数：`syncArtifacts()` - 批量同步

### 2.7 下载与预览

**下载功能**：
- 提供订阅下载链接
- 自动识别客户端类型
- 支持 Token 访问控制
- 支持流量信息传递

**下载接口**：
```
GET /download/:name                  # 下载订阅（自动识别）
GET /download/:name/:target          # 下载订阅（指定格式）
GET /download/collection/:name       # 下载组合订阅
GET /share/sub/:name                 # 分享订阅（需要 Token）
GET /share/col/:name                 # 分享组合订阅
```

**预览功能**：
- 在线预览订阅内容
- 查看处理后的节点列表
- 调试和测试

**技术实现**：
- 位置：`backend/src/restful/download.js`、`preview.js`
- User-Agent 识别：自动判断客户端类型

### 2.8 流量监控

**功能说明**：
- 解析订阅的流量信息
- 计算剩余流量和到期时间
- 支持自定义流量链接

**流量信息包括**：
- 已用流量（上传/下载）
- 总流量
- 剩余流量
- 到期时间
- 重置日期

**技术实现**：
- 位置：`backend/src/utils/flow.js`
- 解析 `Subscription-Userinfo` 响应头
- 支持自定义流量查询 URL

### 2.9 定时任务（Cron Jobs）

**支持的定时任务**：
1. **同步任务**（`SUB_STORE_BACKEND_SYNC_CRON`）：
   - 定时同步所有远程配置到 Gist
   
2. **生成任务**（`SUB_STORE_PRODUCE_CRON`）：
   - 定时处理指定订阅或组合订阅
   - 格式：`0 */2 * * *,sub,订阅名;0 */3 * * *,col,组合名`
   
3. **备份任务**：
   - 上传备份（`SUB_STORE_BACKEND_UPLOAD_CRON`）
   - 下载备份（`SUB_STORE_BACKEND_DOWNLOAD_CRON`）
   
4. **MMDB 更新**（`SUB_STORE_MMDB_CRON`）：
   - 定时更新 GeoIP 数据库

**技术实现**：
- 使用 `cron` npm 包
- 位置：`backend/src/restful/index.js`

### 2.10 其他功能

#### 文件管理
- 管理自定义规则文件
- 位置：`backend/src/restful/file.js`

#### Token 管理
- 生成访问令牌
- 控制订阅访问权限
- 位置：`backend/src/restful/token.js`

#### 模块管理
- 管理自定义脚本模块
- 位置：`backend/src/restful/module.js`

#### 节点信息查询
- 查询节点详细信息
- 位置：`backend/src/restful/node-info.js`

#### 解析器
- 解析各种格式的节点配置
- 位置：`backend/src/restful/parser.js`

#### 排序功能
- 自定义排序规则
- 位置：`backend/src/restful/sort.js`

#### 设置管理
- 全局设置（GitHub Token、默认代理等）
- 位置：`backend/src/restful/settings.js`

---

##三、技术架构

### 3.1 技术栈

#### 后端技术
- **运行时**：Node.js
- **Web 框架**：Express.js
- **编译工具**：
  - Babel：ES6+ 转译
  - esbuild：高性能打包
  - Gulp：构建流程管理
- **包管理**：pnpm

#### 主要依赖
- **HTTP 请求**：undici、fetch-socks
- **数据处理**：
  - lodash：工具函数
  - js-base64：Base64 编解码
  - json5：JSON5 解析
- **YAML 处理**：static-js-yaml
- **GeoIP**：@maxmind/geoip2-node
- **DNS**：dns-packet
- **定时任务**：cron
- **HTTP 代理**：http-proxy-middleware
- **同步**：automerge
- **加密**：jsrsasign

### 3.2 架构设计

#### 模块化设计
```
backend/src/
├── core/                    # 核心模块
│   ├── app.js              # 应用核心
│   ├── proxy-utils/        # 代理工具（最核心）
│   │   ├── parsers/        # 格式解析器
│   │   ├── preprocessors/  # 预处理器
│   │   ├── processors/     # 处理器（过滤、操作）
│   │   ├── producers/      # 格式生成器
│   │   └── validators/     # 验证器
│   └── rule-utils/         # 规则工具
├── restful/                # REST API 路由
│   ├── subscriptions.js    # 订阅管理
│   ├── collections.js      # 组合订阅
│   ├── artifacts.js        # 远程配置
│   ├── sync.js             # 同步机制
│   ├── download.js         # 下载服务
│   ├── preview.js          # 预览功能
│   ├── file.js             # 文件管理
│   ├── token.js            # 令牌管理
│   ├── settings.js         # 设置管理
│   └── ...                 # 其他 API
├── utils/                  # 工具函数
│   ├── download.js         # 下载工具
│   ├── gist.js             # Gist 同步
│   ├── flow.js             # 流量解析
│   ├── geo.js              # 地理位置
│   ├── dns.js              # DNS 解析
│   ├── database.js         # 数据存储
│   └── ...
├── constants.js            # 常量定义
└── main.js                 # 入口文件
```

#### 数据存储
- **存储方式**：JSON 文件持久化
- **存储位置**：根据运行环境不同而异
  - Surge/Loon：使用客户端的持久化 API
  - Node.js：使用文件系统
- **数据结构**：
  - `subs`：单个订阅
  - `collections`：组合订阅
  - `artifacts`：远程配置
  - `files`：自定义文件
  - `modules`：自定义模块
  - `rules`：规则配置
  - `tokens`：访问令牌
  - `settings`：全局设置

#### 处理流程

**订阅处理流程**：
```
1. 接收请求 (download/preview API)
   ↓
2. 获取订阅配置
   ↓
3. 下载远程订阅内容（如果有）
   ↓
4. 预处理（preprocessors）
   ↓
5. 解析节点（parsers）
   ↓
6. 应用处理器链（processors）
   - 过滤器（Filter）
   - 操作器（Operator）
   - 脚本处理（Script）
   ↓
7. 生成目标格式（producers）
   ↓
8. 返回结果或上传到 Gist
```

**同步流程**：
```
1. 定时任务触发或手动触发
   ↓
2. 遍历所有需要同步的 artifacts
   ↓
3. 对每个 artifact：
   - 获取源订阅/组合订阅
   - 执行订阅处理流程
   - 生成配置文件
   ↓
4. 上传到 GitHub Gist/GitLab
   ↓
5. 更新本地 artifact 的 URL
   ↓
6. 返回同步结果
```

### 3.3 跨平台支持

**运行环境**：
- **Node.js**：服务器、Docker、本地
- **Surge**：Surge Mac/iOS 脚本环境
- **Loon**：Loon 脚本环境
- **QuantumultX**：QX 脚本环境

**环境检测**：
- 位置：`backend/src/utils/env.js`
- 自动识别运行环境
- 适配不同环境的 API

### 3.4 API 设计

**RESTful API 规范**：
- 遵循 REST 架构风格
- 使用标准 HTTP 方法（GET、POST、PUT、PATCH、DELETE）
- 统一的响应格式
- 错误处理机制

**响应格式**：
```json
{
  "status": "success",
  "data": { ... }
}
```

**错误响应**：
```json
{
  "status": "failed",
  "error": {
    "code": "ERROR_CODE",
    "message": "错误消息"
  }
}
```

---

## 四、典型使用场景

### 4.1 场景一：订阅格式转换
**需求**：用户有一个 Clash 格式的订阅，需要在 Surge 上使用

**解决方案**：
1. 在 Sub-Store 中创建订阅
2. 填入 Clash 订阅链接
3. 访问 Sub-Store 生成的下载链接，指定目标平台为 Surge
4. 在 Surge 中使用转换后的订阅链接

### 4.2 场景二：多订阅整合
**需求**：用户有多个机场订阅，希望合并为一个订阅使用

**解决方案**：
1. 在 Sub-Store 中分别创建多个单个订阅
2. 创建一个组合订阅，选择要整合的订阅
3. 对整合后的节点进行过滤和排序
4. 使用组合订阅的下载链接

### 4.3 场景三：节点精细化管理
**需求**：用户希望只保留香港和日本的节点，并按地区排序

**解决方案**：
1. 创建订阅
2. 添加地区过滤器：`香港|日本`
3. 添加正则排序操作器：`香港|日本`
4. 添加国旗操作器
5. 预览结果并下载

### 4.4 场景四：跨设备配置同步
**需求**：用户在多个设备上使用代理，希望配置保持一致

**解决方案**：
1. 配置 GitHub Token
2. 创建远程配置（Artifact）
3. 选择要同步的订阅或组合订阅
4. 开启自动同步（Cron）
5. 在所有设备上使用远程配置链接

### 4.5 场景五：订阅自动更新
**需求**：机场订阅经常超时，希望定时预处理

**解决方案**：
1. 创建远程配置
2. 配置环境变量 `SUB_STORE_PRODUCE_CRON`
3. 设置定时任务：`0 */2 * * *,sub,订阅名`
4. 系统每 2 小时自动处理订阅并上传到 Gist
5. 使用 Gist 链接，避免拉取超时

### 4.6 场景六：流量监控
**需求**：用户希望监控各个机场的流量使用情况

**解决方案**：
1. 在 Sub-Store 中配置所有订阅
2. 通过流量 API 获取每个订阅的流量信息
3. 查看已用流量、剩余流量、到期时间
4. 结合前端 UI 实现可视化展示

---

## 五、核心价值

### 5.1 统一的订阅管理接口
- 一个平台管理所有订阅
- 统一的操作方式
- 降低学习成本

### 5.2 强大的格式转换能力
- 支持几乎所有主流代理客户端格式
- 自动识别输入格式
- 无缝转换输出格式

### 5.3 灵活的节点处理
- 丰富的过滤和操作选项
- 支持自定义脚本
- 满足各种个性化需求

### 5.4 跨设备配置同步
- 通过 Gist 实现云同步
- 配置版本管理
- 多设备配置一致性

### 5.5 自动化能力
- 定时同步
- 自动更新
- 减少手动操作

### 5.6 开源生态
- GPL-3.0 开源协议
- 活跃的社区
- 持续更新迭代

---

## 六、应用领域

### 6.1 个人用户
- 日常代理使用
- 多订阅管理
- 跨设备同步

### 6.2 高级用户
- 订阅二次分发
- 节点精细化管理
- 自定义脚本开发

### 6.3 团队协作
- 团队订阅共享
- 统一配置管理
- 订阅备份和恢复

### 6.4 服务提供商
- 机场订阅管理后台
- 多客户端支持
- 用户流量监控

---

## 七、总结

Sub-Store 是一个功能全面、设计精良的代理订阅管理系统。它通过模块化的架构设计，实现了：

1. **多格式支持**：几乎支持所有主流代理客户端和协议
2. **强大处理能力**：丰富的过滤、操作、转换功能
3. **云端同步**：基于 GitHub Gist 的配置同步机制
4. **自动化**：完善的定时任务系统
5. **跨平台**：支持多种运行环境
6. **可扩展性**：支持自定义脚本和模块

**核心竞争力**：
- 解决了代理订阅格式不统一的痛点
- 提供了强大的订阅处理和管理能力
- 实现了跨客户端、跨设备的配置统一管理
- 降低了普通用户使用代理的技术门槛

Sub-Store 已成为代理客户端生态中不可或缺的工具，为用户提供了更加便捷、灵活、可靠的订阅管理解决方案。
