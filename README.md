# CUIT_Web — 成都信息工程大学校园网自动登录工具

自动探测校园网网关重定向、完成 CAS 认证并选择运营商联网的 Python 脚本。

## 功能

- 开机/断网后自动检测是否已在线，避免重复登录
- 探测网关劫持 → 解析 `flowSessionId` → CAS 账号密码登录
- 自动选择指定运营商（电信 / 移动 / 联通）完成联网
- 支持 `--status` 查询当前在线状态、`--logout` 注销当前会话
- 支持 `--debug` 保存中间页面，便于排查门户改版问题

## 依赖

```bash
pip install requests pycryptodome
```

## 使用方法

1. **配置账号**：编辑同目录下的 `config.json`

   ```json
   {
     "username": "你的学号",
     "password": "你的密码",
     "service": "电信",
     "debug": false
   }
   ```

2. **运行登录**：双击 `run.bat` 或在终端执行

   ```bash
   python campus_login.py
   ```

3. **常用命令**

   | 命令 | 说明 |
   |------|------|
   | `python campus_login.py` | 尝试登录（已在在线则跳过）|
   | `python campus_login.py --status` | 查询当前是否在线 |
   | `python campus_login.py --logout` | 注销当前在线会话 |
   | `python campus_login.py --debug` | 调试模式，保存中间页供排查 |

4. **开机自启动**（可选）  
   将 `launcher.vbs` 复制到 Windows 启动文件夹：

   ```
   Win+R → shell:startup → 把 launcher.vbs 复制进去
   ```

## 文件说明

| 文件 | 说明 |
|------|------|
| `campus_login.py` | 主程序 |
| `config.json` | 配置文件（含学号密码，请勿提交到公开仓库） |
| `run.bat` | Windows 一键启动脚本 |
| `launcher.vbs` | 无窗口后台启动脚本（用于开机自启） |
| `campus_debug.log` | 详细调试日志（运行时自动生成） |
| `auto_login.log` | 登录简要日志 |

## 注意事项

- `config.json` 包含你的账号密码，**已加入 `.gitignore`，请勿手动添加到 git 追踪**
- 若登录失败，可添加 `--debug` 参数并将生成的 `debug_*.html` 和 `campus_debug.log` 发给开发者
- 本项目仅针对成都信息工程大学校园网设计，其他学校可能需要调整参数

## License

MIT
