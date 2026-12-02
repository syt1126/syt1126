![Yitao Song · 计算机教学与教育产品开发](assets/profile-cover.jpg)

# 宋逸涛 · Yitao Song

我教计算机，也做备课工具和可以在课堂里玩的软件。在天津的职校教 C 语言时，我常让学生先猜程序的输出，再逐行执行，找出结果从哪一步开始和预想不同。后来在香港做小班和一对一辅导，我把这个方法带进了 SQL、数据结构和计算机组成的课堂。

毕业于香港教育大学，获人工智能与教育科技理学硕士学位。本科就读于天津职业技术师范大学数字媒体技术（师范）专业，毕业设计是在 Unity 里搭一间能书写白板、播放课件的 VR 教室。

## 给老师备课，也给学生动手

### Lecture Studio ｜ 教师的备课工作台

拿到一页英文课件，我通常先想：哪个词需要解释？第一句该怎么问？学生答错了，接下来给他看什么？我把这些备课动作做进了 Lecture Studio。老师可以对照原页改讲稿，为同一组课件比较三种讲法，再把教学材料做成可编辑的 PowerPoint。

[看一张电影票如何讲清行与列 ↗](https://github.com/syt1126/lecture-studio/blob/main/LectureStudio-产品宣传长图.jpg) · [产品介绍 PDF](https://github.com/syt1126/lecture-studio/blob/main/LectureStudio-8.9.4-产品宣传册.pdf)

### Campus Engineer ｜ 一间空教室，为什么还在耗电？

学生走进一座虚拟的香港校园，读传感器、改控制规则，再用反例检查自己的方案。比如，“离开教室就关掉一切”能省电，但这条规则在所有情境下都成立吗？这个 Unity / C# 样章把验证过程留给玩家，也让老师能看到学生做过哪些实验。

[![Campus Engineer 实机画面，点击进入项目](https://raw.githubusercontent.com/syt1126/campus-engineer/main/docs/media/classroom-gameplay.png)](https://github.com/syt1126/campus-engineer)

[下载 Windows 试玩版](https://github.com/syt1126/campus-engineer/blob/main/downloads/CampusEngineer-Windows-v0.3-public.zip) · [阅读教学设计](https://github.com/syt1126/campus-engineer/blob/main/docs/DESIGN.md)

## 从图像到硬件

**StarLink Pro**　拍下一片星空，能否让设备知道它指向哪里？我用 Python 和 Flet 做观测控制台，接入 Astrometry.net 做星图盲解，再用 UDP 将目标坐标送到 M5Stack 双轴控制器。[控制台](https://github.com/syt1126/StarLink-Pro-app) · [硬件端](https://github.com/syt1126/StarLink_pro)

**Bird Recognizer**　在香港教育大学的课程项目里，我用 YOLOv8 训练了一个六类鸟类识别模型，并通过 Gradio 把它做成网页。上传照片后，可以同时查看鸟的位置、预测类别和置信度。[查看项目](https://github.com/syt1126/Bird-Recognizer)

<sub>教学经历 · 海岛教育计算机科目辅导，面向 HKU SPACE 副学士及香港都会大学本科学生；天津职校信息技术教学实习。</sub>
