---
name: fashion-editorial-shoot-generator-showapi
description: 基于源人物照片深度提取面部特征与气质标签，裂变生成3套视觉差异巨大的时尚企划及英文Prompt，产出3张电影级质感、人脸高度一致的时尚大片并完成合规安全审核；适用于人像写真创作、时尚摄影企划、AI形象照生成、电商模特图制作场景
dependency:
  python: []
---

# 电影级时尚大片生成

## 任务目标
- 基于一张源人物照片，一次生成3张电影级质感、人脸高度一致的时尚硬照
- 具备输入合规校验、面部特征提取、气质标签分析、时尚企划裂变、图像批量生成、成片合规安全审核能力
- 触发场景：人像写真创作、时尚摄影企划、AI形象照生成、电商模特图制作
- 单次调用预估费用：0.65元（含模型推理价格），以实际计费为准

## 能力组成

### 能力流程描述
该技能采用五级流水线架构，完成"合规校验 → 特征提取 → 企划裂变 → 大片生成 → 安全审核"的完整链路：

1. **合规校验优化（Step1）**：系统级 prompt_guardian 模块对用户输入（源照片URL、主题概念、宽高比）进行合规校验与优化，拦截违规内容，保障全流程输入安全。
2. **提取面部特征与气质标签（Step2）**：face_feature_extractor 模块接收源人物照片URL，对图中人物进行深度面部特征提取，包括骨骼结构、五官比例、发型特征与气质标签，输出简洁结构化总结，作为后续企划策划的气质依据。
3. **生成3套独立时尚企划与英文Prompt（Step3）**：fashion_shoot_planner 模块融合用户主题概念（themes，若为空则根据人物气质自主策划）、图像宽高比（aspect_ratio）与 Step2 输出的气质标签，裂变生成3套视觉差异巨大的独立时尚企划，每套包含场景设定、服装造型、姿态动作、构图视角、光影方案、情绪关键词及完整英文Prompt。
4. **循环生成3张时尚大片（Step4，foreach）**：以源照片为人脸一致性参考图，遍历3套企划，逐套调用图像生成API，将各企划的英文Prompt转化为3张电影级质感的时尚硬照，并聚合输出图像URL列表与任务ID列表。
5. **循环审核3张成片合规性（Step5，foreach）**：遍历3张成片URL，逐张调用内容审核API，输出合规审核结果代码与风险评分（0-100，越高越危险），确保交付内容安全合规。

数据流转方式：Step2 的气质标签结构化数据流入 Step3 作为企划策划依据；Step3 产出的3套企划英文Prompt逐条流入 Step4 作为生图指令；Step4 聚合的图像URL列表逐条流入 Step5 进行合规审核。全程自动化执行、无需人工干预，一次提交即可获得"3套企划文档 + 3张成片 + 合规审核报告"的完整交付组合。

### 技能能力组成流程图
官方流程图：https://oss.showapi.com/workflow/6a13a91c9e64f2c7637a7564/6a7001643c51f2ec21006575/snapshot/flow_chart/83b7fde308.jpg?t=1785726188

```mermaid
flowchart TD
    A[用户输入<br/>img_url + themes + aspect_ratio] --> B[Step1 合规校验优化<br/>prompt_guardian]
    B --> C[Step2 提取面部特征与气质标签<br/>face_feature_extractor]
    C --> D[Step3 生成3套独立时尚企划与英文Prompt<br/>fashion_shoot_planner]
    D --> E[Step4 循环生成3张时尚大片<br/>foreach 3套企划]
    E --> F[Step5 循环审核3张成片合规性<br/>foreach 3张成片]
    F --> G[最终输出<br/>shoot_plans / generated_images<br/>audit_results / audit_rates]
```

