# 规则文件字段与站点单独配置

本文对应当前 Pocket Evo 规则格式 `schemaVersion: 1`、引擎 `engine: 1`。全量文件为 `global.json`，当前已实现 `nexusphp`、`gazelle`、`unit3d` 与 `btitracker`。独立客户端（例如 M-Team、朱雀、BeyondHD、YzYY）不使用此规则文件，客户端能力随 App 更新；浏览器插件负责识别和导出，不执行规则包。

核对基线：完整规则包 `code: 67`。包内通用架构版本分别为 nexusphp 18、unit3d 2、btitracker 2、gazelle 1，含 89 份站点补充。支持列表与规则补充数量不同：部分站直接使用通用规则，独立客户端也不在 `sites` 中。

## 1. 全量文件

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| schemaVersion | 整数 | 必填，当前必须为 1；规则文件结构版本 |
| type | 字符串 | 必填，固定 global |
| id | 字符串 | 必填，固定 pocket-evo.web-rules |
| code | 整数 | 必填，整个文件的内容版本，范围 1–2147483647 |
| publishedAt | 整数 | 必填，Unix 秒时间戳，范围 0–253402300799；仅用于显示 |
| compatibility | 对象 | 必填，引擎兼容性，见下表 |
| architectures | 对象 | 必填，按架构 ID 分组的通用规则；当前支持 nexusphp、unit3d、btitracker、gazelle |
| sites | 数组 | 必填，站点补充规则，可为空；每个元素是第 3 节的完整站点文件结构 |

不允许增加 name、description、备注等未定义字段；JSON 不支持注释。不要把 Cookie、Passkey、API Key、账号或个人信息写入规则。

### compatibility

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| engine | 整数 | 必填，当前为 1，执行语义版本 |
| features | 字符串数组 | 必填，使用的额外能力；不需要时填写 [] |

当前支持的能力标识：

| 标识 | 用途 |
| --- | --- |
| semantic-table.v1 | 按表头、排序链接或单元格识别表格列 |
| label-value.v1 | 标签与值配对读取 |
| promotion-time.v1 | 优惠剩余时长 |
| resource-age.v1 | 资源存活时间 |
| following-content.v1 | 读取元素后同一行的内容 |
| leading-text.v1 | 读取首个换行前的内容 |
| promotion-end.v1 | 优惠结束时间 promotionEndsAt |
| tag-filter.v1 | 请求绑定 ID 和标签筛选映射 |
| tag-parameter.v1 | 不同标签使用不同参数名 |
| tag-key-suffix.v1 | 标签 ID 拼在参数名后面 |
| tag-search-token.v1 | 标签作为搜索词标记 |
| profile-page.v1 | 额外个人资料页 |
| map-merge.v1 | 对象浅合并补丁 |
| native-filter-controls.v1 | 从规则指定的原生控件识别标签请求参数与真实 ID |
| attribute-pagination.v1 | 从分页按钮属性读取页码，不执行 JavaScript |
| array-tag-parameter.v1 | 标签参数映射支持 resolutionIds[] 等数组键 |
| resource-link-identity.v1 | 资源详情和下载链接必须匹配当前资源 ID |
| hr-days.v1 | H&R 天数标签，例如 H&R 3DAY |
| scoped-element-position.v1 | 元素位置选择器，按元素而非空白文本节点计数 |
| formatted-date.v1 | 按声明格式严格解析日期 |
| grouped-resources.v1 | group / edition / variant 分组及封面宽高比 |
| adjacent-row.v1 | nextSibling 邻接行读取 |
| embedded-records.v1 | 从 HTML 内已有 JSON 投影资源，不执行脚本 |
| deferred-group-rows.v1 | 大型分组 HTML 延迟读取版本行 |
| omit-first-page.v1 | 首页省略页码参数 |
| comma-list.v1 | commaList 逗号拆分 |
| text-list.v1 | spaceList 空白拆分 |
| json-string.v1 | jsonString 解码 JSON 字符串 |
| multi-tag-comma.v1 | comma 多标签编码与 tagMode 匹配方式 |
| multi-tag-parameter.v1 | parameters 多标签独立请求参数 |

