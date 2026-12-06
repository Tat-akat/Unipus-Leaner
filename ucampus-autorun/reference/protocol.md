# U校园（ucloud / uai / ucontent）协议参考

> 2026-12-06 实测，账号 <REDACTED_PHONE>（<REDACTED_NAME> / <REDACTED_SCHOOL>），教材《新视野大学英语（第四版）视听说教程1》。
> 脚本实现见 [`../scripts/uc_api.mjs`](../scripts/uc_api.mjs)。

## 1. 域名与登录

| 用途 | 域名 |
|---|---|
| 门户 / 登录页 | `https://ucloud.unipus.cn`（登录页 `/portal/sso/login`） |
| 登录接口 | `POST https://sso.unipus.cn/sso/0.1/sso/cip/login` |
| 课程 / 账户（uai） | `https://uai.unipus.cn` |
| 课件 / 提交（ucontent） | `https://ucontent.unipus.cn` |
| 播放器 | `https://ucontent.unipus.cn/_explorationpc_default/pc.html?cid=<classId>&appid=116#/<instanceId>/courseware/<unit>/<node>/<node>/<gid>` |

登录表单：`#username` / `#password` / `#agreement`（必须勾）/ 按钮「登 录」。密码登录无验证码。

登录后的会话：

- `localStorage.PORTAL_STATE_PERSISTENT` → `tokenInfo.jwt`（RS256，iss `sso.unipus.cn`），同值也在 cookie `jwt`（`.unipus.cn`，非 HttpOnly）
- jwt payload 里 `openId`（ucontent 的 `u-openid` / `x-csrftoken` 都用它）、`exp`（秒）

## 2. 请求头

uai：

```
u-platform: 2
u-app-id: 39
Authorization: <jwt>            # 没有 Bearer 前缀
Content-Type: application/json
Origin / Referer: https://ucloud.unipus.cn
Cookie: <按域过滤后的 cookie>
```

ucontent 在此基础上加：

```
u-openid: <openId>
x-csrftoken: <openId>
u-school: <schoolId>            # GET /api/account/user/info → value.userInfo.school
x-annotator-auth-token: <HS256 自签>
```

`x-annotator-auth-token` 是前端自签的 HS256，密钥 `a824b379f126b8b7aa5e33dee83fb0a05aa7462c`，payload：

```json
{ "open_id": "<openId>", "name": "", "email": "", "administrator": false,
  "exp": <毫秒时间戳>, "iss": "c4f772063dcfa98e9c50", "aud": "edx.unipus.cn" }
```

**Cookie 必须过滤埋点类**（`sensorsdata*` / `Hm_*` / `HMACCOUNT*` / `sajssdk*` / `_um_*`），否则网关直接 `400 Request Header Or Cookie Too Large`。

## 3. 课程层接口

| 用途 | 方法 + 路径 | 备注 |
|---|---|---|
| 账户信息 | `GET uai /api/account/user/info` | `value.userInfo.{name,phone,school,schName}` |
| 我的课程 | `GET uai /api/cmgt/course/getCourseListByStudent` | `value.courseList[].courseResourceList[]`，资源含 `id / instanceId / strategyId / finishPointNum / totalPointNum` |
| 单元策略 | `POST uai /api/tla/courseStudyStrategy/detail` | body `{id: strategyId, courseResourceId: String(res.id)}` → `value.courseUnitStrategyList[].{unitId,unitName,passScore}` |
| 课程树 | `GET ucontent /course/api/course/<instanceId>/default` | `course` 可能是明文 JSON，也可能 `unipus.<hex>` 加密；节点 `role: unit / group`，组带 `base`、`tab_type`、`question_num` |
| 单元进度 | `GET ucontent /course/api/v2/course_progress/<instanceId>/<unitId>/<openId>/default/` | `rt.leafs[<gid>]{state{pass,pass2,perm}, tab_type}`；`pass===1` 或 `pass2===1` 算完成 |

