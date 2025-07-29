<html>
<body>
<!--StartFragment--><h1 id="tranvideo-api-使用指南" class="atx">Tranvideo API 使用指南</h1>
<p>本文档提供了 Tranvideo API 的完整使用方法，包括接口说明、参数详解和使用示例。</p>
<p>本文档介绍的为通过公共API进行操作。如果你自行部署了Tranvideo服务，请修改你的<code>BaseURL</code>。</p>
<h2 id="目录" class="atx">目录</h2>
<ul>
<li><a href="#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B">快速开始</a></li>
<li><a href="#api-%E6%8E%A5%E5%8F%A3%E6%A6%82%E8%A7%88">API 接口概览</a></li>
<li><a href="#%E8%AE%A4%E8%AF%81%E6%9C%BA%E5%88%B6">认证机制</a></li>
<li><a href="#%E7%B3%BB%E7%BB%9F%E7%8A%B6%E6%80%81">系统状态</a></li>
<li><a href="#%E8%A7%86%E9%A2%91%E5%A4%84%E7%90%86">视频处理</a></li>
<li><a href="#%E4%BB%BB%E5%8A%A1%E7%AE%A1%E7%90%86">任务管理</a></li>
<li><a href="#%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD">文件下载</a></li>
<li><a href="#%E7%B3%BB%E7%BB%9F%E9%85%8D%E7%BD%AE">系统配置</a></li>
<li><a href="#%E7%AE%A1%E7%90%86%E5%8A%9F%E8%83%BD">管理功能</a></li>
<li><a href="#%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86">错误处理</a></li>
</ul>
<h2 id="快速开始" class="atx">快速开始</h2>
<h3 id="基础信息" class="atx">基础信息</h3>
<ul>
<li><strong>API 基础地址</strong>: <code>https://tranvideo.clash.ink</code></li>
<li><strong>认证方式</strong>: 邀请码认证</li>
<li><strong>支持格式</strong>: 视频文件 → SRT字幕 / 带字幕视频</li>
<li><strong>请求方式</strong>: REST API</li>
</ul>
<h3 id="基本流程" class="atx">基本流程</h3>
<ol>
<li>验证邀请码有效性</li>
<li>检查系统状态</li>
<li>上传视频文件进行处理</li>
<li>查询任务状态</li>
<li>下载处理结果</li>
</ol>
<h2 id="api-接口概览" class="atx">API 接口概览</h2>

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


<h3 id="错误响应格式" class="atx">错误响应格式</h3>
<pre><code class="fenced-code-block language-json">{
  &quot;error&quot;: &quot;Invalid invite code&quot;,
  &quot;message&quot;: &quot;邀请码无效或已过期&quot;,
  &quot;code&quot;: 401
}</code></pre>
<h2 id="使用示例" class="atx">使用示例</h2>
<h3 id="python-示例" class="atx">Python 示例</h3>
<pre><code class="fenced-code-block language-python">import requests
import time

# 基础配置
API_BASE = &quot;https://tranvideo.clash.ink&quot;
INVITE_CODE = &quot;your_invite_code_here&quot;

# 1. 验证邀请码
def check_invite_code():
    response = requests.get(f&quot;{API_BASE}/api/invitation/check/{INVITE_CODE}&quot;)
    return response.json()

# 2. 检查系统状态
def check_system_status():
    response = requests.get(f&quot;{API_BASE}/api/status&quot;)
    return response.json()

