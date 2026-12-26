> 引导站：https://re0claude.us.ci/plan2-residential-server/
> 本文件由 `npm run skill` 从 `docs/v3-rewrite/03-方案二.md` 生成，不要手改。

# 方案二
---

如果你不想同时维护 VPS 和 ISP 两个服务商，方案二更直接：**买一台自带海外住宅 IP 的云服务器**。它的出口本身就是运营商的住宅 IP，所以不用再买 SOCKS5 代理，只要在服务器上跑一次脚本，把它变成节点。

```text
选购住宅 IP 服务器
   ↓
先测 IP 质量
   ↓
SSH 连接服务器，运行一键脚本
   ↓
跳过住宅代理，保存节点链接
```

### 原理：一台机器就是住宅

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#原理一台机器就是住宅

打开 `claude.ai` 的时候，你的设备向 Claude 的服务器发出请求，服务器把网页数据返回给你。服务器要知道把数据送回哪里，靠的是请求上带着的 **IP**。

IP 不只是一个地址，它还能看出两件事：

- **你在哪个国家。** Claude 不对中国用户提供服务，看到来自中国的 IP 就会拒绝。
- **你是什么人。** 每个 IP 都登记在某个组织名下。机房里的服务器，IP 登记在云服务商名下，叫**机房 IP**；家庭宽带用的 IP 登记在电信运营商名下，叫**住宅 IP**。普通人不会从机房上网，所以 Claude 看到机房 IP，就容易把你当成在用代理。

方案二买的是一台放在海外、自带住宅 IP 的服务器。请求先交给它，由它替你发给 Claude；Claude 看到的就是这台服务器的住宅 IP。返回的数据也由它转交给你，这台替你收发请求的服务器，就是**节点**。

## 购买住宅服务器

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#购买住宅服务器

---

在本章推荐的几家里选一家，买一台 Debian 12、1 核 CPU、1 GB 内存、带“住宅 / ISP”标签的服务器，记下**服务器 IP**、**SSH 端口**（大部分是 22，有些商家会给一个随机高位端口）和 **root 密码**。

下面几家是我自己买过，或者身边有人用过的；链接都是推广链接，介意的话直接搜商家名字。

