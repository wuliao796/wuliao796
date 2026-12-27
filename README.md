![wuliao796 · Embedded Systems & Robotics](banner.svg)

我是 **wuliao796**，一名喜欢嵌入式和机器人的大学生。我在这里做调车时用得上的工具，也把有意思的问题做成交互实验。

## RoboTrace　·　机器人日志回放

**电机停了，还是数据断了？**　[▶ 打开模拟日志](https://wuliao796.github.io/robotrace/)

把转速、电流、角度和采样间隔放在同一条时间轴上。试试点开 **4.870 秒** 这条记录，看看 05 号电机的日志空了 120 毫秒时，06 号有没有继续回传。

[![RoboTrace 双电机模拟数据回放](https://raw.githubusercontent.com/wuliao796/robotrace/main/preview.png)](https://wuliao796.github.io/robotrace/)

支持导入 CSV 和原始 CAN 日志，数据在浏览器本地处理。　[项目源码](https://github.com/wuliao796/robotrace)　·　[日志格式](https://github.com/wuliao796/robotrace#导入自己的日志)

## F407 Firmware Tools　·　嵌入式离线排查

**串口显示丢了 12 条日志，这次调车丢了几条？**　[查看模拟日志](https://github.com/wuliao796/f407-firmware-tools/blob/main/example.txt)

第 5 行的累计值是 10，第 11 行变成 12，这段记录里新增了 2 条。我给 STM32F407 搬运车写的工具可以标出计数变化和 CAN 异常的位置，还能在工程副本里查函数引用、用 Keil 重新编译。

[项目源码与使用说明](https://github.com/wuliao796/f407-firmware-tools)　·　[下载 ZIP](https://github.com/wuliao796/f407-firmware-tools/archive/refs/heads/main.zip)

## Switchback　·　路径规划可视化

**少走 4 步，怎么还晚到 6 秒？**　[▶ 打开实验，跑一场](https://wuliao796.github.io/project-lab/01-grid/)

每走一格要 1 秒，每转一次弯要 2 秒。橙色路线抄了近道，青色路线绕了远，却省下 5 次转弯。

[![Switchback 动态演示，点击亲自调整地图和转弯时间](https://raw.githubusercontent.com/wuliao796/project-lab/main/switchback.gif)](https://wuliao796.github.io/project-lab/01-grid/)

[算法源码](https://github.com/wuliao796/project-lab/blob/main/docs/01-grid/path.js)　 · 　[实验笔记](https://github.com/wuliao796/project-lab/blob/main/notes.md)　 · 　[项目仓库](https://github.com/wuliao796/project-lab)