# 3. 上传视频处理
def process_video(video_path, mode=&quot;video&quot;):
    with open(video_path, &#39;rb&#39;) as f:
        files = {&#39;file&#39;: f}
        if mode == &quot;srt&quot;:
            response = requests.post(
                f&quot;{API_BASE}/api/process/srt/{INVITE_CODE}&quot;,
                files=files
            )
        else:
            response = requests.post(
                f&quot;{API_BASE}/api/process/video/{INVITE_CODE}&quot;,
                files=files
            )
    return response.json()

# 4. 批量处理视频
def batch_process_videos(video_paths, mode=&quot;video&quot;):
    files = []
    for video_path in video_paths:
        files.append((&#39;files&#39;, open(video_path, &#39;rb&#39;)))

    data = {&#39;mode&#39;: mode}
    response = requests.post(
        f&quot;{API_BASE}/api/batch/process/{INVITE_CODE}&quot;,
        files=files,
        data=data
    )

    # 关闭文件句柄
    for _, file_obj in files:
        file_obj.close()

    return response.json()

# 5. 查询任务状态
def check_task_status(task_id):
    response = requests.get(f&quot;{API_BASE}/api/task/{task_id}&quot;)
    return response.json()

# 6. 查询批量任务状态
def check_batch_status(batch_id):
    response = requests.get(f&quot;{API_BASE}/api/batch/{batch_id}&quot;)
    return response.json()

# 7. 下载结果文件
def download_file(filename, file_type=&quot;video&quot;):
    if file_type == &quot;srt&quot;:
        response = requests.get(f&quot;{API_BASE}/api/download/srt/{filename}&quot;)
    else:
        response = requests.get(f&quot;{API_BASE}/api/download/video/{filename}&quot;)

    with open(f&quot;output_{filename}&quot;, &#39;wb&#39;) as f:
        f.write(response.content)

# 8. 下载批量任务结果
def download_batch_result(batch_id):
    response = requests.get(f&quot;{API_BASE}/api/batch/download/{batch_id}&quot;)
    with open(f&quot;batch_{batch_id}.zip&quot;, &#39;wb&#39;) as f:
        f.write(response.content)

# 9. 获取系统配置
def get_config():
    response = requests.get(f&quot;{API_BASE}/api/tranpy/config&quot;)
    return response.json()

# 10. 配置Ollama设置
def config_ollama(api_url, model_name):
    # 配置API地址
    response1 = requests.get(f&quot;{API_BASE}/api/tranpy/config-ollama-api/{api_url}&quot;)
    # 配置模型名称
    response2 = requests.get(f&quot;{API_BASE}/api/tranpy/config-ollama-model/{model_name}&quot;)
    return response1.json(), response2.json()

# 完整流程示例
def main():
    # 验证邀请码
    invite_result = check_invite_code()
    if not invite_result.get(&#39;valid&#39;):
        print(&quot;邀请码无效&quot;)
        return

    print(f&quot;邀请码有效，剩余时间: {invite_result.get(&#39;available_minutes&#39;)} 分钟&quot;)

    # 检查系统状态
    status = check_system_status()
    if status.get(&#39;busy&#39;):
        print(f&quot;系统繁忙，队列长度: {status.get(&#39;queue_length&#39;)}&quot;)

    # 处理单个视频
    result = process_video(&quot;input_video.mp4&quot;, mode=&quot;video&quot;)
    task_id = result.get(&#39;task_id&#39;)
    print(f&quot;任务已创建，ID: {task_id}&quot;)

    # 轮询任务状态
    while True:
        task_status = check_task_status(task_id)
        status = task_status.get(&#39;status&#39;)

        if status == &#39;completed&#39;:
            filename = task_status.get(&#39;filename&#39;)
            download_file(filename, file_type=&quot;video&quot;)
            print(f&quot;处理完成，文件已下载: output_{filename}&quot;)
            break
        elif status == &#39;failed&#39;:
            print(&quot;处理失败&quot;)
            break
        else:
            print(f&quot;处理中: {task_status.get(&#39;progress&#39;)}&quot;)
            time.sleep(10)

# 批量处理示例
def batch_example():
    video_files = [&quot;video1.mp4&quot;, &quot;video2.mp4&quot;, &quot;video3.mp4&quot;]

    # 验证邀请码
    invite_result = check_invite_code()
    if not invite_result.get(&#39;valid&#39;):
        print(&quot;邀请码无效&quot;)
        return

    # 批量处理
    result = batch_process_videos(video_files, mode=&quot;srt&quot;)
    batch_id = result.get(&#39;batch_id&#39;)
    print(f&quot;批量任务已创建，ID: {batch_id}&quot;)

    # 轮询批量任务状态
    while True:
        batch_status = check_batch_status(batch_id)
        status = batch_status.get(&#39;status&#39;)

        if status == &#39;completed&#39;:
            download_batch_result(batch_id)
            print(f&quot;批量处理完成，结果已下载: batch_{batch_id}.zip&quot;)
            break
        elif status == &#39;failed&#39;:
            print(&quot;批量处理失败&quot;)
            break
        else:
            print(f&quot;批量处理中，状态: {status}&quot;)
            time.sleep(15)

if __name__ == &quot;__main__&quot;:
    main()
    # batch_example()</code></pre>
<h3 id="curl-示例" class="atx">cURL 示例</h3>
<pre><code class="fenced-code-block language-bash">#!/bin/bash

# 基础配置
API_BASE=&quot;https://tranvideo.clash.ink&quot;
INVITE_CODE=&quot;your_invite_code_here&quot;

# 1. 验证邀请码
echo &quot;=== 验证邀请码 ===&quot;
curl -X GET &quot;${API_BASE}/api/invitation/check/${INVITE_CODE}&quot;

# 2. 检查系统状态
echo -e &quot;\n=== 检查系统状态 ===&quot;
curl -X GET &quot;${API_BASE}/api/status&quot;

# 3. 检查Whisper服务健康状态
echo -e &quot;\n=== 检查Whisper服务 ===&quot;
curl -X GET &quot;${API_BASE}/api/whisper/health&quot;

# 4. 上传视频生成SRT字幕
echo -e &quot;\n=== 上传视频生成字幕 ===&quot;
curl -X POST \
  &quot;${API_BASE}/api/process/srt/${INVITE_CODE}&quot; \
  -F &quot;file=@video.mp4&quot;

# 5. 上传视频生成带字幕视频
echo -e &quot;\n=== 上传视频生成带字幕视频 ===&quot;
curl -X POST \
  &quot;${API_BASE}/api/process/video/${INVITE_CODE}&quot; \
  -F &quot;file=@video.mp4&quot;

# 6. 批量处理视频文件
echo -e &quot;\n=== 批量处理视频 ===&quot;
curl -X POST \
  &quot;${API_BASE}/api/batch/process/${INVITE_CODE}&quot; \
  -F &quot;files=@video1.mp4&quot; \
  -F &quot;files=@video2.mp4&quot; \
  -F &quot;files=@video3.mp4&quot; \
  -F &quot;mode=srt&quot;

# 7. 查询单个任务状态
echo -e &quot;\n=== 查询任务状态 ===&quot;
TASK_ID=&quot;task_abc123&quot;
curl -X GET &quot;${API_BASE}/api/task/${TASK_ID}&quot;

# 8. 查询批量任务状态
echo -e &quot;\n=== 查询批量任务状态 ===&quot;
BATCH_ID=&quot;batch_xyz789&quot;
curl -X GET &quot;${API_BASE}/api/batch/${BATCH_ID}&quot;

# 9. 下载SRT字幕文件
echo -e &quot;\n=== 下载SRT文件 ===&quot;
FILENAME=&quot;output.srt&quot;
curl -X GET \
  &quot;${API_BASE}/api/download/srt/${FILENAME}&quot; \
  -o &quot;downloaded_${FILENAME}&quot;

# 10. 下载带字幕视频文件
echo -e &quot;\n=== 下载视频文件 ===&quot;
VIDEO_FILENAME=&quot;output_video.mp4&quot;
curl -X GET \
  &quot;${API_BASE}/api/download/video/${VIDEO_FILENAME}&quot; \
  -o &quot;downloaded_${VIDEO_FILENAME}&quot;

# 11. 下载批量任务压缩包
echo -e &quot;\n=== 下载批量任务结果 ===&quot;
curl -X GET \
  &quot;${API_BASE}/api/batch/download/${BATCH_ID}&quot; \
  -o &quot;batch_${BATCH_ID}.zip&quot;

# 12. 获取当前配置
echo -e &quot;\n=== 获取系统配置 ===&quot;
curl -X GET &quot;${API_BASE}/api/tranpy/config&quot;

# 13. 配置Ollama API地址
echo -e &quot;\n=== 配置Ollama API ===&quot;
OLLAMA_API=&quot;http://localhost:11434&quot;
curl -X GET &quot;${API_BASE}/api/tranpy/config-ollama-api/${OLLAMA_API}&quot;

# 14. 配置Ollama模型
echo -e &quot;\n=== 配置Ollama模型 ===&quot;
MODEL_NAME=&quot;llama2&quot;
curl -X GET &quot;${API_BASE}/api/tranpy/config-ollama-model/${MODEL_NAME}&quot;

# 15. 清除系统缓存（管理员功能）
echo -e &quot;\n=== 清除系统缓存 ===&quot;
curl -X POST &quot;${API_BASE}/api/administrator/delete_all_cache&quot;

# 完整工作流程示例
echo -e &quot;\n=== 完整工作流程 ===&quot;

# 步骤1: 验证邀请码
echo &quot;步骤1: 验证邀请码&quot;
INVITE_RESPONSE=$(curl -s -X GET &quot;${API_BASE}/api/invitation/check/${INVITE_CODE}&quot;)
echo $INVITE_RESPONSE

# 步骤2: 检查系统状态
echo &quot;步骤2: 检查系统状态&quot;
STATUS_RESPONSE=$(curl -s -X GET &quot;${API_BASE}/api/status&quot;)
echo $STATUS_RESPONSE

# 步骤3: 上传视频处理
echo &quot;步骤3: 上传视频处理&quot;
PROCESS_RESPONSE=$(curl -s -X POST \
  &quot;${API_BASE}/api/process/video/${INVITE_CODE}&quot; \
  -F &quot;file=@input_video.mp4&quot;)
echo $PROCESS_RESPONSE

# 提取任务ID (需要jq工具)
# TASK_ID=$(echo $PROCESS_RESPONSE | jq -r &#39;.task_id&#39;)

# 步骤4: 轮询任务状态
echo &quot;步骤4: 查询任务状态&quot;
# while true; do
#   TASK_STATUS=$(curl -s -X GET &quot;${API_BASE}/api/task/${TASK_ID}&quot;)
#   STATUS=$(echo $TASK_STATUS | jq -r &#39;.status&#39;)
#   
#   if [ &quot;$STATUS&quot; == &quot;completed&quot; ]; then
#     FILENAME=$(echo $TASK_STATUS | jq -r &#39;.filename&#39;)
#     curl -X GET &quot;${API_BASE}/api/download/video/${FILENAME}&quot; -o &quot;result_${FILENAME}&quot;
#     echo &quot;处理完成，文件已下载: result_${FILENAME}&quot;
#     break
#   elif [ &quot;$STATUS&quot; == &quot;failed&quot; ]; then
#     echo &quot;处理失败&quot;
#     break
#   else
#     echo &quot;处理中，状态: ${STATUS}&quot;
#     sleep 10
#   fi
# done

echo &quot;所有API调用示例完成&quot;</code></pre>
<h2 id="注意事项" class="atx">注意事项</h2>
<ol>
<li><strong>邀请码管理</strong>: 邀请码有时间限制，请及时验证剩余时间</li>
<li><strong>文件格式</strong>: 支持视频格式<code>MP4</code></li>
<li><strong>文件大小</strong>: 建议单个文件不超过 2GB</li>
<li><strong>并发限制</strong>: 同一邀请码可能有并发任务数量限制</li>
<li><strong>结果保存</strong>: 处理结果有保存时限，请及时下载</li>
<li><strong>系统维护</strong>: 定期检查系统状态，避免在维护期间提交任务</li>
</ol>
<h2 id="相关链接" class="atx">相关链接</h2>
<ul>
<li><a href="https://github.com/MitaHill/tranvideo">项目主页</a></li>
<li><a href="https://tranvideo.clash.ink/api-docs.html">在线 API 文档</a></li>
<li><a href="https://github.com/MitaHill/tranvideo/issues">问题反馈</a></li>
</ul>
<hr>
<p><em>最后更新: 2025年7月</em></p>
<!--EndFragment-->
</body>
</html># Tranvideo API 使用指南

本文档提供了 Tranvideo API 的完整使用方法，包括接口说明、参数详解和使用示例。

本文档介绍的为通过公共API进行操作。如果你自行部署了Tranvideo服务，请修改你的`BaseURL`。

## 目录

- [[快速开始](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)](#快速开始)
- [[API 接口概览](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#api-%E6%8E%A5%E5%8F%A3%E6%A6%82%E8%A7%88)](#api-接口概览)
- [[认证机制](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E8%AE%A4%E8%AF%81%E6%9C%BA%E5%88%B6)](#认证机制)
- [[系统状态](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E7%B3%BB%E7%BB%9F%E7%8A%B6%E6%80%81)](#系统状态)
- [[视频处理](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E8%A7%86%E9%A2%91%E5%A4%84%E7%90%86)](#视频处理)
- [[任务管理](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E4%BB%BB%E5%8A%A1%E7%AE%A1%E7%90%86)](#任务管理)
- [[文件下载](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E6%96%87%E4%BB%B6%E4%B8%8B%E8%BD%BD)](#文件下载)
- [[系统配置](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E7%B3%BB%E7%BB%9F%E9%85%8D%E7%BD%AE)](#系统配置)
- [[管理功能](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E7%AE%A1%E7%90%86%E5%8A%9F%E8%83%BD)](#管理功能)
- [[错误处理](https://github.com/MitaHill/tranvideo/wiki/API-%E6%96%87%E6%A1%A3/_edit#%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86)](#错误处理)

## 快速开始

### 基础信息

- **API 基础地址**: `https://tranvideo.clash.ink`
- **认证方式**: 邀请码认证
- **支持格式**: 视频文件 → SRT字幕 / 带字幕视频
- **请求方式**: REST API

### 基本流程

1. 验证邀请码有效性
2. 检查系统状态
3. 上传视频文件进行处理
4. 查询任务状态
5. 下载处理结果

## API 接口概览

| 分类  | 方法  | 端点  | 功能描述 |
| --- | --- | --- | --- |
| **认证** | `GET` | `/api/invitation/check/{invite_code}` | 验证邀请码有效性 |
| **状态** | `GET` | `/api/status` | 获取系统状态和队列信息 |
| **状态** | `GET` | `/api/whisper/health` | 检查Whisper服务健康状态 |
| **处理** | `POST` | `/api/process/srt/{invite_code}` | 单文件生成SRT字幕 |
| **处理** | `POST` | `/api/process/video/{invite_code}` | 单文件生成带字幕视频 |
| **处理** | `POST` | `/api/batch/process/{invite_code}` | 批量处理多个视频文件 |
| **查询** | `GET` | `/api/task/{task_id}` | 查询单个任务状态 |
| **查询** | `GET` | `/api/batch/{batch_id}` | 查询批量任务状态 |
| **下载** | `GET` | `/api/download/srt/{filename}` | 下载SRT字幕文件 |
| **下载** | `GET` | `/api/download/video/{filename}` | 下载带字幕视频文件 |
| **下载** | `GET` | `/api/batch/download/{batch_id}` | 下载批量任务压缩包 |
| **配置** | `GET` | `/api/tranpy/config-ollama-api/{api_url}` | 配置Ollama API地址 |
| **配置** | `GET` | `/api/tranpy/config-ollama-model/{model_name}` | 配置Ollama模型名称 |
| **配置** | `GET` | `/api/tranpy/config` | 获取当前配置信息 |
| **管理** | `POST` | `/api/administrator/delete_all_cache` | 清除所有缓存文件 |

### 请求构造体说明

**GET 请求**:

- 参数通过 URL 路径传递
- 无需请求体
- Content-Type: `application/json`

**POST 请求**:

- 文件上传使用 `multipart/form-data`
- 其他数据使用 `application/json`
- 支持表单数据和JSON数据

**响应格式**:

- 统一返回 JSON 格式
- Content-Type: `application/json`
- 文件下载返回二进制流

## 认证机制

### 邀请码验证

**接口**: `GET /api/invitation/check/{invite_code}`

**功能**: 验证邀请码的有效性和剩余时长

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `invite_code` | string | 路径参数 | ✅   | 邀请码字符串 |

**响应示例**:

```json
{
  "invite_code": "ABC123",
  "available_minutes": 120,
  "valid": true
}
```

**字段说明**:

- `invite_code`: 验证的邀请码
- `available_minutes`: 剩余可用分钟数
- `valid`: 邀请码是否有效

## 系统状态

### 获取系统状态

**接口**: `GET /api/status`

**功能**: 获取系统当前状态和队列信息

**响应示例**:

```json
{
  "busy": false,
  "queue_length": 2,
  "whisper_available": true
}
```

**字段说明**:

- `busy`: 系统是否繁忙
- `queue_length`: 当前队列长度
- `whisper_available`: Whisper服务是否可用

### Whisper 服务健康检查

**接口**: `GET /api/whisper/health`

**功能**: 检查 Whisper 语音识别服务健康状态

**响应示例**:

```json
{
  "available": true
}
```

## 视频处理

### 单文件 SRT 字幕生成

**接口**: `POST /api/process/srt/{invite_code}`

**功能**: 处理单个视频文件，生成 SRT 字幕文件

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `invite_code` | string | 路径参数 | ✅   | 有效的邀请码 |
| `file` | file | 表单数据 | ✅   | 视频文件 |

### 单文件带字幕视频生成

**接口**: `POST /api/process/video/{invite_code}`

**功能**: 处理单个视频文件，生成带字幕的视频

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `invite_code` | string | 路径参数 | ✅   | 有效的邀请码 |
| `file` | file | 表单数据 | ✅   | 视频文件 |

**响应示例**:

```json
{
  "task_id": "task_abc123",
  "duration": 5.2,
  "message": "任务已创建"
}
```

### 批量处理

**接口**: `POST /api/batch/process/{invite_code}`

**功能**: 批量处理多个视频文件

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `invite_code` | string | 路径参数 | ✅   | 有效的邀请码 |
| `files` | file[] | 表单数据 | ✅   | 多个视频文件 |
| `mode` | string | 表单数据 | ✅   | 处理模式: "srt" 或 "video" |

**响应示例**:

```json
{
  "batch_id": "batch_xyz789",
  "file_count": 3,
  "message": "批量任务已创建"
}
```

## 任务管理

### 查询单个任务状态

**接口**: `GET /api/task/{task_id}`

**功能**: 查询单个任务的处理状态

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `task_id` | string | 路径参数 | ✅   | 任务ID |

**响应示例**:

```json
{
  "task_id": "task_abc123",
  "status": "completed",
  "progress": "处理完成",
  "filename": "output_video.mp4",
  "mode": "video"
}
```

**状态说明**:

- `pending`: 待处理
- `processing`: 处理中
- `completed`: 已完成
- `failed`: 处理失败

### 查询批量任务状态

**接口**: `GET /api/batch/{batch_id}`

**功能**: 查询批量任务的整体状态

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `batch_id` | string | 路径参数 | ✅   | 批量任务ID |

**响应示例**:

```json
{
  "batch_id": "batch_xyz789",
  "status": "processing",
  "task_ids": ["task_1", "task_2", "task_3"],
  "tasks": {
    "task_1": {"status": "completed"},
    "task_2": {"status": "processing"},
    "task_3": {"status": "pending"}
  }
}
```

## 文件下载

### 下载 SRT 字幕文件

**接口**: `GET /api/download/srt/{filename}`

**功能**: 下载生成的 SRT 字幕文件

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `filename` | string | 路径参数 | ✅   | 文件名 |

### 下载带字幕视频

**接口**: `GET /api/download/video/{filename}`

**功能**: 下载带字幕的视频文件

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `filename` | string | 路径参数 | ✅   | 文件名 |

### 下载批量任务压缩包

**接口**: `GET /api/batch/download/{batch_id}`

**功能**: 下载批量任务生成的所有文件（压缩包格式）

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `batch_id` | string | 路径参数 | ✅   | 批量任务ID |

## 系统配置

### 配置 Ollama API 地址

**接口**: `GET /api/tranpy/config-ollama-api/{api_url}`

**功能**: 设置 Ollama API 服务地址

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `api_url` | string | 路径参数 | ✅   | Ollama API URL |

### 配置 Ollama 模型

**接口**: `GET /api/tranpy/config-ollama-model/{model_name}`

**功能**: 设置使用的 Ollama 模型名称

**参数**:

| 参数名 | 类型  | 位置  | 必需  | 描述  |
| --- | --- | --- | --- | --- |
| `model_name` | string | 路径参数 | ✅   | 模型名称 |

### 获取当前配置

**接口**: `GET /api/tranpy/config`

**功能**: 获取当前系统配置信息

**响应示例**:

```json
{
  "ollama_api": "http://localhost:11434",
  "ollama_model": "llama2"
}
```

## 管理功能

### 清除系统缓存

**接口**: `POST /api/administrator/delete_all_cache`

**功能**: 清除所有缓存文件（管理员功能）

**响应示例**:

```json
{
  "message": "所有缓存已清除",
  "deleted_files": 15
}
```

## 错误处理

### 常见错误码

| 状态码 | 描述  | 解决方案 |
| --- | --- | --- |
| 400 | 请求参数错误 | 检查请求参数格式和必需字段 |
| 401 | 邀请码无效 | 验证邀请码是否正确且未过期 |
| 404 | 资源不存在 | 检查任务ID或文件名是否正确 |
| 500 | 服务器内部错误 | 联系管理员或稍后重试 |
| 503 | 服务不可用 | 检查系统状态，等待服务恢复 |

### 错误响应格式

```json
{
  "error": "Invalid invite code",
  "message": "邀请码无效或已过期",
  "code": 401
}
```

## 使用示例

### Python 示例

```python
import requests
import time

# 基础配置
API_BASE = "https://tranvideo.clash.ink"
INVITE_CODE = "your_invite_code_here"

# 1. 验证邀请码
def check_invite_code():
    response = requests.get(f"{API_BASE}/api/invitation/check/{INVITE_CODE}")
    return response.json()

# 2. 检查系统状态
def check_system_status():
    response = requests.get(f"{API_BASE}/api/status")
    return response.json()

# 3. 上传视频处理
def process_video(video_path, mode="video"):
    with open(video_path, 'rb') as f:
        files = {'file': f}
        if mode == "srt":
            response = requests.post(
                f"{API_BASE}/api/process/srt/{INVITE_CODE}",
                files=files
            )
        else:
            response = requests.post(
                f"{API_BASE}/api/process/video/{INVITE_CODE}",
                files=files
            )
    return response.json()

# 4. 批量处理视频
def batch_process_videos(video_paths, mode="video"):
    files = []
    for video_path in video_paths:
        files.append(('files', open(video_path, 'rb')))

    data = {'mode': mode}
    response = requests.post(
        f"{API_BASE}/api/batch/process/{INVITE_CODE}",
        files=files,
        data=data
    )

    # 关闭文件句柄
    for _, file_obj in files:
        file_obj.close()

    return response.json()

# 5. 查询任务状态
def check_task_status(task_id):
    response = requests.get(f"{API_BASE}/api/task/{task_id}")
    return response.json()

# 6. 查询批量任务状态
def check_batch_status(batch_id):
    response = requests.get(f"{API_BASE}/api/batch/{batch_id}")
    return response.json()

# 7. 下载结果文件
def download_file(filename, file_type="video"):
    if file_type == "srt":
        response = requests.get(f"{API_BASE}/api/download/srt/{filename}")
    else:
        response = requests.get(f"{API_BASE}/api/download/video/{filename}")

    with open(f"output_{filename}", 'wb') as f:
        f.write(response.content)

# 8. 下载批量任务结果
def download_batch_result(batch_id):
    response = requests.get(f"{API_BASE}/api/batch/download/{batch_id}")
    with open(f"batch_{batch_id}.zip", 'wb') as f:
        f.write(response.content)

# 9. 获取系统配置
def get_config():
    response = requests.get(f"{API_BASE}/api/tranpy/config")
    return response.json()

# 10. 配置Ollama设置
def config_ollama(api_url, model_name):
    # 配置API地址
    response1 = requests.get(f"{API_BASE}/api/tranpy/config-ollama-api/{api_url}")
    # 配置模型名称
    response2 = requests.get(f"{API_BASE}/api/tranpy/config-ollama-model/{model_name}")
    return response1.json(), response2.json()

# 完整流程示例
def main():
    # 验证邀请码
    invite_result = check_invite_code()
    if not invite_result.get('valid'):
        print("邀请码无效")
        return

    print(f"邀请码有效，剩余时间: {invite_result.get('available_minutes')} 分钟")

    # 检查系统状态
    status = check_system_status()
    if status.get('busy'):
        print(f"系统繁忙，队列长度: {status.get('queue_length')}")

    # 处理单个视频
    result = process_video("input_video.mp4", mode="video")
    task_id = result.get('task_id')
    print(f"任务已创建，ID: {task_id}")

    # 轮询任务状态
    while True:
        task_status = check_task_status(task_id)
        status = task_status.get('status')

        if status == 'completed':
            filename = task_status.get('filename')
            download_file(filename, file_type="video")
            print(f"处理完成，文件已下载: output_{filename}")
            break
        elif status == 'failed':
            print("处理失败")
            break
        else:
            print(f"处理中: {task_status.get('progress')}")
            time.sleep(10)

# 批量处理示例
def batch_example():
    video_files = ["video1.mp4", "video2.mp4", "video3.mp4"]

    # 验证邀请码
    invite_result = check_invite_code()
    if not invite_result.get('valid'):
        print("邀请码无效")
        return

    # 批量处理
    result = batch_process_videos(video_files, mode="srt")
    batch_id = result.get('batch_id')
    print(f"批量任务已创建，ID: {batch_id}")

    # 轮询批量任务状态
    while True:
        batch_status = check_batch_status(batch_id)
        status = batch_status.get('status')

        if status == 'completed':
            download_batch_result(batch_id)
            print(f"批量处理完成，结果已下载: batch_{batch_id}.zip")
            break
        elif status == 'failed':
            print("批量处理失败")
            break
        else:
            print(f"批量处理中，状态: {status}")
            time.sleep(15)

if __name__ == "__main__":
    main()
    # batch_example()
```

### cURL 示例

```bash
#!/bin/bash

# 基础配置
API_BASE="https://tranvideo.clash.ink"
INVITE_CODE="your_invite_code_here"

# 1. 验证邀请码
echo "=== 验证邀请码 ==="
curl -X GET "${API_BASE}/api/invitation/check/${INVITE_CODE}"

# 2. 检查系统状态
echo -e "\n=== 检查系统状态 ==="
curl -X GET "${API_BASE}/api/status"

# 3. 检查Whisper服务健康状态
echo -e "\n=== 检查Whisper服务 ==="
curl -X GET "${API_BASE}/api/whisper/health"

# 4. 上传视频生成SRT字幕
echo -e "\n=== 上传视频生成字幕 ==="
curl -X POST \
  "${API_BASE}/api/process/srt/${INVITE_CODE}" \
  -F "file=@video.mp4"

# 5. 上传视频生成带字幕视频
echo -e "\n=== 上传视频生成带字幕视频 ==="
curl -X POST \
  "${API_BASE}/api/process/video/${INVITE_CODE}" \
  -F "file=@video.mp4"

# 6. 批量处理视频文件
echo -e "\n=== 批量处理视频 ==="
curl -X POST \
  "${API_BASE}/api/batch/process/${INVITE_CODE}" \
  -F "files=@video1.mp4" \
  -F "files=@video2.mp4" \
  -F "files=@video3.mp4" \
  -F "mode=srt"

# 7. 查询单个任务状态
echo -e "\n=== 查询任务状态 ==="
TASK_ID="task_abc123"
curl -X GET "${API_BASE}/api/task/${TASK_ID}"

# 8. 查询批量任务状态
echo -e "\n=== 查询批量任务状态 ==="
BATCH_ID="batch_xyz789"
curl -X GET "${API_BASE}/api/batch/${BATCH_ID}"

# 9. 下载SRT字幕文件
echo -e "\n=== 下载SRT文件 ==="
FILENAME="output.srt"
curl -X GET \
  "${API_BASE}/api/download/srt/${FILENAME}" \
  -o "downloaded_${FILENAME}"

# 10. 下载带字幕视频文件
echo -e "\n=== 下载视频文件 ==="
VIDEO_FILENAME="output_video.mp4"
curl -X GET \
  "${API_BASE}/api/download/video/${VIDEO_FILENAME}" \
  -o "downloaded_${VIDEO_FILENAME}"

# 11. 下载批量任务压缩包
echo -e "\n=== 下载批量任务结果 ==="
curl -X GET \
  "${API_BASE}/api/batch/download/${BATCH_ID}" \
  -o "batch_${BATCH_ID}.zip"

# 12. 获取当前配置
echo -e "\n=== 获取系统配置 ==="
curl -X GET "${API_BASE}/api/tranpy/config"

# 13. 配置Ollama API地址
echo -e "\n=== 配置Ollama API ==="
OLLAMA_API="http://localhost:11434"
curl -X GET "${API_BASE}/api/tranpy/config-ollama-api/${OLLAMA_API}"

# 14. 配置Ollama模型
echo -e "\n=== 配置Ollama模型 ==="
MODEL_NAME="llama2"
curl -X GET "${API_BASE}/api/tranpy/config-ollama-model/${MODEL_NAME}"

# 15. 清除系统缓存（管理员功能）
echo -e "\n=== 清除系统缓存 ==="
curl -X POST "${API_BASE}/api/administrator/delete_all_cache"

# 完整工作流程示例
echo -e "\n=== 完整工作流程 ==="

# 步骤1: 验证邀请码
echo "步骤1: 验证邀请码"
INVITE_RESPONSE=$(curl -s -X GET "${API_BASE}/api/invitation/check/${INVITE_CODE}")
echo $INVITE_RESPONSE

# 步骤2: 检查系统状态
echo "步骤2: 检查系统状态"
STATUS_RESPONSE=$(curl -s -X GET "${API_BASE}/api/status")
echo $STATUS_RESPONSE

# 步骤3: 上传视频处理
echo "步骤3: 上传视频处理"
PROCESS_RESPONSE=$(curl -s -X POST \
  "${API_BASE}/api/process/video/${INVITE_CODE}" \
  -F "file=@input_video.mp4")
echo $PROCESS_RESPONSE

# 提取任务ID (需要jq工具)
# TASK_ID=$(echo $PROCESS_RESPONSE | jq -r '.task_id')

# 步骤4: 轮询任务状态
echo "步骤4: 查询任务状态"
# while true; do
#   TASK_STATUS=$(curl -s -X GET "${API_BASE}/api/task/${TASK_ID}")
#   STATUS=$(echo $TASK_STATUS | jq -r '.status')
#   
#   if [ "$STATUS" == "completed" ]; then
#     FILENAME=$(echo $TASK_STATUS | jq -r '.filename')
#     curl -X GET "${API_BASE}/api/download/video/${FILENAME}" -o "result_${FILENAME}"
#     echo "处理完成，文件已下载: result_${FILENAME}"
#     break
#   elif [ "$STATUS" == "failed" ]; then
#     echo "处理失败"
#     break
#   else
#     echo "处理中，状态: ${STATUS}"
#     sleep 10
#   fi
# done

echo "所有API调用示例完成"
```

## 注意事项

1. **邀请码管理**: 邀请码有时间限制，请及时验证剩余时间
2. **文件格式**: 支持视频格式`MP4`
3. **文件大小**: 建议单个文件不超过 2GB
4. **并发限制**: 同一邀请码可能有并发任务数量限制
5. **结果保存**: 处理结果有保存时限，请及时下载
6. **系统维护**: 定期检查系统状态，避免在维护期间提交任务

## 相关链接

- [[项目主页](https://github.com/MitaHill/tranvideo)](https://github.com/MitaHill/tranvideo)
- [[在线 API 文档](https://tranvideo.clash.ink/api-docs.html)](https://tranvideo.clash.ink/api-docs.html)
- [[问题反馈](https://github.com/MitaHill/tranvideo/issues)](https://github.com/MitaHill/tranvideo/issues)

---

*最后更新: 2025年7月*