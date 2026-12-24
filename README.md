<div align="center">

# PitLane Circuit

**六辆赛车，十五站比赛，一整个赛季在你的 Mac 桌面上展开。**

[下载通用版 DMG](https://github.com/RedFoxMakes/PitLane/releases/download/v0.38/PitLane-0.38-Universal.dmg)　·　[版本记录](https://github.com/RedFoxMakes/PitLane/releases)　·　[问题反馈](https://github.com/RedFoxMakes/PitLane/issues)　·　[English](README.en.md)

macOS 13+　·　Apple 芯片与 Intel　·　中文界面

![樱花和摩天轮旁的俯视赛道，右侧是实时排行榜](race.jpg)

</div>

五盏红灯熄灭，六辆车一起冲向第一个弯。你可以把赛道缩到桌角，让车手自己判断何时超车、进站，或者点中一辆车，亲自决定雨来之前要不要多跑一圈。

## 第一场比赛

1. **打开菜单栏的 🏁**　选一条赛道、设置圈数。想从争夺杆位开始，可以开启排位赛和暖胎圈。
2. **点击赛车**　关注车手，查看轮胎温度、磨损和 ERS 储能。进站前先看预计损失时间和出站名次，再决定换胎或更换前翼。点击赛道空白处取消关注。
3. **换个角度观赛**　打开「小窗观赛」，拖动赛道移动位置，靠近边角缩放。也可以开启自动关注精彩镜头，跟随场上争夺。
4. **等方格旗挥起**　查看最终排名。比赛会自动转到下一站，十五站组成一个赛季。

## 桌面与壁纸

默认保留你的桌面。菜单里的「PitLane 壁纸」提供八张背景，只在应用运行时显示，不改写 macOS 墙纸设置。若图标被遮住，请取消「壁纸优先」。选择「显示 macOS 壁纸」或退出应用即可收起背景。

## 安装与校验

下载 **PitLane-0.38-Universal.dmg**，将 PitLane Circuit 拖入「应用程序」，推出磁盘映像后启动。应用从菜单栏操作。更新前请先退出旧版。

本版使用本地签名，未经 Apple 公证。请核对下载来源和 SHA-256。若 macOS 阻止启动，仅在确认信任后到「系统设置 → 隐私与安全性」查看「仍要打开」选项。

```sh
cd ~/Downloads
shasum -a 256 PitLane-0.38-Universal.dmg
```

校验值见 [v0.38 发布页](https://github.com/RedFoxMakes/PitLane/releases/tag/v0.38)。仓库提供安装包和使用说明，应用源码暂未公开。

由 [RedFox](https://github.com/RedFoxMakes) 制作。独立桌面赛车模拟作品，与 Formula 1 及各车队无官方关联。
