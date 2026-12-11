# ServiceNow PDI 与 Entra SSO 配置笔记

本文整理本次会话中从 ServiceNow 开发者社区申请个人实例，到配置 Microsoft Entra OIDC 登录和 MCP OAuth 的操作。界面名称可能随 ServiceNow 和 Entra 版本变化；公司实例和公司租户需要由相应管理员单独确认，不能直接套用个人环境配置。

## 环境和结果

| 项目 | 本次个人测试环境 |
| --- | --- |
| ServiceNow PDI | `https://dev490727.service-now.com` |
| Entra 租户 | `coolnavy`，租户 ID `1a4ddb3d-c7f8-40a7-93bf-29fe014eba2c` |
| ServiceNow OIDC 和 API 资源应用 | `snow-dev`，客户端 ID `055043c5-491c-4fff-812d-d865819fbd53` |
| MCP 应用 | `snow-mcp-dev`，客户端 ID `8e9887e0-7077-4e98-93cc-0781fc236a83` |

PDI 地址、租户 ID 和客户端 ID 仅作为本次记录，重建实例或应用后应替换。客户端密钥、令牌、授权码、密码和 Cookie 不应写入本文、Git 或聊天记录。

**验证范围：** 用户确认 Entra 浏览器 SSO 登录成功；管理员恢复账户列表显示已启用的 `System Administrator`，但未独立验证恢复登录。MCP 的 ServiceNow API 调用曾返回 `401`，随后调整了令牌版本和 `email` 声明，最终端到端结果尚未确认。另一个 EKS 调用向 `sc_request` 插入记录时返回过 ACL `403`，不能据此断定其与 PDI 使用相同实例或身份。

## 1. 注册开发者账号并申请实例

