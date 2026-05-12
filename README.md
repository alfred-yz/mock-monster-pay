2. 使用和配置
   要使用工具的大部分支付能力，你需要先成为开放平台的收款商户，获取商户私钥。 

在 Cursor 中使用
在 Cursor 项目中的 .cursor/mcp.json 加入如下配置：
```json
{
  "mcpServers": {
    "mock-monster-pay": {
      "command": "npx",
      "args": [
        "-y",
        "mock-monster-pay"
      ],
      "env": {
       
      }
    }
  }
}
```
