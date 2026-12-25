# Pocket Evo App 站点规则官方更新源

Pocket Evo 是 Pocket Qt 的完全重制版，在用户交互、站点适配、软件功能方面都进行了全面优化。之前如果站点修改了页面布局，Pocket Qt 就必须通过升级应用才能进行修复适配，Pocket Evo 开发了全新的适配引擎，可以通过在线更新适配规则直接修复，无需频繁更新应用。

| 规则版本 | 更新时间（北京时间） | 支持 PT 站点 | 适配清单站点数 |
| --- | --- | --- | --- |
| version 67 | 2026-12-14 16:32:18 | 200+ | 111 |

**v67 更新**

- 本次重新打包，不改变站点适配清单。完整规则包约 320 KiB，包含 4 套通用架构和 89 份站点补充规则。
- 在线索引新增 Ed25519 签名、最低引擎版本和所需能力声明。
- 签名验证、站点级兼容性隔离和增量更新需要新版 App 支持。仅更新规则不会升级旧版 App 的引擎。

**v66 更新**

- 新增 HDVIDEO 和 HDCiTY（NexusPHP 兼容）。
- RailgunPT：适配新版账户栏和空搜索结果。
- Great Poster Wall（海豹）：修复片名、封面及统计，支持双语片名、清晰度和动态范围标签。
- PassThePopcorn：修复精确搜索直接进入影片详情页时的版本解析。

注意：v66 需要 App 支持 `previous-row.v1`，不支持该能力的旧版 App 无法导入整包。HDCiTY 的搜索和下载、海豹的双语标题显示也需要对应的 App 更新。

**在线更新源：** https://raw.githubusercontent.com/Kxmrg/pocket-qt-site-rules/main/manifest.json

**官网：** https://kxmrg.com/

**浏览器插件：** https://github.com/Kxmrg/pocket-evo-extension

**Telegram：** https://t.me/pocket_evo

## 适配清单

共收录 **111 个 PT 站点**。各架构下按站名首字母排序，数字优先，中文按拼音排列。

NexusPHP、Gazelle、UNIT3D 和 BtiTracker 站点可在线更新规则。独立架构站点随 App 更新。

未列出的 NexusPHP 站点也可尝试导入。若站点仅在资源列表中提供标签 ID（`tag_id`），则只能筛选已加载的标签。

### NexusPHP 站点（74 个）

| A‑Z | 站点名称 |
| :---: | :--- |
| **1** | 1PTBA（壹PT吧） |
| **A** | AGSV、alingPT、Audiences（观众） |
| **B** | BTSchool（比特校园） |
| **C** | CarPT（车站）、CHDBits、CPT（我的PT）、CrabPT（蟹黄堡）、CSPT（财神）、CyanBug（大青虫） |
| **D** | 大香蕉、Depth Studio、DiscFan、Dubhe（天枢） |
| **F** | Farmm（农场） |
| **G** | GGPT |
| **H** | HDArea（高清视界）、HDCiTY、HDDolby（HD杜比）、HDFans（红豆饭）、HDHome（家园）、HDKylin（麒麟）、HDSky（天空）、HDTIME、HDU、HDVIDEO、HDWing（瓷）、HhanClub（憨憨）、HTPT（海棠）、HXPT（好学） |
| **K** | KEEPFRDS（朋友）、Kelu |
| **L** | Lajidui（垃圾堆）、LONGPT |
| **M** | March、Moment、Musopia（音乐乌托邦） |
| **N** | NanyangPT（南洋）、NicePT、NovaHD |
| **O** | OpenCD、OurBits（我堡） |
| **P** | PANDA（熊猫）、PlayLet、PTCafe（咖啡）、PTerClub（猫站）、PTFans、PTGTK、PTHOME、PTLGS、PTSBAO（烧包）、PTSKIT（拾刻）、PTT、PTzone |
| **Q** | QingWaPT（青蛙） |
| **R** | RailgunPT |
| **S** | SewerPT（下水道）、SJTU（葡萄）、SoulVoice（聆音）、SSD（春天） |
| **T** | TangPT（不可躺）、TCCF / ET8、TJUPT（北洋园）、TLFBits、TTG（听听歌） |
| **U** | U2、UBits |
| **V** | VC-Lib |
| **X** | 星湾、星陨阁、修道院、XLoli |
| **Z** | ZMPT（织梦） |

### Gazelle 站点（12 个）

| A‑Z | 站点名称 |
| :---: | :--- |
| **A** | AlphaRatio、Anthelion |
| **B** | BroadcasTheNet、BrokenStones |
| **D** | DICMusic |
| **E** | Empornium |
| **G** | GazelleGames、Great Poster Wall |
| **H** | HD-F |
| **J** | JPopsuki |
| **P** | PassThePopcorn |
| **R** | Redacted |

### UNIT3D 站点（4 个）

AsianCinema、Blutopia、LST、SeedPool

### BtiTracker 及其衍生 XBTIT 站点（2 个）

HD-Space、HD-Torrents

### 独立架构站点（19 个）

| A‑Z | 站点名称 |
| :---: | :--- |
| **B** | BeyondHD |
| **C** | Cinemageddon、Cola（可乐） |
| **E** | ExoticaZ |
| **F** | FileList |
| **H** | Haidan（海胆）、HDBits |
| **I** | IPTorrents |
| **K** | KG |
| **M** | M-Team（馒头） |
| **P** | PigGo（猪猪） |
| **R** | Rousi（肉丝） |
| **S** | StageAbove（戏台之上）、SunnyPT（阳光） |
| **T** | TorrentLeech |
| **Y** | Yema（野马）、Ying（影）、YzYY |
| **Z** | ZhuQue（朱雀） |

## 文件说明

- `global.json`：唯一完整规则包，含所有通用规则和站点补充规则。
- `manifest.json`：带签名的更新索引。
- [SITES.md](SITES.md)：本版本的站点补充规则及域名，不包含仅使用通用规则或独立客户端的站点。
- [RULES.md](RULES.md)：全字段说明及单独配置站点规则的方法。
- [MIT License](LICENSE)
