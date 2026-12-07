# ConnectU

轻量校园网认证客户端。目前包含哈尔滨工业大学（深圳）SRun + CAS 配置。

运行只需要：

```text
campus-auth.py
schools/hitsz.toml
```

## 使用

不带任何参数运行时，会列出已有学校并让用户按数字选择：

```bash
python3 campus-auth.py
```

只有一个学校配置时，带其他选项可省略 `--school`：

```bash
python3 campus-auth.py --qr
```

也可以显式指定：

```bash
python3 campus-auth.py --school hitsz
python3 campus-auth.py --school hitsz --qr
python3 campus-auth.py --list-schools
```

完整帮助：

```bash
python3 campus-auth.py --help
# 等价写法
python3 campus-auth.py help
```

参数速查：

| 参数 | 说明 |
|---|---|
| `help`, `-h`, `--help` | 显示完整参数表和常用示例 |
| `--list-schools` | 列出已有学校配置 |
| `--check-config` | 只校验配置，不执行登录 |
| `--school <id>` | 指定学校配置，例如 `hitsz` |
| `--schools-dir <path>` | 指定学校配置目录 |
| `--qr` | 使用学校 APP 扫码登录 |
| `--qr-style <mode>` | `auto`、`dark`、`light`、`ansi`、`image` |
| `--qr-image <path>` | 指定二维码 PNG 保存位置 |
| `--qr-open` | 主动打开二维码 PNG |
| `--qr-timeout <seconds>` | 单个二维码的等待时间 |
| `--trust-device` | 二次认证时提交“信任此设备” |
| `--resend` | 重新发送二次认证验证码 |
| `--insecure` | 跳过 HTTPS 证书校验 |
| `[username]` | 可选账号参数；省略时交互输入 |

## 添加新学校

推荐使用交互式向导：

```bash
python3 add_school.py
```

向导会自动探测 SRun 和 CAS，要求使用本人账号实际测试，测试成功后才写入
`schools/<id>.toml`。密码和 MFA 只保存在当前进程内存中。

手动编写配置的完整 TOML 模板、字段说明和可交给其他 Agent 使用的提示词见：

```text
ADD_SCHOOL.md
```

手动配置可以在不登录的情况下先校验：

```bash
python3 campus-auth.py --school <id> --check-config
```

账号密码模式会在终端中询问账号、密码和二次认证验证码。二维码模式不需要账号密码。

Windows CMD/PowerShell 下运行二维码模式时，程序会保存并自动打开
`campus-auth-qr.png`，避免 CMD 字体把终端方块二维码拉变形。Linux、
TrueNAS 默认直接在终端显示二维码。

常用二维码选项：

```bash
python3 campus-auth.py --qr --qr-style dark
python3 campus-auth.py --qr --qr-style light
python3 campus-auth.py --qr --qr-style image
python3 campus-auth.py --qr --qr-image ./login-qr.png
```

## 学校配置

每所学校只使用一个 `schools/<id>.toml`。配置只描述门户、身份认证、
字段名称和 MFA 类型，不包含账号、密码、Cookie 或二维码令牌。

查看现有配置：

```text
schools/hitsz.toml
```

新增学校时复制该文件，修改 `id`、域名、路径和认证参数，并将文件名
改为 `<id>.toml`。当前核心实现只启用了：

```text
portal_driver = "srun"
identity_driver = "cas"
password.cipher = "aes-cbc-prefix64"
```

## 依赖

- Python 3.11 或更高版本；
- `cryptography` 模块，或系统中的 `openssl` 命令；
- 终端二维码不依赖第三方库，PNG 解码和渲染使用标准库实现。

脚本不会绕过验证码或多因子认证，也不会保存用户密码。
