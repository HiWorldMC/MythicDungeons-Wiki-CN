由于 Mythic Dungons 与 Dungons XL 的配置格式相似, 作者对 Dungons XL 做了一定程度的兼容

### 导入 Dungons XL 地牢
可导入地牢应被存放于文件夹: `plugin/DungeonsXL/maps` 内, 所以哪怕服务器尚未安装 DungonsXL, 通过手动创建文件夹并放入 DungonsXL 地牢配置也可以将其转为该插件的地牢配置

使用 `/md dxlimport [Dungons XL 地牢名]` 以将指定 DungonsXL 地牢配置 转为 MythicDungons 地牢配置

#### 不兼容处

##### Signs
一些Signs不会被转换:
* **[reward]/[rewardchest]/[dungeonchest]** - 战利品系统原理与 DungonsXL 的 Reward 大不相同

* **[command]** - 不兼容 Dungons XL 的命令脚本

* **[classes]** - 不兼容 Dungons XL 的 class功能

* **[BossShop]** - 不兼容 Boss Shop（计划中）
* **[resourcepack]** - Mythic Dungeons 暂且无法将资源包链接发送给玩家（计划中）

* **[hologram]** - 无全息前置（计划中）

* **[script]** - Dungons XL 拥有自身的脚本系统

##### 多层地牢
与 Dungons XL 的多层地牢 的兼容仍在计划中

##### Multi-Team Dungeons
与 Dungons XL 的组队系统 的兼容仍在计划中