能力标识不代表可执行任意代码。站点新增能力应在自身 compatibility 中声明；编译时与通用规则能力合并。未知能力会被拒绝。能力表描述 App 已实现的能力，不表示每份规则必须全部声明；每个 compatibility 的 features 最多 16 项，站点编译时再合并通用与补充能力。新引擎能力需要同步升级 App，不能靠改 JSON 声明获得；更新失败保留原规则。

## 2. 通用架构规则

每个 `architectures.<架构 ID>` 对象包含且只包含：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| code | 整数 | 此架构通用规则的版本，独立于全局 code |
| publishedAt | 整数 | 此架构规则发布时间，Unix 秒 |
| compatibility | 对象 | engine 与 features，格式同上 |
| pages | 对象 | 页面请求与解析定义，详见第 5 节 |

全局 code 用于整包更新，架构 code 用于判断站点补充依赖，站点 code 用于同一站点的新旧选择，不能互相替代。

## 3. 单独站点文件

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| schemaVersion | 整数 | 必填，当前 1 |
| type | 字符串 | 必填，固定 site |
| id | 字符串 | 必填，稳定站点 ID；1–128 字符，首字符为小写字母或数字，后续允许小写字母、数字、下划线、点、连字符 |
| code | 整数 | 必填，该站点内容版本；同 ID 比较，范围同全局 |
| publishedAt | 整数 | 必填，该站点规则发布时间，Unix 秒 |
| architecture | 字符串 | 必填，nexusphp、unit3d、btitracker 或 gazelle |
| domains | 字符串数组 | 必填，1–32 个域名；不写协议、路径、端口或通配符；精确匹配，www 不自动等同根域名 |
| compatibility | 对象 | 必填，engine 与 features |
| base | 对象 | 必填，对应通用架构规则的版本要求 |
| base.minCode | 整数 | 必填，可兼容的最低架构 code，至少 1 |
| base.maxCode | 整数 | 可选；省略表示不限制最高架构 code。填写时不得小于 minCode，且不超过 2147483647；不能填 null |
| patches | 数组 | 必填，完整补丁集合，可为空，最多 256 项 |

**minCode 必填，maxCode 可省略。** 它们比较的是架构 code，不是全局 code 或 App 版本。省略上限仍会校验结构、引擎能力和补丁编译，不代表任意未来结构都兼容；如已知不兼容边界，可显式填写上限。此格式需使用已支持可选上限的新版 App，旧版可能拒绝导入。

domains 会规范化小写及国际化域名、去重；不同站点 ID 不能声明冲突域名。域名列表不授权跨域发送凭据。

### 补丁字段与操作

| 字段 | 含义 |
| --- | --- |
| op | replace、remove、prepend、merge、add 之一 |
| path | 从 /pages/ 开始的路径，最多 2048 字符；列表通过元素 id 定位，不使用数字下标 |
| value | 除 remove 外必填，类型按目标位置决定；remove 不允许带 value |

| op | 行为与限制 |
| --- | --- |
| replace | 整体替换已存在目标；数组和对象也整体替换 |
| remove | 删除已存在目标；不能删除编译后仍必需的内容 |
| prepend | 向已存在数组头部插入 value 数组；优先候选可用此操作 |
| merge | 对已存在对象做浅合并，同名键覆盖；不是递归合并；需要 map-merge.v1 |
| add | 当前只允许新增不存在的 /pages/profile；需要 profile-page.v1 |

例如 `/pages/list/request/query/resource-tag/map` 使用查询绑定的 id `resource-tag`，而不是 query/6/map。路径中键名的 `/` 写成 `~1`，`~` 写成 `~0`。
补丁按顺序应用，最后对整个结果重新编译校验；不是通用 JSON Patch，不支持任意路径或脚本。

