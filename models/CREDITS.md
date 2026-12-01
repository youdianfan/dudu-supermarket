# 人物模型

## 原创家庭角色

布丁、阿栗和小薄荷使用项目内雕刻的网格与共用骨架。肤色、左右眼、外耳和发色参照用户提供的三张角色三视图，在本地烘焙为 UV 贴图。下颌截面、鼻尖侧影和颅骨轮廓按各自的图稿分别定标。运行 `npm run avatars:sculpt` 可重建三份带骨骼的 GLB 与压缩版本。

## 其他卖场人物

小朋友采用 pixiv 的 **HairSample Male**，家长采用 **Sakurada Fumiriya**。两者均为 VRoid Studio β 时期的美术作品。原始文件元数据声明 CC0。这里使用本地标准 glTF 2.0 二进制文件，保留独立蒙皮、服饰贴图、头发、虹膜和三个面部表情。

- [pixiv 对 β 版示例模型的 CC0 说明](https://vroid.pixiv.help/hc/en-us/articles/4402614652569-Do-VRoid-Studio-s-sample-models-come-with-conditions-of-use)
- [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- [本次使用的原始文件版本](https://github.com/madjin/vrm-samples/tree/e16eb187100149a315ad92c3c9968f1d5baa6c7d/vroid/beta)

本项目调整了角色身高和小朋友头身比例，合并相同材质的绘制批次，保留眨眼、笑容和张嘴表情，制作八段骨骼动作，并转换为 WebP 纹理。两个男生版本都使用休闲连帽卫衣。家长保留 Sakurada 的头部和发型，服装使用 HairSample Male 的身体网格、逆绑定矩阵与映射骨骼。导入脚本为卫衣、工装裤袋、运动鞋绘制两套配色与缝线，工作人员使用蓝色制服配色。联网运行 npm run avatars:import 可以从锁定版本重建两份原件；普通运行直接使用包内文件。
