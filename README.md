# 灵感小屋

一个温馨手绘风的灵感收集小应用：橱窗里的木柜上摆着一台台扭蛋机，每台是一个分类。存一个想法或截图，就有一颗镭射纸球掉进扭蛋机里；扭一扭可以随机抽回一条旧灵感。

- 单文件网页应用：`index.html`
- 数据保存在浏览器本地（IndexedDB），不会上传
- 功能：存文字/截图、标签与搜索、随机扭蛋、扭蛋机升级装饰、白天/夜晚模式
- 中文 / English：首次打开时选择语言，之后可在右上角「中/EN」随时切换
- 新手教程：首次进入会有聚光灯式讲解，点右上角「?」可以重看
- 外观：设置里可选「跟随系统 / 白天 / 夜间」
- 账号：可用 Google 登录，灵感自动同步到云端；不登录就是游客模式，只存本机

## 在手机上使用

网址：https://yllld8848lilyang.github.io/inspiration-house/

- **iPhone（Safari）**：打开网址 → 点底部「分享」→「添加到主屏幕」
- **安卓（Chrome）**：打开网址 → 右上角菜单 →「添加到主屏幕 / 安装应用」

从主屏幕打开时是全屏的，打开过一次后断网也能用。

## 更新版本

改完 `index.html` 后，把 `sw.js` 里的 `VERSION` 改大一号（如 `v1` → `v2`），手机才会更新到新版本。

## 开启 Google 登录（Firebase）

不配置也能用，只是没有登录按钮（只有游客模式）。

1. 打开 https://console.firebase.google.com ，「创建项目」，名字随意（如 `inspiration-house`），Google Analytics 可以关掉。
2. **Authentication** → 开始使用 → 登录方法 → 启用 **Google** → 选支持邮箱 → 保存。
3. **Authentication → 设置 → 已获授权的网域** → 添加 `yllld8848lilyang.github.io`。
4. **Firestore Database** → 创建数据库 → 选离你近的位置 → 「以生产模式启动」。然后到「规则」页，整段替换成下面的规则并发布：

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```

5. 项目设置（齿轮）→ 常规 → 「您的应用」→ 点 `</>` 添加 Web 应用 → 复制 `firebaseConfig` 那一段，填进 `firebase-config.js`：

   ```js
   window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };
   ```

这串配置本来就是公开的（会出现在网页里），真正保护数据的是第 4 步的规则：每个人只能读写自己的灵感。

## 圣诞树礼物（`tree/`）

网址：https://yllld8848lilyang.github.io/inspiration-house/tree/

做一棵 3D 圣诞树送人：写几段回忆、配照片、藏一封信和兑换券，复制链接发给对方。对方一颗颗点亮回忆，点亮星星，再拆树下的礼物，最后可以存一张纪念卡。

- 所有内容都装在链接 `#` 后面，不上传、没有服务器；拿到完整链接的人都能打开
- 最多 6 段回忆、3 张照片（会缩得很小）、1 封信、2 张兑换券
- 草稿存在制作者自己的浏览器里；链接发出后不能再改，改了要重新发
- 音乐是现场合成的《平安夜》（公有领域），3D 用 `tree/vendor/` 里的 Three.js，不依赖外部网络