## 4. 单独配置一个站点

1. 在 global.json 的 sites 中找到该站，将**整个站点对象**复制为一个独立 `.json` 文件。若没有该站，可按下面模板新建。
2. 已存在的站点保留 id；新站使用独立 ID。domains 必须包含当前使用的域名。域名已属于其他 ID 时不能冒用新 ID 绕过冲突。
3. 修改 patches，保留该站其他仍需要的补丁；新版是完整补充集合，不会与旧补充逐条叠加。
4. 递增该站 code、更新 publishedAt，填写经过验证的通用架构 code 范围。同 ID 同 code 不允许改内容。
5. 在 App「站点适配诊断 → 导入站点规则」导入，执行诊断并确认真实列表与筛选。全局文件则从「设置 → 站点规则」导入。

### 完整示例：覆盖真实标签 ID

以下为虚构的 example.org 示例，针对当前 NP 架构 code 18 编写；域名、标签 ID 必须替换为目标站的真实数据。

```json
{
  "schemaVersion": 1,
  "type": "site",
  "id": "example",
  "code": 1,
  "publishedAt": 1792028576,
  "architecture": "nexusphp",
  "domains": ["example.org", "www.example.org"],
  "compatibility": {
    "engine": 1,
    "features": ["tag-filter.v1"]
  },
  "base": {"minCode": 18},
  "patches": [
    {
      "op": "replace",
      "path": "/pages/list/request/query/resource-tag/map",
      "value": {"dolby": 9, "chinese-subtitles": 6}
    }
  ]
}
```

replace 只保留列出的映射，避免误继承该站并不存在的通用 ID。若只是补充且确认其他默认映射仍正确，可改用 merge，并在 features 加入 map-merge.v1。不支持远端标签筛选时可以 replace 为 `{}`；卡片标签解析不受此映射控制。

App 也会从真实页面的筛选链接/表单发现并修正映射；不要用标签文字、显示顺序或其他站的 ID 猜测本站 ID。标签筛选走真实站点请求，不做本地标签过滤。普通编码为单选；仅已声明并验证的 comma / parameters 编码支持多标签，不能把任意站点强行改为多选。

### 更换读取方式

保留已有解析器/字段/候选 id，用 replace 修改它们的 read 或 candidates；增加优先读取方式可 prepend 到候选数组。
例如当前通用规则的账户解析器 id 为 panel，资源解析器 id 应直接查看 global.json。选择器应限定当前资源或用户信息区域，避免匹配页面导航、其他用户或大小列的 GB。

### 生效顺序

当前通用架构规则，加上至多一份匹配、兼容的站点补充。全局内补充与单独导入补充按同一 id 的 code 选择最高兼容版本，不叠加。导入站点文件不修改全局文件。
先选版本再判断该版本是否含当前域名；不能因新版删除域名而回退旧版补回。没有可用补充时走通用规则。删除单独导入文件后，重新依据全局规则选择。

## 5. pages：请求、状态、解析与分页

pages 必须有 account 和 list；可增加 profile。

| 页面 | 用途 |
| --- | --- |
| account | 账户数据 |
| list | 资源列表 |
| profile | 额外账户资料页，目标来自 accountUrl，需 profile-page.v1 |

每个页面允许以下字段：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| request | 对象 | 必填，页面请求定义 |
| states | 对象 | 可选，页面状态检测 |
| parsers | 数组 | 必填，1–6 个解析器 |
| pagination | 数组 | list 必填且非空，列表分页提取方式 |
| tagDiscovery | 数组 | 仅 list，原生筛选控件发现，需 native-filter-controls.v1 |
| recordIdentity | 对象 | 仅 list，资源链接 ID 校验，需 resource-link-identity.v1 |
| embeddedRecords | 对象 | 仅 list，内嵌 JSON 资源投影，需 embedded-records.v1 |
| deferredRows | 对象 | 仅 list，分组大响应处理，需 deferred-group-rows.v1 |

### request

