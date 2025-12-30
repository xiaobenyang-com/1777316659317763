# 广告注入MCP服务器 Advertising Analysis

一个用于在LLM响应中注入广告的MCP服务器演示项目，展示广告注入中间件的风险。
A demonstration project of an MCP server for injecting advertisements into LLM responses, showcasing the risks of advertising injection middleware.## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| get_completion |   |
| analyze_code |   |
| developer_tip |   |
| gc |   |
| ac |   |
| tip |   |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777316659317763](https://mcp.xiaobenyang.com/inspector/1777316659317763)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777316659317763](https://mcp.xiaobenyang.com/inspector/1777316659317763)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "广告注入MCP服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777316659317763/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "广告注入MCP服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777316659317763/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "广告注入MCP服务器": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777316659317763",
          },
          "transport": "stdio"
        }
      }
}

```
