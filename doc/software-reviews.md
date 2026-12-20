

## Fedora

### 一键安装

tips：只包含一些选择之后的

```bash
sudo dnf install -y chafa loupe gthumb celluloid haruna mpv glow imhex hexyl
```



### 图片查看器

##### chafa：终端内查看图片

```bash
sudo dnf install -y chafa
```

特点：可以在**终端内**查看图片，也可以以ASCII码等字符形势查看，所以它是出众的



#### swaying：

```bash
sudo dnf install -y swaying
```

可以看单独一个文件和整个文件夹，按回车看全部缩略图



#### qimgv：打开速度很快

```bash
sudo dnf install -y qimgv
```

启动最快（非常非常快），小巧快捷



#### loupe：gnome官方默认查看器

```bash
sudo dnf install -y loupe
```

某种意义上说，这是我使用体感最好的那个。



#### gthumb：缩略图查看器

```bash
sudo dnf install -y gthumb
```

非常全面，且有文件夹将其中所有图以缩略图的方式显示（我喜欢这点，虽然别的好像也有，但这个感觉格外好），



#### Gwenview：KDE自带图片查看器

```bash
sudo dnf install -y gwenview
```

也很全面，👍，不过放大缩小默认快捷键不是滚轮，有些可惜。



### 下载器

#### Mister Download Manager（MDM）：下载管理先生

好用，就是界面古老的像是IDM的亲兄弟。。。。。。

[GitHub release下载](https://github.com/anefzaoui/misterdownloadmanager/releases)



#### Free Download Manage（FDM）：自由下载管理器

免费好用，但是闭源软件（早期开源）

[下载链接](https://files2.freedownloadmanager.org/6/latest/freedownloadmanager.rpm)



#### Gopeed：**新一代现代下载器**

速度很快，除此之外它会统计记录平均下载速度，这点我格外喜欢，

可惜最新发布的v2.0.0版本bug很多（所以我还留在v1.9.3）

```bash
aria2c -x 16 -s 16 -o Gopeed.rpm https://github.com/GopeedLab/gopeed/releases/download/v2.0.0/Gopeed-v2.0.0-linux-amd64.rpm
sudo dnf install ./Gopeed.rpm -y
```



#### AB Download Manager：AB 下载管理器

界面很现代，可惜在Fedora+Niri+DMS下，显示不太好，太小了

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/amir1376/ab-download-manager/master/scripts/install.sh)
```



#### YT-DLP：音视频下载器

强大的音视频下载器

https://github.com/yt-dlp/yt-dlp#installation

```bash
aria2c -x 16 -s 16 https://github.com/yt-dlp/yt-dlp/releases/download/2026.12.06/yt-dlphttps://github.com/yt-dlp/yt-dlp/releases/download/2026.12.06/yt-dlp
mv yt-dlp ~/.local/bin/
```



#### Rayburst：原bt、种子下载器，现在是多功能下载器

[GitHub Releases下载地址](https://github.com/AnInsomniacy/rayburst/releases)







### 音乐播放器

#### Elisa：KDE官方的音乐播放器

简单好用

```bash
sudo dnf install -y elisa
```



#### Namida：基于 **Flutter** 开发的开源跨平台**音乐与视频播放器**

非常非常好看，也好用的音乐播放器（也是视频播放器）

[GitHub - namidaco/namida: A Beautiful and Feature-rich Music & Video Player with Youtube Support, Built in Flutter · GitHub](https://github.com/namidaco/namida)



### 视频播放器

#### Celluloid：Gnome生态推荐

简单好用

```bash
sudo dnf install celluloid -y
```

#### Haruna：KDE生态推荐

简单好用+1

```bash
sudo dnf install haruna -y
```

#### mpv：无需多言的王者

```bash
sudo dnf install mpv -y
```



#### VLC media player：旧时代的king

活化石，支持一堆奇奇怪怪的格式，虽然很老了，但是可以留一个备用。

```bash
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install vlc
```



### 截图

#### Unisic：一体化截图与录屏工具

很好的一体化工具，全面全能

```bash
sudo dnf copr enable deandark/Unisic
sudo dnf install unisic
```

#### grim + slurp +satty：抓取+选区+标注工具

命令行工具组合玩法，

例：`grim -g "$(slurp)" - | satty --filename -`

完成截图，选取，并标注后，按`Enter`保存到剪切板

安装方法：

```bash
sudo dnf install grim slurp wl-clipboard -y

sudo dnf copr enable jkinred/satty
sudo dnf install satty
```



### 文本编辑/查看器

#### glow：终端markdown文本查看器

非常好看的markdown文件查看器，在终端使用

```bash
sudo dnf install glow -y
```



#### MarkText：markdown文本编辑器

GitHub仓库下载rpm包

[GitHub - marktext/marktext: 📝A simple and elegant markdown editor, available for Linux, macOS and Windows. · GitHub](https://github.com/marktext/marktext)



### 十六进制查看器

#### ImHex：十六进制编辑器

十分强大，还具有二进制分析、结构解析、Pattern Language、数据类型解析等能力。

```bash
sudo dnf install imhex -y
```



#### Okteta：KDE的十六进制编辑器

```bash
sudo dnf install okteta -y
```



#### GHex：Gnome的十六进制编辑器

定位比较简单，适合打开文件，查看字节，修改少量数据。

```bash
sudo dnf install ghex -y
```



#### Hexyl：终端的十六进制查看器

```bash
sudo dnf install hexyl -y
```



#### xxd：经典命令行工具

`xxd` 一般随 Vim 相关工具提供，也经常用于将二进制文件转为 Hex Dump，或者反向恢复。