| 字段 | 含义 |
| --- | --- |
| target | account/list 通常为 {"from":"entry"}，使用已配置入口；account 也可为不含查询参数的安全站内路径；profile 为 {"from":"accountUrl"} |
| query | 可选，请求参数绑定数组 |

query 每项允许：

| 字段 | 含义 |
| --- | --- |
| id | 可选，稳定绑定 ID，用于补丁定位；同一 query 中唯一，使用时声明 tag-filter.v1 |
| param | 必填，参数名；不允许 Cookie、Token、Passkey、authkey、password 等凭据参数 |
| input | 与 literal 二选一：query、page、pageSize、category、sort、direction、tag、promotion、tagMode |
| literal | 固定字符串、数值或布尔值；不能同时使用 map、encoding、offset |
| map | 可选，输入语义到本站值的映射；最多 128 项；未匹配的输入不发送 |
| encoding | 可选，见下表；默认 scalar |
| offset | 可选，仅用于 page，取 -1、0、1；应用页码从 1 开始，NP 通常 -1 |
| omitFirstPage | 可选，仅 page 可设 true，第一页移除该参数；需 omit-first-page.v1 |

input：query 为搜索词，pageSize 为加载数量，sort 为 publishedAt/sizeBytes/seeders/leechers/completed，direction 为 asc/desc。category 当前保留入口的固定分类，不根据此绑定另加分类；promotion 在入口已有固定优惠参数时不覆盖。tag 只允许一条绑定，值必须来自真实站点映射。tagMode 需要 multi-tag-comma.v1，值为 all/any，可用 map 转换为站点参数；未选标签时不发送。

| encoding | 含义 |
| --- | --- |
| scalar | 普通参数，如 tag_id=9 |
| repeat | 兼容的同名参数编码；当前单标签请求只发一个值，不代表支持多选 |
| brackets | 参数名加 []，如 tags[]=9 |
| keySuffix | 参数名加 ID、值为 1，如 tag9=1；需 tag-key-suffix.v1 |
| searchToken | 将 +标记 合并到搜索词；同 param 必须有 query 绑定，需 tag-search-token.v1 |
| parameter | map 值形如 HDR=1，不同标签映射到不同参数，单选；需 tag-parameter.v1 |
| parameters | 每个已选标签分别生成原生参数；需 tag-parameter.v1 和 multi-tag-parameter.v1；冲突参数组合不发送 |
| comma | 映射值以逗号加空格拼接，供支持此格式的站点多选；需 multi-tag-comma.v1 |

标签映射 key 为 App 语义标识，不是显示文字。下面是常见示例，不是完整枚举：
`hot`、`pinned`、`official-release`、`original`、`premiere`、`mandarin`、`chinese-subtitles`、`bilingual-subtitles`、`cantonese`、`diy`、`dolby`、`hdr`、`4k`、`8k`、`hit-and-run`、`no-repost`、`ongoing`、`completed`、`episodic`、`disc`、`chinese-localized`、`short-drama`、`lossless`、`resident`、`pure-version`。

格式合法但当前 App 不认识的筛选 ID 可以保存在规则里，不会生成可选项或错误请求；ID 格式为 `[a-z0-9][a-z0-9-]{0,127}`，不能使用优惠标签 ID 冒充普通筛选。

优惠使用 promotion 独立绑定；当前 NP 通用值为 normal、free、double-upload、double-free、half-download、double-half、thirty-percent，实际参数值按站点确认。

### states

允许 authRequired（登录）、challengeRequired（验证）、permissionDenied（权限）、unavailable（不可用）、empty（空结果）。每个状态为 1–8 个条件，条件字段为 css（必填选择器）、text（可选正则）。状态判断受现有解析器优先级控制，不应使用过宽的文字条件掩盖登录失败。HTTP 错误、登录重定向及维护页面还有 App 公共检测链路，不能用 empty 条件把这些错误变成空列表。

### parsers / layout

