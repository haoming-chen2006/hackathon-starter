# Hackathon Starter · 给你的个人网站加一页

> 这是一个 Hackathon 的起点仓库：在分给你的空白页面里从零做一个属于自己的页面，然后**直接 push 上线**到
> https://haoming-chen2006.github.io/ 。

## 这个 Hackathon 是什么

- **主题**：给 [Haoming 的个人网站](https://haoming-chen2006.github.io/) 加一个属于你的子页面 / 子标签。
- **内容不限**：游戏、工具、小应用、可视化…… 什么都可以。
- **起点是空白的**：`project1/` 和 `project2/` 是两个完全一样的空白页，开场时告诉你是哪一个。
- **不需要会写代码**：你只要用中文告诉 AI 编程助手（Claude Code、Codex、Cursor 等）你想做什么，它来写。
- **成品网址**：`https://haoming-chen2006.github.io/project1/` 或 https://haoming-chen2006.github.io/project2/ （按你分到的文件夹）

## 仓库里有什么

| 路径 | 作用 |
| --- | --- |
| `project1/`、`project2/` | **你的项目**（开场时告诉你用哪个）。两个都是完全一样的空白起点页，以后放到网站上的就是它。 |
| `KICKOFF.md` | **开场提示词** —— 开场时把这段整个复制给 AI。 |
| `README.md` | 你正在读的这份指南。 |
| `HACKATHON.md` | 活动怎么进行：流程、规则、展示。 |
| `AGENTS.md` | 给 AI 助手的规则（`CLAUDE.md`、`.cursorrules`、`GEMINI.md` 等是同一份的副本，方便不同工具自动读到）。 |
| `examples/supabase-realtime.html` | 后端服务（Supabase）的可运行示例：在线人数 + 聊天室。 |

## 快速开始（4 步）

1. **启动 AI**：在这个文件夹里打开你的 AI 助手（比如在终端运行 `claude`），把 [`KICKOFF.md`](KICKOFF.md) 里**你那个项目（项目 1 或项目 2）的开场提示词**整段复制进去，回车。
   AI 会回你「好呀，我们开始吧！你想做一个什么样的页面？」，然后你告诉它你想做什么就行。
   之后你说的每一个请求，它都会直接改到页面上，并告诉你刷新后能看到什么 —— 你只要看效果、说要不要。
2. **用哪个文件夹**：你是项目 1 就用 `project1/`，是项目 2 就用 `project2/` —— 只改、只提交这一个文件夹。
   这个文件夹名就是你的网址（https://haoming-chen2006.github.io/project1/ 或 /project2/），一般不用改。
3. **预览**：在你的文件夹（`project1/` 或 `project2/`）里打开终端，运行：

   ```bash
   python3 -m http.server 8000
   ```

   然后浏览器打开 http://localhost:8000 ，就能看到这一页了（一开始是空白的）。
   （直接双击 `index.html` 也能看，但用上面的方法效果最完整。不会用命令行？直接对 AI 说「帮我预览这一页」。）
4. **开改**：直接对 AI 说你想要什么 —— 比如「做一个能点的小游戏」「把标题改成『我的小游戏』」「加一个能点的按钮」。刷新浏览器就能看到变化。

## 怎么让它上线（直接 push，不用提 PR）

你的 GitHub 账号已经被 Haoming 加为**网站仓库的协作者**。接受邀请后，你就能直接推送到网站仓库的 `main` 分支，
等 1–2 分钟，全世界就能打开你的页面：

**https://haoming-chen2006.github.io/你的文件夹名/**

> 网站仓库是 `haoming-chen2006/haoming-chen2006.github.io`，不是这个 starter 仓库。
> 整站仓库很大（1 GB+），不要直接 `git clone` 整个仓库，用下面的方法。

### 方法一：让 AI 助手发布（最简单）

对 AI 助手说：**「发布我的页面」**。它会照着 `AGENTS.md` 里的步骤把你的文件夹推上去，并把网址告诉你。

### 方法二：GitHub 网页上传（不用命令行，不用装 Git）

1. 浏览器打开 https://github.com/haoming-chen2006/haoming-chen2006.github.io
2. 点右上角 **Add file → Upload files**
3. 把你做好的**整个文件夹**（例如 `project1`）拖进页面
4. 页面底部填一句说明（例如 `project1: 我的第一个页面`），点绿色的 **Commit changes**
5. 等 1–2 分钟，打开 https://haoming-chen2006.github.io/project1/

> 拖进去的是文件夹本身（不是里面的文件），文件夹名要和你想要的网址一致。

### 方法三：命令行（会一点 git 的话）

```bash
# 只拉取你自己的文件夹，几秒钟就好（下面的 project1 换成你的文件夹：project1 或 project2）
git clone --depth 1 --filter=blob:none --sparse https://github.com/haoming-chen2006/haoming-chen2006.github.io.git site
cd site
git sparse-checkout set project1

# 把你在 starter 里做好的文件夹复制进来
cp -R /path/to/hackathon-starter/project1/* project1/

# 确认只改了自己的文件夹
git status
git add project1
git commit -m "project1: 我的页面"
git push
```

如果 `git push` 被拒绝（`rejected ... fetch first`）：说明别人刚好推了新东西。运行 `git pull --rebase`，再 `git push` 就行。

### 发布规则

- **只改、只提交你自己的文件夹**（`project1/` 或 `project2/`）。另一个项目的文件夹和根目录的任何文件都不要动。
- 文件夹尽量小：不要上传视频和大图片（单个文件不超过 100 MB，整个网站有 1 GB 上限）。
- 不要把密码、私密密钥写进代码（下面 Supabase 的 publishable key 是公开的，可以写）。
- 不需要了？把你的文件夹删掉提交就行。

## 怎么用后端服务（Supabase）

你的页面是纯静态的（只有 HTML / CSS / JS）。如果要做「多人一起玩」「所有人共享的排行榜」「实时聊天」这类功能，
网站用的后端是 **Supabase**，全站已经配好，你直接就能用：

- Project URL：`https://bgxmcgsfkjhpocptrezi.supabase.co`
- Publishable key：`sb_publishable_18hn9O3SKu_Sr1H7RRGVKw_5lnb8UJL`

这个 key 是**公开**的（网页源码里本来就能看到），可以放心写进你的 JS。**绝对不要**把 service_role / secret key 写进页面。

### 最简单：Realtime 频道（不用建表、不用登录）

Supabase Realtime 只要一个**频道名**就能用，所有打开你页面的浏览器可以互相通信：

- **broadcast**：广播消息 —— 聊天室、实时对战、同步游戏状态
- **presence**：在线状态 —— 谁在线、在线人数

完整可运行的例子：打开 [`examples/supabase-realtime.html`](examples/supabase-realtime.html)（用本地服务器打开，多开几个标签页就能看到在线人数和聊天室）。

最小代码：

```html
<script type="module">
  import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

  const supabase = createClient(
    'https://bgxmcgsfkjhpocptrezi.supabase.co',
    'sb_publishable_18hn9O3SKu_Sr1H7RRGVKw_5lnb8UJL'
  );

  const channel = supabase.channel('project1-lobby');   // 频道名自己起，别和别人撞

  channel.on('broadcast', { event: 'msg' }, (payload) => {
    console.log('收到消息：', payload.payload);
  });
  channel.subscribe();

  // 发消息：channel.send({ type: 'broadcast', event: 'msg', payload: { text: '你好' } });
</script>
```

- 频道名请以你的文件夹名开头（例如 `project1-chat`），避免和别人的项目冲突。
- 不需要注册、不需要登录，同一个频道里的所有页面都能互相收到消息。
- 这是实时广播：没打开的页面收不到，别用它传敏感信息。
- 想用数据库表、文件存储、登录？先找 Haoming 开权限。Realtime 频道现在就能用。

## 常见问题

- **我完全不会写代码，怎么办？** → 打开 AI 助手（在这个仓库文件夹里），直接说你想做什么。它会读 `AGENTS.md` 带你做。
- **改了没反应？** → 保存文件了吗？浏览器按 `Ctrl+Shift+R`（Mac：`⌘+Shift+R`）强制刷新。
- **推上去了但是 404？** → 等 1–2 分钟；确认文件夹名和网址拼写一致（区分大小写）；确认文件夹里有 `index.html`。
- **推不上去 / 没权限？** → 你还没接受 GitHub 的协作者邀请，或者还没登录 GitHub。
- **页面搞坏了？** → 对 AI 说「帮我把页面恢复到能用的状态」，或者从这个 starter 仓库重新复制一份你的文件夹（`project1/` 或 `project2/`）。
- **后端连不上？** → 先问 Haoming：Supabase 项目是不是暂停了？