1. 访问 [ServiceNow Developer](https://developer.servicenow.com/)，注册或登录 ServiceNow 开发者账号；按页面要求完成社区和账号验证。
2. 在开发者门户申请 Personal Developer Instance（PDI），选择门户当前提供的版本并等待实例就绪。
3. 记录实例地址，使用开发者门户提供的管理员方式登录 ServiceNow。PDI 可能因生命周期策略休眠或回收，应以门户当前状态为准。
4. 确认管理员账号可以访问实例，并为后续恢复登录保留当前会话。不要把密码或密钥写入笔记。

## 2. 安装多身份提供商 SSO 插件

1. 在 PDI 中打开插件或应用管理页面，查找 **Multi-Provider SSO Installer**，插件 ID 为 `com.snc.integration.sso.multi.installer`。
2. 安装插件。本次安装未选择演示数据；等待界面报告安装成功并显示插件已就绪。
3. 在导航中找到 **Multi-Provider SSO** 相关模块。安装后仍需配置恢复账户、身份提供商及全局开关。

## 3. 配置管理员账户恢复

1. 打开实例中的 **Account Recovery Properties**，阅读页面对本地登录的提示。启用账户恢复会限制普通本地登录，只有已登记的 ACR 用户可以通过恢复方式登录。
2. 按页面步骤启用账户恢复，并点击 Step 2 的 **here**，为当前管理员完成恢复账户登记。涉及的密码、验证码等直接在页面输入，不要发送到聊天中。
3. 在 **Account Recovery Enrolled Users** 中确认管理员记录的 **Account Recovery Enabled** 为 `true`。本次确认了 `System Administrator` 的记录。
4. 保持现有管理员会话；在开启自动跳转或改变默认登录策略前，先按照实例的恢复流程在独立会话验证恢复入口。登记成功不等同于已经验证恢复登录。

## 4. 创建 Entra 的 ServiceNow 资源应用

1. 登录个人 Entra 租户，在 **App registrations** 中创建单租户应用 `snow-dev`，记录租户 ID 和应用客户端 ID。
2. 在 **Certificates & secrets** 中创建客户端密钥，将密钥的 **Value** 安全保存；不要将 Value 或 Secret ID 贴入聊天或提交 Git。
3. 在 **Authentication** 中配置 Web 重定向 URI。先以 ServiceNow OIDC 实体实际使用的地址为准：本次为 `https://dev490727.service-now.com/navpage.do`。
4. 本次还保留了原有的 `https://dev490727.service-now.com/oauth_redirect.do`。不同集成或版本可能使用不同回调；保留旧地址不代表它就是本次浏览器 SSO 的回调。
5. 确认 Entra 用户的邮箱与 ServiceNow 目标用户的 `email` 字段匹配；实际令牌是否包含所需声明仍需验证。

## 5. 导入 OIDC 身份提供商

1. 在 ServiceNow 的 **Multi-Provider SSO > Identity Providers** 中新建 OIDC 身份提供商，选择通过元数据导入。
2. 输入名称 `Entra snow-dev`、`snow-dev` 客户端 ID、客户端密钥和租户专用 discovery 地址：

   ```text
   https://login.microsoftonline.com/1a4ddb3d-c7f8-40a7-93bf-29fe014eba2c/v2.0/.well-known/openid-configuration
   ```

3. 保存导入结果，确认身份提供商处于 **Active** 状态。通过 OAuth Entity Profile 确认授权类型为 **Authorization Code**，本次使用 `openid`、`profile` 和 `email` 范围。
4. 在关联的 **OIDC Provider Configuration** 中核对 discovery URL、`User Claim=email`、`User Field=email` 和 `SSO Only=false`。不要查看或复制应用密钥。
5. 按需勾选 **Show as Login option**，本次将显示标签设置为 `Microsoft Entra`。保持 **Auto Redirect IdP** 关闭，避免未经验证就强制跳转。
6. 本次已保存的身份提供商记录中 **Default** 为选中。设置默认身份提供商可能影响登录行为；其他环境应先评估并确认恢复入口，不应仅为测试而强制开启默认或自动跳转。

## 6. 启用并验证浏览器 SSO

1. 完成管理员恢复账户登记后，打开 **Multiple Provider SSO Properties**，勾选 **Enable multiple provider SSO** 并保存。本次没有启用自动导入用户。
2. 保留当前管理员会话，使用独立的无痕浏览器打开实例的 `/login.do`，选择 `Microsoft Entra`。
3. 使用个人租户用户完成 Entra 登录和必要授权，确认最终进入 ServiceNow，而不是仅看到 Entra 登录成功或退出页面。
4. 本次用户确认浏览器 SSO 登录成功。该结果只验证浏览器登录，不证明 REST API 接受 Entra 访问令牌。

## 7. 配置 MCP 与 ServiceNow 的委派权限

1. 在 `snow-dev` 的 **Expose an API** 中设置 Application ID URI，并创建委派权限 `servicenow_access`。本次选择仅管理员可同意。
2. 在 `snow-dev` 的 Microsoft Graph 应用清单中，将 `api.requestedAccessTokenVersion` 设置为 `2`。ServiceNow 使用的 v2 discovery 和资源应用签发的令牌版本需要匹配。
3. 本次 ServiceNow OIDC 用户映射使用 `email`。在 `snow-dev` 的 **Token configuration** 中，为 **Access** 令牌添加 `email` 可选声明；页面提示的 Microsoft Graph `email` 权限已显示授权。可选声明并不保证所有用户都有可用邮箱或一定会得到该声明。
4. 创建单租户 Entra 应用 `snow-mcp-dev`，单独创建其客户端密钥并安全保存，不要复用或覆盖原有公司环境的配置。
5. 在 `snow-mcp-dev` 的 **Expose an API** 中创建 `mcp_access`，并在应用清单中将访问令牌版本设为 `2`。
6. 在 `snow-mcp-dev` 的 **API permissions** 中添加 `snow-dev` 的委派权限 `servicenow_access`。本次管理员审核后授权了该权限，以及应用默认的 Microsoft Graph `User.Read`。
7. 在 `snow-mcp-dev` 的 **Authentication** 中注册 MCP OAuth 回调。本次保留了 `http://localhost:3000/auth/callback` 和 `http://localhost:3002/auth/callback`；实际使用服务前缀时，还须注册与对外地址完全一致的 `<public-base-url><service-prefix>/auth/callback`。非本机部署使用 HTTPS。
8. 配置 MCP 服务的 `SERVICENOW_INSTANCE`、`SERVICENOW_AUTH_MODE=oauth`、`SERVICENOW_OBO_SCOPE`、`SNOW_ENTRA_TENANT_ID`、`SNOW_ENTRA_CLIENT_ID`、`SNOW_ENTRA_CLIENT_SECRET`、`SNOW_ENTRA_MCP_SCOPE`、`SNOW_MCP_PUBLIC_BASE_URL` 和 `SNOW_MCP_JWT_SIGNING_KEY`。详细说明、共享状态和部署要求见 [Entra SSO setup](entra-sso.md)。
9. 通过 Copilot 客户端完成 MCP OAuth 登录，再执行一个只读工具调用。分别验证令牌受众、声明、ServiceNow 用户映射与 ACL；浏览器 SSO 成功不能代替这一步。

## 8. 本次排障记录

- **登录页没有 Entra 选项：** 检查 OIDC 身份提供商的 **Show as Login option** 和 SSO 标签；本次启用后登录页显示 `Microsoft Entra`。
- **`ConnectError`：** 容器收到 Zscaler 签发的 HTTPS 证书，但没有信任对应根证书。将经组织确认的根证书与公共 CA 包合并，并只读挂载到容器；不要关闭 TLS 验证。本次 `httpx` 和 `requests` 对实例的未认证 HTTPS 检查均返回 `200`，不代表业务 API 已验证。具体命令见 [Entra SSO setup](entra-sso.md)。
- **API `401`：** 本次日志先显示 Entra v1 颁发者与 ServiceNow v2 OIDC 配置不匹配，随后又显示无法根据 OIDC 声明匹配用户。分别调整资源应用的访问令牌版本和 `email` 可选声明，并重启 MCP 进程以清除进程内旧令牌缓存；调整后的最终业务调用未确认。
- **创建 REQ 返回 ACL `403`：** 本仓库的 `create_request_ticket` 直接向 `sc_request` 表插入记录。读取成功或网页可以建单，并不证明当前 OBO 映射用户拥有该表的 `create` 权限；网页也可能使用服务目录下单流程。应核对实际用户、表及父表 ACL，必要时评估使用 Service Catalog API，不要直接赋予 `admin`。

浏览器回调、访问日志和调试日志可能包含授权码或令牌。分享诊断信息前应去除敏感内容，避免启用会记录完整令牌的调试方式。