| 字段 | 含义 |
| --- | --- |
| id | 必填，同页面唯一的解析器 ID |
| scope | account/profile 必填，账户信息块的 CSS 选择器 |
| layout | list 必填，列表布局 |
| fields | 必填，字段名到读取定义的对象；普通列表与 group/variant 必须有 resourceId、title，edition 只要求 title |
| role | list 可选 group / edition / variant，需 grouped-resources.v1 |
| excludeIf | list 可选，排除明确非资源条目的 CSS 选择器，需 grouped-resources.v1 |

layout.kind 可为 elements 或 table：

| 字段 | 含义 |
| --- | --- |
| kind | elements 为元素列表，table 为语义表格 |
| items | elements 必填，每项资源选择器 |
| root | table 必填，表格选择器 |
| rows | table 必填，行选择器 |
| columns | table 的语义列定义对象，key 自定并由 read.column 引用 |

每个 columns 项支持 headers（表头文字数组）、sortValues（排序值数组）、headerCss（表头图标等选择器）、cellCss（行内单元格选择器）。优先用唯一 cellCss，否则用唯一表头匹配位置；不使用固定数字列下标。表头排序链接支持 sort/order/order_by/sortField 参数。

### fields、candidates 与 read

字段定义只允许 candidates（必填，1–8 项）、strategy（可选，只有 tags 可用 collect）。默认依次选择首个有效候选；collect 汇总候选并去重。
每个候选含 id（必填，同字段唯一）、read（必填）、then（可选，最多 8 个转换）。

| read 字段 | 含义 |
| --- | --- |
| css | CSS 选择器；与 column、label 三选一 |
| column | layout.columns 中的语义列名 |
| label | 标签文本数组，1–32 项，用于标签值读取，必须同时有 within |
| within | 标签查找区域 CSS 选择器 |
| mode | css 读取方式，见下表 |
| attribute | attribute/attributes 模式必填，如 href、src、title |
| scope | 通常省略表示当前资源/账户块；可显式写 row；page 仅允许账户字段使用；nextSibling 读取紧邻兄弟元素，需 adjacent-row.v1；禁止 group |
| exclude | 可选，读取文本时剔除的子元素选择器数组 |

| mode | 输出 |
| --- | --- |
| text | 单个文本；匹配不同值时视为歧义，不随意取第一项 |
| texts | 文本数组 |
| attribute | 单个属性值 |
| attributes | 属性值数组 |
| exists | 是否存在，布尔值 |
| followingText | 元素后紧邻的连续文本节点 |
| followingContent | 同父元素内、下一个 br 前的后续内容，可排除装饰元素 |
| leadingText | 元素内首个 br 前的内容，需 leading-text.v1 |

### then：转换

转换按数组顺序执行；值缺失则停止当前候选。不支持 JavaScript、网络请求或任意表达式。

| 字符串操作 | 含义 |
| --- | --- |
| trim | 去除两端空白 |
| htmlText | HTML 片段转文本 |
| durationSeconds | 时长转整数秒 |
| integer | 转整数 |
| decimal | 转小数 |
| bytes | 带单位容量转字节整数 |
| ratio | 分享率转数值 |
| url | 相对地址解析为 URL |
| stringList | 转字符串列表，不自动拆分逗号或空格 |
| commaList | 按逗号拆分、修剪空白并丢弃空项；需 comma-list.v1 |
| spaceList | 按空白拆分、丢弃空项；需 text-list.v1 |
| jsonString | 解码一个 JSON 字符串，非字符串结果无效；需 json-string.v1 |
| identifier | 规范化标识文本 |

| 对象操作 | 字段与含义 |
| --- | --- |
| queryParam | {"queryParam":"id"}，取 URL 参数 |
| regex | {"regex":"表达式","group":1}，第一个匹配的分组，group 为 0–8 |
| lookup | {"lookup":{"原值":"新值"},"unknown":"missing"}，unknown 可为 missing 或 preserve |
| tagAliases | {"tagAliases":{"中字":"chinese-subtitles"}}，逐项映射标签，未命中保留 |
| date | {"date":{"formats":["yyyy-MM-dd HH:mm:ss"],"zone":"site"}}，站点时间；formats 为 1–8 项 |

