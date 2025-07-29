[点击前往](https://tranvideo.clash.ink/api-docs.html) `https://tranvideo.clash.ink/api-docs.html`

**_注意_**

_此文档介绍的为`tranvideo.clash.ink`的公开API。如果你自行部署`tranvideo`项目，需要修改API的`BaseURL`_

<html>
<body>
<!--StartFragment--><p>API 接口概览</p>

分类 | 方法 | 端点 | 功能描述
-- | -- | -- | --
认证 | GET | /api/invitation/check/{invite_code} | 验证邀请码有效性
状态 | GET | /api/status | 获取系统状态和队列信息
状态 | GET | /api/whisper/health | 检查Whisper服务健康状态
处理 | POST | /api/process/srt/{invite_code} | 单文件生成SRT字幕
处理 | POST | /api/process/video/{invite_code} | 单文件生成带字幕视频
处理 | POST | /api/batch/process/{invite_code} | 批量处理多个视频文件
查询 | GET | /api/task/{task_id} | 查询单个任务状态
查询 | GET | /api/batch/{batch_id} | 查询批量任务状态
下载 | GET | /api/download/srt/{filename} | 下载SRT字幕文件
下载 | GET | /api/download/video/{filename} | 下载带字幕视频文件
下载 | GET | /api/batch/download/{batch_id} | 下载批量任务压缩包
配置 | GET | /api/tranpy/config-ollama-api/{api_url} | 配置Ollama API地址
配置 | GET | /api/tranpy/config-ollama-model/{model_name} | 配置Ollama模型名称
配置 | GET | /api/tranpy/config | 获取当前配置信息
管理 | POST | /api/administrator/delete_all_cache | 清除所有缓存文件


<!--EndFragment-->
</body>
</html>