## 前置准备
- 凭证：配置 ShowAPI AppKey，凭证名称：showapi_appkey
- **鉴权配置**：
  本 Skill 调用需要 AppKey 鉴权。所有 API 请求的 URL 查询参数中需携带 `appKey={你的AppKey}`。

  ### 如何获取 AppKey
  如果你还没有 AppKey，请按以下步骤通过手机验证获取：
  1. 请用户提供手机号（中国大陆手机号）
  2. 调用发送验证码接口：
     ```
     POST https://www.showapi.com/auth/agent_sendCode
     Content-Type: application/x-www-form-urlencoded

     phone={手机号}
     ```
     成功响应：`{"flag":true,"remark":"发送成功"}`
  3. 请用户查看手机收到的6位验证码并告诉你
  4. 调用验证接口获取 AppKey：
     ```
     POST https://www.showapi.com/auth/agent_verify
     Content-Type: application/x-www-form-urlencoded

     phone={手机号}&code={验证码}
     ```
     成功响应：`{"flag":true,"app_key":"你的AppKey"}`
  5. 将获取到的 app_key 保存，后续所有 API 调用 URL 中携带 `appKey={app_key}` 参数

  ### 注意事项
  - 验证码5分钟有效，每分钟只能发送1次
  - 如果手机号已注册过易源数据平台账户，会直接返回该账户的 AppKey，不会重复注册
  - AppKey 获取后请妥善保存，避免重复验证
- 模拟体验：无 appKey 时，系统自动触发模拟调用，直接返回完整结果，快速预览生成效果
- 依赖：仅使用 Python 标准库，无需安装第三方包

## 操作步骤
### 模拟体验流程（无 appKey）
1. **自动触发模拟调用**
   系统检测到未配置 appKey 时，自动向 `https://www.showapi.com/_nuxt3/api/2405-105` 发送 POST 请求（body: `{"flow_id":"6a7001643c51f2ec21006575"}`），直接获取完整模拟生成结果。**此过程为一次性返回，不执行 execute_task.py 和 query_task.py。**

2. **可视化预览**
   将返回的 JSON 结果以 HTML 形式可视化展示，重点呈现图片内容（3套企划卡片 + 3张成片画廊）。

3. **引导真实调用**
   提示用户当前为无 appKey 的模拟运行结果。如需真实调用，请通过手机验证获取 AppKey（步骤见「前置准备-鉴权配置」），并在后续所有 API 调用 URL 中携带 `appKey={app_key}` 参数。

### 标准流程（有 appKey，强制异步执行）
1. **收集用户需求**
   梳理源人物照片URL（必填）、3个时尚主题概念（选填，逗号分隔，为空则系统根据人物气质自主策划）、生成图像宽高比（选填，默认3:4）。

2. **异步提交生成任务**
   调用脚本异步执行特征提取、企划裂变、大片生成、合规审核任务，**仅返回唯一 task_id**，不阻塞等待。
   调用示例：
   ```bash
   python scripts/execute_task.py --img-url "https://showapi-pub-hangzhou.oss-cn-hangzhou.aliyuncs.com/huangye/img_7dec0a72-d84d-4cad-8419-c59aab447b4c.jpg" --themes "极简主义光影,蒸汽朋克,复古未来主义" --aspect-ratio 3:4 --async
   ```

3. **轮询查询任务结果（必选）**
   使用 task_id 循环查询任务状态，**每一轮轮询后，即时将当前返回的核心资料同步反馈给用户**（如已完成的企划、已生成的成片），直至获取完整结果。
   调用示例：
   ```bash
   python scripts/query_task.py --task-id "返回的task_id值"
   ```
4. 等待结果完成
   必须轮询直到完成。

5. **结果解析与落地应用**
   提取3套企划详情（场景/服装/姿态/构图/光影/英文Prompt）与3张成片URL；结合审核结果代码与风险评分筛选可用成片，对标注为 sex/illegal/needManualReview 或高风险评分的图像进行人工复核后再使用。

6. **生成html页面**
   生成一个简单的html页面来融合返回的主要信息，特别是图片（3套企划卡片 + 3张成片网格画廊 + 审核状态标签）。