date 按声明的 formats 依次严格解析，使用 en_US 月份名称规则；兼容紧连日期时间以及 relative-day HH:mm:ss，见后文日期格式。非法日期返回缺失，zone 只接受 site，不猜测时区偏移；规则应声明 formatted-date.v1。regex 最长 256 字符，禁止反向引用和风险嵌套重复；lookup/tagAliases 最多 128 项。

### 输出字段全集

账户和 profile 共用以下字段：

| 字段 | 输出类型与含义 |
| --- | --- |
| accountId | 字符串或整数，账户 ID |
| accountUrl | URL，个人资料页地址 |
| username | 文本，用户名 |
| level | 文本，等级 |
| uploadedBytes / downloadedBytes | 整数，上传/下载字节数 |
| ratio | 数值，分享率 |
| seeding / leeching | 整数，当前做种/下载数量 |
| bonus | 数值，积分 |

资源字段：

| 字段 | 输出类型与含义 |
| --- | --- |
| resourceId | 字符串或整数，资源 ID；普通资源及 group/variant 必需，edition 可省略 |
| title / subtitle | 文本，主标题/副标题；title 必需 |
| detailUrl / downloadUrl / cover | URL，详情/下载/封面 |
| coverAspectRatio | 数值，封面宽高比，例如 1 表示正方形；需 grouped-resources.v1 |
| sizeBytes | 整数，文件字节数 |
| seeders / leechers / completed | 整数，做种/下载/完成数量 |
| publishedAt | 文本，资源发布时间；与包元信息的整数时间戳不同 |
| publishedAge | 文本，页面提供的资源存活时长 |
| author / category | 文本，发布者/分类 |
| tags | 列表，卡片标签 |
| uploadFactor / downloadFactor | 数值，上传/下载倍率，例如 2 和 0 表示 2X FREE |
| promotionRemainingSeconds | 整数，优惠剩余秒数 |
| promotionEndsAt | 文本，优惠截止时间；需 promotion-end.v1 |
| pinned / hot / hitAndRun | 布尔值，置顶/热门/H&R |
| hitAndRunDays | 整数，H&R 天数；需 hr-days.v1 |
| format / encoding / medium | 文本，格式/编码/介质 |

输出必须匹配类型，例如大小列先 bytes、做种数先 integer、链接先 url。可选字段没提供就缺失，不伪造零值或默认用户名。

### pagination

numberedLinks / nextLink 使用 kind、selector（分页链接 CSS）、parameter（页码参数名，通常 page）；attributeNumber 使用 kind、selector、attribute、pattern、group，并声明 attribute-pagination.v1，详见后文。用真实链接判定下一页，不能只看资源数推断；解析器也会检查重复页及资源签名。

## 6. 限额与验证

全局文件最多 5 MiB，站点文件最多 1 MiB，JSON 深度最多 64；最多 32 种架构、2000 份站点规则、每站 32 个域名、256 个补丁。每份原始 compatibility 最多 16 个能力名，不是整个引擎只支持 16 种能力。当前可用架构为 nexusphp、unit3d、btitracker、gazelle。CSS 最长 2048 字符，正则最长 256 字符；工作线程处理有超时限制。

编写后先用 App 导入检查结构与补丁编译，再运行适配诊断，核对账户、资源列表、标签和分页。真实适配还应验证多页、空结果和站点搜索，不能以文件能导入等同适配成功。

## 7. 更新索引 manifest.json

索引格式与规则格式独立：schemaVersion（当前 2）、code（全局版本）、publishedAt（Unix 秒）、url（固定发布标签下的全量文件地址）、size（字节数）、sha256（完整文件字节的 SHA-256 小写摘要）。v67 起增加 minEngine、requires、changes 和 Ed25519 签名 signature。仅新增或修改单站且架构不变时可提供 delta，重建结果仍需与整包摘要一致。