- [丽萨主机](https://lisahost.com/aff.php?aff=15037)：这一家的产品页面虽然不好看，但质量还不错而且线路针对国内优化过。我买过一台“美国 9929 双 ISP 住宅 IP”的 VPS，测出来是 ISP 类型，Scamalytics 5 分。这一家48小时内都可以退款。
- [VoyraCloud](https://www.voyracloud.com/?ref_code=HYEWZ46M)：我在这家第一台开出的是机房 IP，后来买的一台是 ISP 类型。由于这一家的客服喜欢装死不回复（2026-12-24），所以我放在第二位了，优先考虑上面那一家吧。已经买到不错的住宅服务器的朋友可以不换，继续使用，到时候直接续费就可以了。

下面是买的丽萨主机的过程。

前往[丽萨主机](https://lisahost.com/aff.php?aff=15037)注册账号并登录，邮箱随便填一个能用的就行，没有要求。
看图：https://re0claude.us.ci/plan2-residential-server/#购买住宅服务器

登录之后，点击左侧菜单栏的产品服务，然后点击中间的「购买产品」，前往产品购买页。
看图：https://re0claude.us.ci/plan2-residential-server/#购买住宅服务器

这一家的产品页面丑是丑了点，但是线路针对国内有优化、客服回复速度较快以及48小时内都可以退货，所以我就推荐这家了。这些产品其实都大差不差，挑名字里有「**双ISP家宽住宅美国原生IP**」就可以了。
看图：https://re0claude.us.ci/plan2-residential-server/#购买住宅服务器

进入到付款页面，首先要修改一下操作系统，改为「debian12」，然后就可以点击右边的「继续」去付款了。已经装成别的系统的，在商家后台把系统重装成 Debian 12；商家最高只有 Debian 11 的，选 Debian 11 也行，脚本会自动先升级到 Debian 12。
看图：https://re0claude.us.ci/plan2-residential-server/#购买住宅服务器

买完在商家控制台记下**服务器 IP** 、**端口**和 **root 密码**，这些信息不要暴露给其他人。还有就是，有的时候你买完商家不会帮你启动，你要自己启动。就在图片右边，那里有很多按钮，如果没有启动那里会有一个「开机」。
看图：https://re0claude.us.ci/plan2-residential-server/#购买住宅服务器

## 先测服务器 IP

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#先测服务器-ip

---

在开始配置之前，先确认这台机器的 IP 合格。打开 [ipinfo.io](https://ipinfo.io/)，在查询框里输入你的服务器 IP：**AS Type 必须是 `isp`**，**Privacy 必须是 `false`**；再打开 [Scamalytics](https://scamalytics.com/)，输入同一个 IP 查风险分。0～20 属于低风险，20～40 需要留意，50 以上不建议使用；不要用 ping0.cc 查，它会暴露你国内的真实 IP。

如果 AS Type 是 `hosting`，说明分到了机房段，不用往下做了，直接找客服换机。两项都合格再开始配置；不合格就先换 IP，换完重新测。

## SSH连上服务器运行脚本

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

**用 SSH 连上服务器**：
1. 打开命令行：Windows 按 `Win + R` 输入 `cmd`；Mac 打开「终端」。
2. 输入下面的命令，`你的服务器IP` 换成真实 IP：
```bash
ssh -p 端口号 root@你的服务器IP
```
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

举个例子。假设端口号是38221，IP地址是203.0.113.10：
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

3. 问 `Are you sure...` 时输入 `yes`。
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

4. 出现 `password:` 时输入 root 密码（**屏幕不显示，正常**），回车。
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

5. 开头变成 `root@...:~#` 就连上了。
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

**运行脚本**。粘贴这行命令，回车：
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Finderlzy/reality-setup/v2.0.4/setup.sh)
```
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

这个时候它会问一些问题，不用管，那些问题是给方案一的用户使用的。本文使用的是方案二，一路回车就可以了。
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

等几分钟（弹出紫色/蓝色对话框就回车；Debian 11 的服务器会先自动升级到 Debian 12，要多等 5～15 分钟），看到 `节点自测 Reality：成功` 和 `节点自测 Hysteria2：成功`。
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

看到下面两行，说明节点已经装好：
```text
节点自测 Reality：成功
节点自测 Hysteria2：成功
```

请保存好：**主节点链接**以 `vless://` 开头，平时用这个，忘了可以运行 `cat /root/vless.txt` 查看；**备用节点链接**以 `hysteria2://` 开头，主节点连不上或很慢时换它，忘了就运行 `cat /root/hy2.txt`；还有安装完成时打印的**面板登录信息**。
看图：https://re0claude.us.ci/plan2-residential-server/#ssh连上服务器运行脚本

## 打开面板（可选）

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#打开面板可选

---

和方案一一样，面板只开在服务器本机，需要用 SSH 隧道。在本地命令行运行下面这行，保持窗口不关：

```bash
ssh -L 8080:127.0.0.1:8080 root@你的服务器IP
```


浏览器打开 `http://127.0.0.1:8080/访问路径`，用安装完成时打印的用户名和密码登录。忘了就在服务器上运行：

```bash
cat /etc/x-ui/install-result.env
```

面板默认用户名、密码、端口大家都一样，但外网直接打不开，要进来必须先通过 SSH 隧道，而隧道需要服务器密码；不改也没关系。

在服务器上随时可以运行 `node-selftest`，重新自测两个节点。

## 常见问题

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#常见问题

---

### 换了一台机器，节点链接会变吗

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#换了一台机器节点链接会变吗

会。节点链接和服务器绑定，换机器要重新运行脚本，重新导入客户端。

### 以后想换 IP 或换套餐

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#以后想换-ip-或换套餐

如果商家支持换 IP，先在后台换，再用新 IP 测一次；如果换了一台全新的服务器，就按本章从头做一遍。

### 测出来是 `hosting`，但商家说这就是住宅

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#测出来是-hosting但商家说这就是住宅

以检测结果为准。先找商家换一台，换完再测；如果连续几台都是 `hosting`，可以考虑退款，换一家，或者回到[选择方案](https://re0claude.us.ci/overview/)看看方案一。

### 连续抽到机房 IP，还要不要继续抽

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#连续抽到机房-ip还要不要继续抽

先确认自己没有测错：查的是服务器 IP 本身，不是商家后台里的域名，确实是 `hosting`，就让商家换机；一连两三台都是机房段，说明这个套餐大概率就是这个池子，退款换一家，或者回[选择方案](https://re0claude.us.ci/overview/)看方案一。别为了抽一台好机器反复付钱，抽卡的成本也是成本。

### 一台服务器能给两台电脑用吗

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#一台服务器能给两台电脑用吗

可以。节点就是这台服务器，两台电脑各自导入同一条节点链接就行，出口 IP 是同一个，Claude 看到的也都是这个住宅 IP。要注意的是账号：一个 IP 最好只挂一个主力账号，同一时间在线的设备控制在一两台（见[日常维护那章的“控制登录设备”](https://re0claude.us.ci/maintenance/#控制登录设备)）。

### 装过了，想重装

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#装过了想重装

在服务器上运行同一行脚本命令。脚本发现装过会先问你，输入 `y` 删掉旧的重新装，输入别的什么都不动。重装后节点链接会变，代理软件里要删掉旧节点，重新导入。

> **注意**：重装前先关掉电脑上的代理软件
> SSH 可能正走在这台服务器的节点上。脚本一删旧节点，SSH 就断了，出现 `Connection to ... closed by remote host`。先关掉代理软件，或者关掉 TUN / 全局模式，再 SSH 连服务器。

如果已经遇到了，关掉代理（或者重启电脑）再连一次，重新运行命令就好。

### SSH 端口不是 22

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#ssh-端口不是-22

有的商家后台会多写一个**端口**，是一串四五位的数字。这时候照正文输 `ssh root@你的服务器IP`，连 `password:` 都不会出现，屏幕上提示的是：

```text
ssh: connect to host 你的服务器IP port 22: Connection refused
```

原因很简单：一台服务器上跑着好几个程序，SSH 是一个，节点是另一个。请求送到服务器后，要靠**端口**决定交给哪个程序。SSH 默认住在 22 号门；商家如果把它改到了别的门，敲 22 号自然没人应。

在命令里加上小写 `-p`：

```bash
ssh -p 你的端口 root@你的服务器IP
```

`你的端口` 换成后台“端口”一栏的数字。后面和正文一样：问 `Are you sure...` 时输入 `yes`，出现 `password:` 时输入 root 密码。

### SSH 提示 Permission denied

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#ssh-提示-permission-denied

输完密码回车，出现 `Permission denied, please try again.`，意思是服务器不认这个密码。

先仔细再输一两次。输密码时屏幕上什么都不显示，多一个空格、少一个字符都看不出来。还是不行，按顺序试：

1. **重置密码。** 在商家后台把 root 密码改成一个新的，关掉当前命令行窗口，新开一个重新连接。
2. **重启电脑**，再连一次。
3. **不用 SSH，从商家后台进服务器。** 后台一般有“登录控制器”“控制台”或“VNC”，点进去就是服务器的命令行。在里面用 root 和密码登录，直接把脚本命令粘贴进去运行。
4. **申请退款。** 上面都不行，就找商家退款；还想用这个方案，可以再买一台。

### 面板的用户名、密码、端口大家都一样，安全吗

> 引导站小节：https://re0claude.us.ci/plan2-residential-server/#面板的用户名密码端口大家都一样安全吗

用这个脚本装出来的面板，默认用户名 `admin`、密码 `123456`、端口 `8080`，每个人都一样。这是我故意设成一样的，最开始是为了方便远程帮大家排查问题。

别人知道了这套用户名密码，能不能登上你的面板？不能。面板只开在服务器本机，从外网直接访问打不开。要进面板，得先在自己电脑上运行：

```bash
ssh -L 8080:127.0.0.1:8080 root@你的服务器IP
```

这条隧道要输入你的服务器密码。也就是说，面板外面还有一道门，钥匙是服务器密码。**除非别人知道你的服务器密码，否则上不了你的面板。**

不改也行。想改的话，直接在面板里改最方便。改之前先弄清楚会影响什么：

- **面板的用户名、密码**：不影响节点，节点照常用。
- **面板的端口**：节点照常能用，但下次打开面板时，`ssh -L` 命令和浏览器地址里的 `8080` 要换成新端口；脚本的“每周自动更新 Xray 内核”还按旧端口找面板，会一直更新失败。没有特别理由，别改面板端口。
- **节点的端口**：节点会连不上。节点链接里写着端口，代理软件还在按旧端口连。改了要重新导出链接，在代理软件里删掉旧节点再导入。

面板里的位置（以 3x-ui v3.9.0 的简体中文界面为准，升级后菜单可能变）：

- 用户名、密码：**面板设置** → **安全设定** → **管理员凭据**。
- 面板端口：**面板设置** → **常规** → **面板监听端口**，保存后点“重启面板”。