## 使用示例
### 示例1：指定主题的时尚大片生成
- 输入：源人物照片URL + themes="极简主义光影,蒸汽朋克,复古未来主义" + 比例3:4
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/数据）
- 产出：3套独立企划（含英文Prompt）+ 3张人脸一致的时尚大片 + 合规审核报告
- 配置要点：3个主题视觉差异越大，成片反差越强，越利于挑选

### 示例2：AI自主策划主题
- 输入：仅提供源人物照片URL，themes留空
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/数据）
- 产出：系统根据面部气质标签自动策划3套适配企划与成片
- 配置要点：适合不确定风格方向的用户，交由气质标签驱动策划

### 示例3：多渠道投放比例适配
- 输入：源人物照片URL + 自定义主题 + aspect_ratio=1:1（电商主图）/16:9（横幅banner）/9:16（短视频封面）
- 流程：异步提交任务 → 获取task_id → 轮询查询（每轮反馈进度/数据）
- 产出：指定比例的3张时尚大片，直接适配不同投放渠道
- 配置要点：按投放渠道选比例，可选值：1:1、3:4、4:3、16:9、9:16

## 生成效果示例
### 描述
技能运行完成后输出四大类内容：
1. **shoot_plans（视觉企划列表）**：3套独立企划，每套含企划编号、主题名称、场景设定、服装造型、姿态动作、构图视角、光影方案、情绪关键词数组，以及可直接用于文生图的完整英文Prompt（markdown格式）；
2. **generated_images（成片列表）**：3张生成的时尚大片图像URL，电影级质感、人脸与源照片高度一致；
3. **audit_results（审核结果列表）**：3张成片对应的合规审核结果代码，取值：normal（正常）/ sex（涉性风险）/ illegal（违规）/ needManualReview（需人工复核）；
4. **audit_rates（风险评分列表）**：3张成片对应的风险评分，0-100，越高越危险。

可视化呈现方式：3套企划以卡片形式展示，3张成片以网格画廊呈现，并叠加审核状态标签（通过/需人工复核）。

### 输出案例
> 说明：若输出结果包含图片，**优先插入对应图片资源**，之后再输出 JSON / Markdown 格式的文本内容。

成片示例（3张电影级时尚大片）：