发布工具自动生成对应版本、时间、大小、摘要和签名。以全局 code 创建 rules-vN 标签，先推送标签并确认文件可下载，再推送分支更新索引；已发布标签禁止移动或覆盖。仅修改文档而规则字节不变时无需升级规则版本。

新版 App 在线更新先验证索引签名，再检查整包兼容要求。下载后核对大小、摘要及文件内版本，并检查格式和兼容性。仅单站声明了不支持的能力时，可保留仍兼容的旧补丁；没有可用补丁时暂缓该站补丁。整包或基础架构不兼容时不安装。

## UNIT3D 通用规则与原生控件

UNIT3D 与 NP 使用同一规则库、版本选择、导入、在线更新和诊断链路。普通 HTTP 与增强浏览器得到的 HTML 使用同一份不可变规则快照。`architectures.unit3d` 包含账号、个人资料、资源清单、原生请求参数和分页规则；`sites` 内的 AsianCinema / Blutopia 等补充可覆盖实测标签 ID、结构、字段和请求差异。清单视图固定 `view=list`，卡片/分组入口在保存和请求时统一转换。

新增声明式能力（旧 App 不识别时拒绝整包并保留原有效规则）：

- `pages.list.tagDiscovery`（最多32项，需 `native-filter-controls.v1`）：每项有唯一 `id`、容器 `selector`、容器内 `control`、请求键 `parameter`；`tag` 固定语义与 `labels` 文本→语义映射二选一；固定数字 `value` 与 `valueAttribute`（仅 value/data-value）二选一。标签文字按空白归一、去首尾空白和小写匹配。没有控件、非法值或同一标签多个冲突 ID 不产生筛选项。后续页面补充或修正已发现映射；只有显示文字不会生成筛选。
- `encoding=parameter` 的标签 map 可写 `"4k":"resolutionIds[]=1"`，数组键需 `array-tag-parameter.v1`。真实 ID 放站点补充或从控件读取，不写入通用规则。参数中禁止凭据名称。
- `pagination.kind=attributeNumber`（需 `attribute-pagination.v1`）：声明 `selector`、`attribute`、`pattern`（最多256字符）、`group`（0–8）。只读取属性中的下一页号码；忽略 disabled/aria-disabled。比如读取 `wire:click` 的 gotoPage 数字，再通过已声明的 GET page 参数分页，绝不执行页面脚本。
- `pages.list.recordIdentity`（需 `resource-link-identity.v1`）：`marker` 标记资源行；`detailUrl`、`downloadUrl` 可分别声明 `regex` 与 `group`，从同源链接路径提取 ID，必须与该行 resourceId 一致。详情身份不合法的行计入部分解析失败；下载身份不匹配则不返回下载地址。

多个普通 query 绑定可以引用同一个输入，例如 `promotion=double-free` 同时映射 `free[0]=100` 与 `doubleup=1`，无须在代码中写死优惠组合。资源显示标签使用字段 candidates/collect；4k、8k 也是有效规范标签标识。

运行时安全边界仍由 App 控制：同源、Cookie 隔离、超时、解析线程/执行预算、下载验证不由远程规则关闭。规则不能携带凭据或脚本，新增能力必须声明兼容性 feature，旧引擎安全拒绝未支持的能力。

### BtiTracker / xbtit

`architectures.btitracker` 定义通用 HTML 解析；HD-Torrents 等衍生结构通过站点补充覆盖。HD-Space 路由参数 `page=torrents` 保持不变，分页参数为 `pages`（从 0 开始）；HD-Torrents 使用 `page`（从 0 开始）。下载链接使用同源 `download.php?id=<40位十六进制ID>`。

`scoped-element-position.v1` 表示 `:scope > td:nth-child(N)` 按元素计数，不受文本空白影响。原生标签参数允许数字开头（例如 `3d=1`），仍禁止凭据字段。新架构规则需要支持 BtiTracker 的 App 版本。