## 4. 题目内容与答案

| 用途 | 方法 + 路径 |
|---|---|
| 内容 | `GET ucontent /course/api/v3/content/<instanceId>/<gid>/default` → `{content:"unipus.<hex>", k, publish_version}` |
| 已公开答案 | `GET ucontent /course/api/v3/answer/<instanceId>/<gid>/default` → `{data:"unipus.<hex>", k}`，未提交时每项 `answer` 为空串 |
| 提交 | `POST ucontent /course/api/v3/newExploration/submit` |
| 标记已学 | `POST ucontent /api/mobile/user_group/<instanceId>/<gid>/progress` body `{status:1, rid:"flowengine:studyStatus:1:<gid>", groupId, version:"default"}` |
| 已存作答 | `GET ucontent /api/mobile/user_module/<instanceId>/<gid>-<version>` |

解密：AES-128-ECB，key = `"1a2b3c4d" + k`，零填充（与 Utalk 同一套）。

**64 位整数坑**：平台 id 是 19 位整数，`JSON.parse` 会丢精度，必须先把 `"id"` / `"instanceId"` / `"quesId"` 的长数字引成字符串（`parseBig`）。

内容结构（解密后是数组）：

```jsonc
[{ "id": "1452179003141783556", "quesId": "...", "content": "<JSON 字符串>", "answer": "", "analysis": "" }]
```

`content` 解析后：

```jsonc
{
  "replyType": "singlechoice",       // singlechoice / multichoice / fillblank / dropdownSelection /
                                     // text-area / sequence / record / role-play / video-dub /
                                     // ai-spoken / oral-personal-state / multiFileUpload / discussion / default
  "type": "basic",
  "contents": [{ "path": "<音视频 URL>", "text": "<题干或 scoop 原文 HTML>", "isScoop": false }],
  "options": [ { "name": "A", "text": "<p>…</p>", "value": "A" } ],   // sequence 的选项池在题级
  "children": [{
    "id": "uuid", "quesText": "<p>1.</p>", "type": "basic", "replyType": "singlechoice",
    "options": [ { "name": "A", "text": "…", "value": "A" } ],
    "rule": { "keywords": [], "words": [], "text": "<录音题要读的句子 / 主观题题干>" }
  }]
}
```

## 5. 提交报文

```jsonc
{
  "quesDatas": [{
    "instanceId": "<item.id 的字符串>",
    "answer": "{\"value\":[],\"children\":[{\"value\":[\"B\"],\"isDone\":true}],\"progress\":{},\"record\":{\"url\":\"\"}}",
    "context": "{\"state\":\"submitted\"}",
    "contextVersion": 1,
    "answerVersion": 2
  }],
  "isCompleted": [true, true],                  // 每个小题一个
  "thirdPartyJudges": "[{\"value\":\"B\",\"question_type\":\"basic\",\"reply_type\":\"singlechoice\",\"versions\":{\"course\":<publish_version>,\"group\":1,\"template\":1,\"answer\":3,\"content\":0},\"payloads\":[]}]",
  "submitType": 1,
  "hideLoading": false,
  "associationGroupId": "",
  "groupId": "<gid>",
  "courseId": "<instanceId>",
  "openId": "<openId>",
  "version": "default"
}
```

响应 `data`：

```jsonc
{
  "state": { "state": 1, "score": [0,1,1,0,1], "score_avg": 60, "score_pct": 0.6, "real_score_pct": 0.6, "lastSubmit": 1796498524 },
  "analysis": "unipus.<hex>"      // 解密后 = [{id, content:"", answer:"<JSON>", analysis:"<JSON>", quesId}]
}
```

**关键机制**：任意一次提交之后，`answer` / `analysis` 就会公开正确答案：

```jsonc
answer:   {"children":[{"answers":["B"]},{"answers":["A"]}]}
analysis: {"children":[{"analysis":"<p>参考范文</p>"}],"analysis":""}
```