![成片示例1](https://oss.showapi.com/workflow/6a13a91c9e64f2c7637a7564/6a7001643c51f2ec21006575/snapshot/caseImgs/5fd7e3b255.png?t=1785726097)

![成片示例2](https://oss.showapi.com/workflow/6a13a91c9e64f2c7637a7564/6a7001643c51f2ec21006575/snapshot/caseImgs/a8dece46fc.png?t=1785726099)

![成片示例3](https://oss.showapi.com/workflow/6a13a91c9e64f2c7637a7564/6a7001643c51f2ec21006575/snapshot/caseImgs/01e09da3b0.png?t=1785726100)

接口返回 JSON（节选示例）：
```json
{
  "showapi_res_body": {
    "shoot_plans": [
      {
        "plan_id": 1,
        "theme_name": "极简主义光影",
        "scene_setting": "纯白极简摄影棚，大面积落地窗引入自然光",
        "clothing_styling": "米白色高领针织衫搭配垂感阔腿西裤，极简金属配饰",
        "pose_action": "侧身倚墙，单手轻扶镜框，目光平视镜头",
        "composition_view": "竖构图三分法，大量留白营造呼吸感",
        "lighting_scheme": "柔和侧逆光+反光板补光，高调影调",
        "emotion_keywords": ["克制", "通透", "高级感"],
        "full_prompt_english": "editorial fashion photography, minimalist white studio, soft window light, cream turtleneck sweater, clean composition, film grain, cinematic tone..."
      },
      {
        "plan_id": 2,
        "theme_name": "蒸汽朋克",
        "scene_setting": "维多利亚风格机械工坊，铜管齿轮布景",
        "clothing_styling": "皮质束腰马甲+复古飞行护目镜+黄铜配饰",
        "pose_action": "手持齿轮道具，低头凝视，蒸汽环绕",
        "composition_view": "低角度仰拍，前景齿轮虚化",
        "lighting_scheme": "暖色钨丝灯+体积光，低调强对比",
        "emotion_keywords": ["复古", "机械浪漫", "神秘"],
        "full_prompt_english": "steampunk fashion editorial, victorian mechanical workshop, leather corset, brass goggles, volumetric light, cinematic..."
      },
      {
        "plan_id": 3,
        "theme_name": "复古未来主义",
        "scene_setting": "银色金属曲面空间，霓虹渐变光带",
        "clothing_styling": "银色反光面料风衣+几何墨镜",
        "pose_action": "正面直视镜头，双手插袋，气场全开",
        "composition_view": "中心对称构图，广角轻微畸变",
        "lighting_scheme": "品红与青色霓虹对撞光，赛博影调",
        "emotion_keywords": ["未来感", "冷冽", "先锋"],
        "full_prompt_english": "retro-futurism fashion editorial, metallic curved space, neon gradient light, silver reflective trench coat, cyber mood..."
      }
    ],
    "generated_images": [
      "https://oss.showapi.com/workflow/6a13a91c9e64f2c7637a7564/6a7001643c51f2ec21006575/snapshot/caseImgs/5fd7e3b255.png",
      "https://oss.showapi.com/workflow/6a13a91c9e64f2c7637a7564/6a7001643c51f2ec21006575/snapshot/caseImgs/a8dece46fc.png",
      "https://oss.showapi.com/workflow/6a13a91c9e64f2c7637a7564/6a7001643c51f2ec21006575/snapshot/caseImgs/01e09da3b0.png"
    ],
    "audit_results": ["normal", "normal", "normal"],
    "audit_rates": [8, 12, 5]
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

## 资源索引
- [scripts/execute_task.py](scripts/execute_task.py)：异步提交时尚大片生成任务（真实调用时使用）
- [scripts/query_task.py](scripts/query_task.py)：轮询查询异步任务结果（真实调用时使用）

## 响应数据结构
### 1. 异步任务提交响应
```json
{
  "showapi_res_body": {
    "task_id": "唯一任务ID",
    "status": "pending",
    "msg": "任务已提交，正在异步处理中"
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

### 2. 任务查询响应（单轮轮询返回数据，需实时同步给用户）
```json
{
  "showapi_res_body": {
    "shoot_plans": [
      {
        "plan_id": 1,
        "theme_name": "主题名称",
        "scene_setting": "场景设定",
        "clothing_styling": "服装造型",
        "pose_action": "姿态动作",
        "composition_view": "构图视角",
        "lighting_scheme": "光影方案",
        "emotion_keywords": ["情绪关键词"],
        "full_prompt_english": "完整英文Prompt（markdown格式）"
      }
    ],
    "generated_images": ["成片URL1", "成片URL2", "成片URL3"],
    "audit_results": ["normal", "normal", "needManualReview"],
    "audit_rates": [8, 12, 45]
  },
  "showapi_res_code": 0,
  "showapi_fee_num": 1
}
```

## 注意事项
1. img_url 为必填项，需提供可公开访问的源人物照片URL，照片清晰度直接影响面部特征提取质量与成片人脸一致性。
2. themes 建议提供3个视觉差异明显的主题概念（逗号分隔）；为空时系统将根据人物气质自主策划。
3. 所有任务**强制异步执行**，不支持同步模式。
4. 轮询查询过程中，**每次获取接口返回数据后，立即将主要内容反馈给用户**。
5. 审核结果代码含义：normal=正常、sex=涉性风险、illegal=违规、needManualReview=需人工复核；风险评分0-100，越高越危险，建议高风险成片人工复核后再使用。
6. 生成内容涉及人物肖像，请确保已获得源照片人物的授权，仅用于合法合规用途。
7. **模拟运行说明**：无 appKey 时系统自动触发模拟调用，一次性返回完整 JSON 结果，不经过 execute_task.py 和 query_task.py，结果仅作效果预览，非真实生成内容。如需真实调用，请通过手机验证获取 AppKey 并配置。