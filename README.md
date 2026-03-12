# Render修复配置包使用指南

## 概述
本配置包针对底盘资源网站在Render平台部署失败（构建超时、Python版本兼容性问题）进行了优化。包含以下文件：

1. `render.yaml` - 优化后的部署配置，包含启动命令、健康检查路径
2. `requirements.txt` - 精简依赖配置，使用宽松版本约束
3. `runtime.txt` - 指定Python 3.10版本，提高兼容性
4. `README.md` - 本操作指南

## 适用场景
- 在Render平台重新创建Web Service（新账号）
- 修复构建超时、依赖冲突问题
- 提高部署成功率

## 文件说明

### render.yaml
- **rootDirectory**: `src/api`（应用代码目录）
- **buildCommand**: `pip install -r requirements.txt`（统一依赖文件）
- **startCommand**: 优化了gunicorn参数，添加超时设置（120秒）、单个worker、访问日志
- **healthCheckPath**: `/api/health`（专用健康检查接口）
- **envVars**: 保留原有环境变量，移除冗余的PYTHON_VERSION（由runtime.txt指定）

### requirements.txt
- 合并了原有的requirements_v2.txt内容
- 使用`>=`版本约束，允许Render选择兼容版本，避免因精确版本不匹配导致的安装失败
- 包含6个核心依赖：Flask、Flask-CORS、PyJWT、requests、cachetools、gunicorn

### runtime.txt
- 指定Python 3.10版本，比Python 3.9.0更稳定且兼容性更好
- Render平台对Python 3.10支持良好，构建速度更快

## 部署步骤

### 第一步：准备项目文件
1. 下载完整的项目文件包：[1.zip](computer://outputs/部署/1.zip)（已包含所有必需文件）
2. 在本地解压`1.zip`，得到项目文件夹（包含`vercel.json`、`api/`、`src/`、`data/`等目录）
3. 用本配置包的文件**替换**项目中的对应文件：
   - 将`render.yaml`复制到项目根目录，覆盖原有文件
   - 将`requirements.txt`复制到`src/api/`目录，覆盖原有文件
   - 将`runtime.txt`复制到项目根目录，覆盖原有文件

**文件位置确认表**：
| 文件 | 正确位置 |
|------|----------|
| `render.yaml` | 项目根目录（与`vercel.json`同级） |
| `requirements.txt` | `src/api/`目录内 |
| `runtime.txt` | 项目根目录 |

### 第二步：登录Render控制台
1. 访问 https://dashboard.render.com
2. 使用您的账号登录（新注册账号）
3. 点击右上角 **"+ New"** 按钮
4. 选择 **"Web Service"**

### 第三步：创建Web Service
1. 在"Connect a repository"页面，**滚动到最下方**
2. 找到 **"Manual Deploy"** 区域（或"Upload .zip"选项）
3. 将整个项目文件夹（包含优化配置文件）压缩为ZIP包
4. 拖拽ZIP包到上传区域，或点击"Select Files"选择

**关键配置**：
- **Name**: `chassis-resource-platform`（建议保持相同名称）
- **Environment**: Python 3（自动识别runtime.txt）
- **Region**: 保持默认
- **Plan**: Free（免费计划）

### 第四步：监控部署过程
1. 点击"Create Web Service"后，Render会自动开始构建
2. 观察构建日志，确认依赖安装成功（通常3-5分钟）
3. 构建完成后，查看运行时日志，确认应用启动成功

**预期成功标志**：
- 构建日志显示：`Successfully installed ...`
- 运行时日志显示：`Application startup complete.`
- 服务状态变为"Live"

### 第五步：验证网站功能
部署完成后，Render会提供公开URL，格式如：`https://chassis-resource-platform.onrender.com`

请测试以下功能：
1. **健康检查**: 访问 `https://chassis-resource-platform.onrender.com/api/health`，应返回`{"status":"healthy"}`
2. **网站首页**: 访问 `https://chassis-resource-platform.onrender.com/`，应显示底盘资源网站
3. **产品查询**: 使用查询功能，验证数据库连接正常
4. **费用预估**: 测试费用/周期预估工具是否正常工作

## 故障排除

### 问题1：构建仍然超时
**可能原因**：Render免费计划资源限制、网络问题
**解决方案**：
1. 清除构建缓存：进入服务 → Settings → "Clear Build Cache"
2. 进一步精简依赖：暂时移除非核心包（如PyJWT、requests）
3. 考虑切换平台：使用Vercel或国内托管方案

### 问题2：应用启动失败
**可能原因**：数据库路径错误、环境变量缺失
**解决方案**：
1. 检查运行时日志中的错误信息
2. 确认数据库文件`data/底盘资源.db`包含在ZIP包中
3. 验证环境变量配置（特别是微信相关变量，如无需可留空）

### 问题3：健康检查失败
**可能原因**：应用启动慢、健康检查路径配置错误
**解决方案**：
1. 延长健康检查超时时间（如需，可在render.yaml中添加`healthCheckTimeoutSeconds: 120`）
2. 确认`/api/health`接口存在且快速响应

## 后续操作
1. **反馈URL**：部署成功后，请将获得的Render URL反馈给扣子，以便验证部署状态
2. **内部测试**：验证通过后，将按计划启动内部团队测试（事项24，当前安排在2026-03-16 14:00）
3. **数据更新**：后续数据更新可通过网页管理后台或Excel导入方式实现

## 联系支持
如遇到本指南未覆盖的问题，请：
1. 截图Render控制台的具体错误界面
2. 复制构建日志的关键错误部分
3. 反馈给扣子，将提供针对性解决方案