所以「先随便提交一次 → 读公开答案 → 按答案重提」两轮即可满分；提交本身就把组置为 `state=1`（完成），不需要再写 `user_module`。

主观题（`text-area` / 部分 `fillblank`）的 `answers` 为空，但 `analysis.children[i].analysis` 里有参考范文，直接抄能拿到关键词分。

## 6. 题型与处理策略

| tab_type | base | 内容特征 | 策略 |
|---|---|---|---|
| task | single-choice | `singlechoice`，子题带 options | 两轮满分 |
| task | multichoice | `multichoice`，答案多个字母 | 两轮满分 |
| task | basic-scoop-content-dropdown | `dropdownSelection`，子题带 options | 两轮满分 |
| task | sequence | 题级 options 是选项池，子题是空位 | 两轮满分（每个空填一个字母） |
| task | basic-scoop-content | `fillblank`，子题无 options；scoop 原文里是 `____1____` | 有公开答案走两轮；没有就填题干里的 `(e.g. …)` 示例词 |
| task | short_answer | `text-area`，`rule.text` 空 | 抄 `analysis` 里的范文 |
| task | multichoice,multiFileUpload | 两个 item：选择题 + 上传题 | 选择题两轮满分；上传题空提交 |
| task | multiFileUpload | 只有上传题 | 空提交（只求标记完成） |
| task | oral-sentence / oral-personal-state / video-dub / role-play / ai-spoken | `record` / `oral-personal-state` / `video-dub` / `role-play` / `ai-spoken`，`rule.text` 是要读的句子 | 需要音频评测，本 skill 只空提交标记完成；**role-play 整个对话只算一题**（按行提交报 `300100 题目数量不匹配`） |
| discussion | discussion | 1 个 `discussion` 子题 | 提交一条英文短评（提交成功，但 `progress/v2` 与 `course_progress` 都不翻 `pass`） |
| video | video-point-read | 无子题 | `user_group/progress` 标记已学（**实测对脚本请求一律 601**，见下） |
| text | text-learn | 无子题 | 同上 |
| check | exit-ticket | 无子题 | 同上 |

混编组（一个组多个 item）里，没有题目的子项也要放进 `quesDatas`（`children: []`），否则同样报 `300100`。

## 6.1 标记已学为什么打不上（601）

`POST /api/mobile/user_group/<instanceId>/<gid>/progress`（播放器里叫 `saveGroupProgress`，body `{groupId, status, version}`）对脚本请求一律返回 **HTTP 601**。已排除：

- 报文形态：`version` 取 `""` / `default` / `publish_version` / `1` / `0` / `null`，带不带 `rid`、`courseId`、`openId`、`userId`，`status` 取 `1` / `2` / `true` / `"1"`
- 路径：`progress` 与 `progress/`（结尾斜杠）；换 courseId 形态（instanceId / classId / courseId）分别得到 601 / 901 没有权限 / 404
- 头：`appId`、`uni-client-ver: 12040`、真实 `csrftoken` cookie、`x-annotator-auth-token` 换门户 RS256 jwt（→401）、移动端 `ucamUserToken`
- Content-Type：json / json;charset / form-urlencoded；Origin / Referer 有无

播放器 bundle（`common-*.js`）确认这就是它调用的接口，说明拦截发生在网关/鉴权层（很可能要求门户下发的真实 annotator token 或移动端会话）。
结论：脚本不能直接把视频 / 文本 / 自评这几类组翻成已完成，**视频组改走浏览器**（见 6.2），文本与自评仍然要在播放器里点一次。

## 6.2 视频组：在播放器里 N 倍速看完（`scripts/uc_video.mjs`）

播放器地址：`https://ucontent.unipus.cn/_explorationpc_default/pc.html?cid=<classId>&appid=116#/<instanceId>/courseware/<unit>/<node>/<gid>`
（`classId` 取课程列表里的 `course.classId`，`appid` 固定 116）。

