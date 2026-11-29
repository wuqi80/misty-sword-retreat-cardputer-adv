# 雾山小筑 · Cardputer-Adv 版

作者 **Qee** · 邮箱 **xinyuexiaoxuan@gmail.com**

《雾山小筑》是一款离线横屏修仙游戏。探索三十六处秘境，角色自动前进、攻击和采草。看准时机放大招，回小筑炼丹、吐纳和突破，再搭配兵器、功法、灵器与宝石挑战强敌。

这是独立的 **M5Stack Cardputer-Adv（K132-Adv）** 固件，进度保存在 Cardputer-Adv 本机。请为这个型号选择对应固件。 [M5Stack 官方型号与下载模式说明](https://docs.m5stack.com/en/core/Cardputer-Adv)

## 下载与安装

1. 从 [v0.1.3 测试版](https://github.com/wuqi80/misty-sword-retreat-cardputer-adv/releases/tag/v0.1.3) 下载 `Misty-Sword-Retreat-Cardputer-Adv-v0.1.3-full.bin`。首次刷入会替换设备上的现有固件和分区布局，如需保留原有资料，请先按原固件的方式导出。
2. 将侧边电源开关拨到 **OFF**，按住 **G0**，用支持数据传输的 USB-C 线连接电脑，设备通电后松开 **G0**，进入下载模式。
3. 在电脑上安装 esptool，查看系统识别出的串口，将命令中的 `PORT` 换成实际串口。合并固件写入 **0x0**。

   ```sh
   python -m pip install "esptool==4.13.0"
   python -m serial.tools.list_ports
   python -m esptool --chip esp32s3 --port PORT --baud 460800 write_flash 0x0 Misty-Sword-Retreat-Cardputer-Adv-v0.1.3-full.bin
   ```

4. 写入校验完成后重启，按 **Enter** 入山。首次按提示核对日期和时间。游戏离线运行，无需配网或插卡。

## 按键

| 按键 | 操作 |
| --- | --- |
| `A` / `D` 或 `,` / `/` | 左右选择、翻页、战斗中选招 |
| **Enter** 或 **空格** | 确认。战斗中短按打开招式栏，再按释放 |
| **Backspace** 或长按 **Enter** | 返回。战斗中先收起招式栏，再次操作可暂停 |
| 首页长按 **A / D** | 进入顶栏 / 回到秘境图入口 |
| 任意键 | 从屏保或熄屏返回 |

首版已通过固件构建、镜像校验、键盘映射和 240×135 渲染的主机测试。Cardputer-Adv 真机首次烧录、显示方向、键盘和断电续玩待验证。作者和邮箱可在游戏内的「设置」查看。首次通关第 36 关即播放制作团队片尾，并解锁月背绝境。之后可在隐藏关详情长按 D 重看。

游戏基础代码和内嵌字体的授权文件见 [licenses](licenses)。
