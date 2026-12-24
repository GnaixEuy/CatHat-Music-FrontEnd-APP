<div align="center">

# 猫猫头音乐 · APP

猫猫头音乐的 Flutter 客户端，目前以首页、登录和歌单详情的界面为主。

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%E2%89%A52.15.1-0175C2?logo=dart&logoColor=white)


<img src="docs/images/home.png" width="240" alt="首页"> <img src="docs/images/login.png" width="240" alt="登录"> <img src="docs/images/playlist.png" width="240" alt="歌单详情">

</div>

> [!NOTE]
> 这是 2022 年的个人学习项目，已停止开发，部分功能没有做完，不要直接用于生产环境。
>
> 截图是用 Flutter 3.35 的 Web 方式渲染的，配色和按钮样式与当年的 Flutter 2 略有不同。

## 相关仓库

| 仓库 | 说明 |
| --- | --- |
| [CatHat-Music-BackEnd](https://github.com/GnaixEuy/CatHat-Music-BackEnd) | 后端：Spring Boot 接口服务 |
| [CatHat-Music-FrontEnd-admin](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-admin) | 管理端：Vue 3 + Quasar 后台 |
| [CatHat-Music-FrontEnd-mp](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-mp) | 小程序：微信小程序客户端 |
| **CatHat-Music-FrontEnd-APP**（本仓库） | APP：Flutter 客户端 |

## 功能

| 页面 | 路由 | 状态 |
| --- | --- | --- |
| 首页 | `/` | 界面已完成，展示热榜音乐人、推荐歌单、专辑和电台，内容是写死的示例数据 |
| 登录 | `/login` | 只有界面，点登录会直接回到首页；注册页是占位文字 |
| 歌单详情 | `/playlist/detail` | 从后端读取歌单名称、描述和歌曲列表 |

播放和下载功能没有实现。

## 技术栈

Flutter、Dart（空安全）、http、flutter_svg

## 运行项目

项目写于 Flutter 2 时期，仓库里只有 Android 和 iOS 工程。用当年的 Flutter 2.8 或 2.10 应该可以直接运行，但没有重新验证；下面是在 Flutter 3.35 上验证过的浏览器运行方式。

1. 克隆项目

   ```bash
   git clone https://github.com/GnaixEuy/CatHat-Music-FrontEnd-APP.git && cd CatHat-Music-FrontEnd-APP
   ```

2. 打开 `lib/theme.dart`，把 `const TabBarTheme tabBarTheme = TabBarTheme(` 改成：

   ```dart
   const TabBarThemeData tabBarTheme = TabBarThemeData(
   ```

3. 生成 Web 工程

   ```bash
   flutter create --platforms web .
   ```

4. 启动

   ```bash
   flutter run -d chrome
   ```

歌单详情需要先启动[后端](https://github.com/GnaixEuy/CatHat-Music-BackEnd)，并让它运行在 8080 端口。后端地址写在 `lib/api/request_util.dart` 的 `baseUrl`。

## 项目结构

```text
lib
├── api         # 请求封装和歌单接口
├── model       # 歌曲、歌单模型
├── pages       # 首页、登录、歌单详情
├── widget      # 歌曲列表、卡片、登录表单等组件
├── main.dart   # 入口和路由
└── theme.dart  # 颜色和文字样式
```

## 已知问题

- 首页没有进入歌单详情的入口，各栏目的「更多」都会跳到登录页
- 歌单详情固定读取 ID 为 `11` 的歌单，后端没有这个歌单时会一直显示加载
- 歌曲列表的专辑、歌手和封面是写死的，只有歌名来自后端
- 新版 Flutter 需要按上面的步骤修改主题；iOS 工程的最低版本是 9.0，用新版 Xcode 编译时还需要调高
- `test` 目录里是 Flutter 默认的计数器测试，会失败