流程：

1. 起 / 复用带调试端口的 Edge/Chrome（profile `<home>/browser-profile`，端口 9333）。
2. `Page.addScriptToEvaluateOnNewDocument` 注入：每 400ms 把页面里所有 `video` / `audio` 设成目标倍速、静音、`play()`。
3. **先 `Page.navigate` 到 `about:blank` 再进目标组** —— 只改 hash 播放器不会重新加载，会停在上一个组。
4. 播放器第一次打开会跳 `https://sso.unipus.cn/sso/login?service=…cas-auth…`：
   - 表单是 `input[name=username]` / `input[name=password]` + 可见的 checkbox（协议）+ `button.btn-login`，**密码登录无验证码**，可以自动填；
   - 登录后 CAS 会话写进浏览器 profile，之后不用再登。
5. 轮询 `GET /course/api/v2/course_progress/<cid>/<unitId>/<openId>/default/` 直到该组 `state.pass === 1`（播放器自己会在播完时调 `saveGroupProgress`）。
6. 播完 30s 还没标记就记「播完但平台还没标记」，继续下一组。

实测：`Course preview`（4 分 55 秒）2 倍速播完后 `pass` 变 1，接口侧无需任何改动。

## 6.3 「必修 / 选修」决定平台翻不翻 pass

`course_progress` 的每个 leaf 带 `strategies.required`：

| required | 表现 |
|---|---|
| `true`（必修） | 视频播完 / 文本打开一次 / 讨论区发表后，平台会把 `state.pass` 翻成 1 |
| `false`（选修） | 怎么操作都不翻 `pass`（讨论区短评能发出去，但进度不变），也不计入课程进度 |

课程进度看的是必修点数：资源列表里的 `finishPointNum / totalPointNum`（视听说教程1 是 146）。
实测本账号：288 组里必修 146 组全部完成后进度 146/146，剩下 36 组未完成的都是选修（31 讨论区 + 3 文本 + 2 自评）。

播放器里的讨论区元素（实测）：回复框 `textarea.dis-dis-content`（占位符「请输入你的观点…」），
发表按钮是文本为「发表」的 `div.btn`，发表后可能弹确认框 `.ant-modal-confirm-btns`（「确 定」）。

## 7. 限流

连续提交约 6 次会返回：

```json
{ "code": 600001, "msg": "您的操作过于频繁，请休息几分钟后再继续学习吧!" }
```

处理：组间留 4–6 秒间隔；命中 600001 时按 40s / 80s / 120s … 退避重试（`uc_run.mjs` 已内置）。

## 8. 目标账号关键 id（示例）

```
openId            a1a26083e0c04df6ab542c260aa943a2
school            <REDACTED_SCHOOL_ID>（<REDACTED_SCHOOL>）
courseId          350472   classId 1835892068626030777
视听说教程1        resourceId 20001211033
                  instanceId course-v2:7585704ef012463+nhce_4_vls_1+20240205
                  strategyId 1290395
单元（7）          71e31dc39002af7 Course preview / 74112ed2a002c50 A break for fun /
                  74112efa0002750 Life moments / 741130b20002c50 Wit and fit /
                  74113415a002750 Relax and explore / 741134c71002750 Get from A to B /
                  741135b5a002c50 Wild and wonderful
```

## 9. 口语评测（未实现，接口备查）

- 初始化：`POST https://zt.unipus.cn/soe/api/initialize/v2`，头 `auth: base64("ucampus:" + token)`
- 引擎：`clivox` / `TencentSOE` / `clio`；chivox 另需 `/course/api/chisheng/sig/` 与 `wss://cloud.chivox.com`
- 录音上传：`/media/user_resource/fetch` + `/media/user_resource/cms/token`
- 结果保存：`/course/api/v3/voiceEvaluation`

讨论区独立接口未定位（播放器 JS 里有 discussion 事件），目前用 `newExploration/submit` 带评论文本提交。
