# 部署与安全 / Deployment and Security

## 环境要求 / Requirements
- PHP 8.0+（建议开启 `curl`、`json`、`mbstring`）
- Web Server: Nginx / Apache
- 建议 HTTPS 部署

## Nginx 必配规则 / Required Nginx Rules
> Nginx 不识别 `.htaccess`，请手动拦截敏感目录。  
> Nginx does not read `.htaccess`; block sensitive directories explicitly.

```nginx
location ~ /(ai_data|ssl)/ {
    deny all;
    return 403;
}
```

## 数据与密钥安全 / Data & Key Safety
- 不要把 `ai_data/providers.json`、`.env`、私钥提交到仓库
- 保留 `ai_data/.htaccess` 和 `ai_data/.gitkeep` 作为安全占位
- 公开仓库前检查 `.gitignore` 是否生效

## Windows 安装包说明 / Windows Installer Notes
- 安装包内置 PHP 运行时与 VC++ 依赖检测
- `AdaChat.iss` 已改为相对路径，支持他人复现构建
