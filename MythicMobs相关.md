这里将列出目前所测试的与MythicMobs的兼容:

激活Mythic技能, 事件位置不是个实体, 怎么激活技能？
-

事件位置为[坐标原点](https://gitlab.com/SharkGirl_kunjang/MythicMobs-Chinese-Wiki/-/wikis/技能/目标选择器/Origin), 而不是一个施法者, 这意味着它可以使用@origin, @ring甚至@entitiesnearorigin等[目标选择器](https://gitlab.com/SharkGirl_kunjang/MythicMobs-Chinese-Wiki/-/wikis/技能/目标选择器)

激活Mythic技能, 技能目标默认是谁？
-

技能目标默认为事件目标, 甚至可以直接使用[TargetConditions（目标类条件）](https://gitlab.com/SharkGirl_kunjang/MythicMobs-Chinese-Wiki/-/wikis/条件)  
如:
```yaml
###地牢事件配置
Version: 1
Functions:
- ==: net.playavalon.mythicdungeons.dungeons.functions.FunctionMythicSkill
  mythicSkill: 阿巴阿巴
  targetType: *id001
  location:
    ==: org.bukkit.Location
    x: -3.0
    y: -61.0
    z: -2.0
    pitch: 0.0
    yaw: 0.0
  trigger:
    ==: net.playavalon.mythicdungeons.dungeons.triggers.TriggerChat
    caseSensitive: false
    exact: true
    allowRetrigger: true
    text: '1'
    conditions: []
# 触发器为: 玩家发送"1", 可重复激活
# 事件目标为: 玩家（*id001）

###MM技能配置
阿巴阿巴:
 TargetConditions:
 - isplayer
 - entitytype{t=player}
 Skills:
 - p{syo=2;ot=[  - e:p ];se=false;sb=false} @ring{r=3;o=64}
 - m{m=2}
```
在你发送"1"之后你将看到粒子特效与收到聊天栏信息: 1