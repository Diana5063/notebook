# phpstudy当前自带的nginx版本最高是1.25.2，为了安全考虑，需要升级到1.30以上，我的升级方案如下

## 一、下载新版本
打开官方页面：
https://nginx.org/en/download.html在 Windows 下载区域选择：
- nginx/Windows-1.30.9：推荐，稳定版。
- nginx/Windows-1.31.11：主线版，包含较新的功能。
  建议下载稳定版：
  下载 Nginx 1.30.9 Windows ZIP注意：Nginx 官方 Windows 版本目前仍属于 Proof-of-Concept 实现，官方建议主要用于开发和测试，不建议直接作为生产环境的高性能 Web Server。

我下载的1.31.11，解压后的目录 D:\phpstudy_pro\Extensions\Nginx1.31.11 (是phpstudy的扩展目录)，解压后的目录
Nginx1.31.11
    nginx.exe
    conf
    contrib
    docs
    html
    logs


## 二、备份旧版本
先在 PHPStudy 中停止 Nginx 1.25.2，将D:\phpstudy_pro\Extensions\Nginx1.25.2复制到D:\software\backup\Nginx1.25.2
尤其要备份以下内容：
- conf\nginx.conf：主配置文件。
- conf\vhosts\：网站虚拟主机配置。
- conf\ssl\：SSL 证书。
- logs\：日志。
- conf\ 下的其他自定义配置文件。
  不要直接覆盖旧版本。


## 三、迁移原有配置
在powershell中执行以下命令

$old = "D:\phpstudy_pro\Extensions\Nginx1.25.2"
$new = "D:\phpstudy_pro\Extensions\Nginx1.31.11"

Copy-Item "$new\conf" "$new\conf.default" -Recurse //备份新版本默认配置

Copy-Item "$old\conf\*" "$new\conf\" -Recurse -Force //迁移旧版本配置

这样可以保留：
- 原有网站的 vhosts 配置。
- SSL 证书配置。
- PHP FastCGI 转发配置。
- 伪静态规则。
- 自定义 HTTP 安全配置。
  注意： 迁移后需要检查 nginx.conf和conf\vhosts 中的路径，特别是是否存在写死的：D:/phpstudy_pro/Extensions/Nginx1.25.2/ 需要根据新目录调整为：D:/phpstudy_pro/Extensions/Nginx1.31.11/
  另外，检查 include、ssl_certificate、ssl_certificate_key、日志目录等配置。

## 四、常用命令
打开命令行并进入目录(/d 参数用于跨盘符切换（从 C 盘跳到 D 盘），不加可能切不过去。)
cd /d D:\phpstudy_pro\Extensions\Nginx1.31.11

| 操作 | 命令 | 说明 |
|---|---|---|
| **启动** | `start nginx` | 后台启动，无窗口阻塞，推荐<websource>source_group_web_1</websource> |
| **启动（指定配置）** | `start nginx -c conf\nginx.conf` | 指定配置文件路径启动<websource>source_group_web_2</websource> |
| **测试配置** | `nginx -t` | 检查语法，显示 `successful` 才算通过<websource>source_group_web_3</websource> |
| **重载配置** | `nginx -s reload` | 改完配置后热更新，不中断服务<websource>source_group_web_4</websource> |
| **优雅停止** | `nginx -s quit` | 等当前请求处理完再退出，日常首选<websource>source_group_web_5</websource> |
| **强制停止** | `nginx -s stop` | 立即终止，用于卡死等紧急情况<websource>source_group_web_6</websource> |
| **重开日志** | `nginx -s reopen` | 日志切割后使用<websource>source_group_web_7</websource> |
| **查看版本** | `nginx -v` | 显示版本号 |
| **查看详细版本** | `nginx -V` | 含编译参数和已启用模块<websource>source_group_web_8</websource> |
| **打印全部配置** | `nginx -T` | 测试并输出所有生效配置<websource>source_group_web_9</websource> |

状态检查与兜底,查看是否有 nginx 进程在跑，有则说明已启动3。
tasklist /fi "imagename eq nginx.exe"

如果进程卡死、上面命令都不管用，强制清理所有 nginx 进程。
taskkill /f /im nginx.exe




