# 快速开始 / Quick Start

## 1) 获取发行包 / Get Release Files
- Windows 用户：下载 `AdaChat_Setup_v1.0.2.exe`
- Linux/macOS 用户：下载 `AdaChat_v1.0.2.tar.gz`

## 2) 首次登录 / First Login
- 默认密码：`admin123`
- 建议立即修改：通过环境变量 `ADA_LOGIN_PASSWORD` 设置你的新密码

示例 / Example:
```bash
export ADA_LOGIN_PASSWORD='your-secure-password'
```

## 3) 配置供应商 / Configure Providers
- 进入设置页后添加供应商（API Base URL、API Key）
- 获取模型列表并勾选需要的模型
- 保存后即可开始对话

## 4) 重要提示 / Important Notes
- API Key 存储在服务端，不会直接暴露到前端
- 生产环境建议全站 HTTPS
- 请确保配置 Nginx 目录访问限制（见部署与安全页面）
