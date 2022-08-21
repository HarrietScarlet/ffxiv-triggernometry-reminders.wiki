# 使用步骤

1. 在 ACT 安装 Triggernometry 插件

插件 -> 插件中心 -> Triggernometry (高级触发器）

2. 安装完成后，选择 插件 -> Triggernometry

选中本地触发器后，点击导入

 ![image](https://user-images.githubusercontent.com/15973397/181076539-a7142bce-0039-4c9e-90bb-f9dfb2eb8dae.png)

3. 选择从文件或 URI 加载，然后导入 XML 文件

 ![image](https://user-images.githubusercontent.com/15973397/181076704-c3629b24-3082-413d-81f6-c633818d08d3.png)


# 功能介绍

## 小警察 （ActionsReminder.xml）

目前支持技能警察以及食物警察，后续会陆续添加。

![image](https://user-images.githubusercontent.com/15973397/181081969-2f9daf33-65b4-4039-83dc-35e11948a13a.png)

### 技能警察:
主要监控 DOT，当对应职业的 DOT 消失时，TTS 进行提醒。

### 食物警察:
自己或他人的食物效果消失时，TTS 进行提醒。


## 战场实用提醒（整活向） （FrontlineReminder.xml）

### 击杀亲友 （击杀目标对象提醒）

![image](https://user-images.githubusercontent.com/15973397/181078311-1f209196-0eea-4945-9555-d39dd0111a6a.png)

需自定义亲友姓名。添加方法：

1. 右键触发器 -> 编辑 -> 触发器条件

![image](https://user-images.githubusercontent.com/15973397/181078623-4d7c1f1a-fc5e-4e5e-92ce-33c4add88e92.png)

2. 右侧表达式的括号中添加亲友姓名，以|隔开

![image](https://user-images.githubusercontent.com/15973397/181078671-9176cf0b-bf16-422d-9cf0-645eeb33a152.png)

3. 保存更改


### 击杀数统计 & 神典石查看击杀数

![image](https://user-images.githubusercontent.com/15973397/181082273-be0e7c80-f836-43b3-b6a4-d05f2b45c816.png)

以情感动作欣赏神典石触发，必须勾选在消息栏显示文字提示。

![image](https://user-images.githubusercontent.com/15973397/181079565-91b376ae-89d9-4af2-b45e-9accda71d579.png)

进入战场后，点击欣赏神典石，TTS 报当前击杀数。


# FAQ

## 如何在 github 下载xml?

1. 在 code 列表点进需要下载的 xml

2. 找到右上角的 raw
![image](https://user-images.githubusercontent.com/15973397/185785057-a5cc3010-5011-4325-8b4e-55eab1531c0a.png)

3. 右键点击，然后选择另存为


## 触发后发现为何没有声音提醒？

可能由以下原因导致

1. ACT TTS 插件没有正确安装。

2. 导入后本地 ACT 自动改变了选项。请在播报动作那里检查动作类型是否正确。

![image](https://user-images.githubusercontent.com/15973397/185785211-6582d6f5-5552-4271-86c9-629d6e987463.png)

点击 Test Action 可以检查 TTS 是否正确设置