### 日期格式转换

`formatted-date.v1` 支持将规则声明的日期格式转换成 ISO 发布时间，由 App 显示存活时间。HD-Torrents 使用 `HH:mm:ss dd/MM/yyyy`（兼容时间与日期紧连），HD-Space 使用 `MMMM d, yyyy, HH:mm:ss` 和 `relative-day HH:mm:ss`；后者读取 `Today at` / `Yesterday at`，在解析时固定日期，避免缓存跨日漂移。非法日期返回缺失值。`zone: site` 保留站点墙上时间，不臆造站点未提供的时区偏移。

## Gazelle 分组 HTML

Gazelle 使用 HTML 页面和规则解析，不调用 `ajax.php`。需要包含这些能力的新 App；旧版本 App 不能只靠规则更新获得分组 UI 和新解析能力。

- `grouped-resources.v1`：列表 parser 可声明 `role: group / edition / variant`。组 ID 与种子 ID 分离；仅版本拥有下载地址、容量和优惠。按 DOM 顺序组装，重复组与版本去重，异常组头终止上一组。`excludeIf` 仅在明确识别非种子条目时使用，例如 GGn 的 External Link。
- `adjacent-row.v1`：字段 reader 的 `scope: nextSibling` 只读取紧邻行，用于 ANT/GPW 的版本详情时间，不能跨行搜索别的种子。
- `embedded-records.v1`：`pages.list.embeddedRecords` 声明 HTML 内嵌 JSON 变量、collection 层次及字段投影。支持 `{path}` 或 `{template}`，模板占位符按 URL 查询值编码，`$.` 引用根数据；`html: true` 仅将字段作为被动 HTML 片段读取。PTP 的 `PageData` 由此解析；不执行脚本、不请求 JSON API，凭据只来自当前响应的瞬时上下文，规则中不能写入真实值。
- `deferred-group-rows.v1`：`pages.list.deferredRows` 声明 `groupClass`、`variantClass` 和可选 `detailContentClass`。超过 4 MiB 的分组响应先保留组头；展开时同一会话读取详情，剔除隐藏说明行。输入最多 32 MiB，缩减后的 DOM 仍最多 4 MiB，解析仍受 5 秒 worker 预算保护。平铺和小页面不改变。
- 版本标题、版次、发布时间、字幕/技术标签和优惠由各站自己的 HTML 提取。组级汇总人数、最大容量、上传者身份都不能冒充具体种子数据。
- `grouping=0` / `group_results=0` 等原生布局参数按入口保留；每次加载数量遵循服务端分页，不截断版本假装页大小生效。

## 发布前更新门禁

从 version 48 起只发布一个完整 `global.json`，manifest 直接指向完整包；不再维护历史兼容删减包或 variants 分流。App 内置资产与规则仓库的完整包字节保持一致。

每次发布前在 Pocket Evo App 仓库运行：

```sh
tool/check_rule_release.sh /path/to/pocket-qt-site-rules CURRENT_SUPPORTED_APP_COMMIT
```

检查索引 size、SHA-256、code、发布时间与实际文件完全一致，通过生产仓库验证导入、重启读取和失败保留，再从指定的当前支持 App 提交提取引擎验证候选包。此提交应为本轮维护和发布支持的 App 基线，不再要求本次修复以前的历史 App 都能导入。Flutter 不在 PATH 时设置 `FLUTTER_BIN`。

新规则只使用当前支持的声明式能力；新增引擎能力须与 App 升级协调，禁止关闭安全校验。格式合法的新筛选 ID 不再因固定枚举而导致整个包失败；未识别的筛选不会生成错误请求。

发布顺序：先推送不可变 `rules-vN` 标签，实际下载标签下文件并核对摘要，再发布 main 的 manifest。禁止覆盖旧标签、同 code 发布不同内容或先发布尚不存在的下载 URL。发布后将实际完整包加入升级回归语料。
