# Hakintosh-XiaoXinAir14Plus2021ACN
EFI for 小新Air 14 Plus 2021 ACN（Mainland China）

IdeaPad 5 Pro 14 ACN （Global）

使用前记得自己生成三码
## 2026.12
weachy 1.3.4+ 已经解决512MB UMA问题，添加 `-NRedUnifiedMemory`
1.3.5补档见 attcai-cn/nootedbrown release

## 2026.11.6
麦克风已修复。见 https://github.com/attcai-cn/AMDMicrophone
感谢原项目 qhuyduong/AMDMicrophone

## 2026.10.31
~~BIOS 中将显存提高到1G及以上即可解决卡顿、闪退问题。~~
改用 https://github.com/weachy/NootedRed  （已经坠机，被DMCA）
# 2026.10.30 Release 1.1
~~修复声卡问题，麦克风依旧不可用~~

更新 steve12311/NootedRed 版本

## 2026.10 Tahoe 26.7 更新
引入 https://github.com/steve12311/NootedRed
- 解决VDA、Chromium花屏问题。
- ~~色彩同步实用工具闪退、预览app看图卡死*未解决*。~~
## 旧版 （基于Ventura） 正常工作：
- CPU
- WIFI
- 电池
- 声音（内外放）
- HDMI外接（高刷）
- 摄像头
- 触控板
## 不完美工作：
~~- GPU（vega7）支持metal硬件加速，不支持解码，Chromium内核软件花屏~~
~~- 蓝牙兼容性不好，如需要输入数字确认的蓝牙键盘无法连接~~
- Airdrop

## 不工作：
~~- 内置麦克风~~
