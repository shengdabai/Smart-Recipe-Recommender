# Smart Recipe Recommender · 美食制作

[中文](#中文) · [Open the GitHub Pages demo / 在线体验](https://shengdabai.github.io/Smart-Recipe-Recommender/)

[![Last commit](https://img.shields.io/github/last-commit/shengdabai/smart-recipe-recommender)](https://github.com/shengdabai/smart-recipe-recommender/commits)
[![Stars](https://img.shields.io/github/stars/shengdabai/smart-recipe-recommender?style=social)](https://github.com/shengdabai/smart-recipe-recommender/stargazers)
[![Follow @shengdabai](https://img.shields.io/github/followers/shengdabai?style=social)](https://github.com/shengdabai)

A mobile-first, Chinese-language web app that turns your fridge inventory into a dinner plan. It ranks 30 built-in recipes by ingredient availability, amounts and preferences. The local planner needs no account or API key.

## Run locally

From a checkout, start a loopback server and open <http://127.0.0.1:8000/> in a browser:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

No package install, build step or application backend is needed. In **录入**, add an ingredient with its amount and unit, then set the number of diners (1–10), dishes (1–5) and a preference. Open **菜单** to see what you can make and what you still need to buy. The app scales recipe quantities to the selected number of diners.

Local matching runs in the browser once the app files are loaded. The hosted site needs a connection to load on a first visit, and the page requests Google Fonts. The repository has no service worker for caching the app. Ingredient dictation depends on browser speech recognition and microphone access. Use manual entry when speech isn't available.

## Optional AI and data

In **设置**, enter your own [Zhipu GLM API key](https://open.bigmodel.cn) and save it. The optional AI menu and **问厨** use `glm-4-flash`. They send requests directly from the browser to Zhipu, including the key as a bearer token and the relevant inventory, preferences and recent messages for the feature you use.

The app uses `localStorage` for the key and app state, including inventory and chat. This is browser storage, not a secure credential store. Avoid entering a key on a shared browser or sending sensitive information in inventory or chat. **设置 → 清空所有数据** clears the app's local state and saved key, not data already sent to Zhipu.

## Project map and checks

- [index.html](index.html) loads the app and [style.css](style.css).
- [recipes.js](recipes.js) contains the recipes and ingredient presets. [app.js](app.js) handles ranking, planning, inventory, browser storage and optional GLM requests.
- [test/app.test.cjs](test/app.test.cjs) checks state, inventory and rendering with Node fixtures. [Repository Hygiene](.github/workflows/repository-hygiene.yml) runs the checks below as well as repository guardrails.
- [SECURITY.md](SECURITY.md) explains how to report vulnerabilities privately.

With Node.js, run these checks from the repository root. No API key or network request is needed for the suite. It does not test a real browser, microphone or GLM connection.

```bash
node --check app.js
node --check recipes.js
node --test test/app.test.cjs
```

## 中文

美食制作是一个移动端优先的中文网页工具。它根据库存、食材分量和偏好，从 30 道内置菜谱中推荐今晚菜单。[在线体验](https://shengdabai.github.io/Smart-Recipe-Recommender/)无需注册。也可以在仓库根目录运行上面的 Python 命令，然后打开 <http://127.0.0.1:8000/>。不用装依赖、不用构建，也没有应用后端。

在 **录入** 填写食材、数量和单位，设置 1–10 人、1–5 道菜和口味偏好。到 **菜单** 查看推荐和缺少的食材。打开菜谱可看按人数换算后的用量。页面加载后，本地匹配不需要联网或 API Key。在线版首次加载仍需联网，页面会请求 Google Fonts。项目没有用于缓存应用文件的 Service Worker。语音录入依赖浏览器及麦克风权限，不可用时可手动录入。

如需 AI 菜单建议或 **问厨**，可在 **设置** 保存自己的[智谱 API Key](https://open.bigmodel.cn)。浏览器会直接向智谱发送请求。请求携带 Key，并根据功能附带库存、偏好或近期对话。浏览器的 `localStorage` 会保存 Key、库存等应用状态及聊天记录。不要在公用浏览器保存 Key，也不要录入不想发给服务商的信息。**设置 → 清空所有数据**只清除本地记录，不会删除已发送的数据。

## Credits and license · 致谢与许可证

Maintained by [Tony Sheng (@shengdabai)](https://github.com/shengdabai). Recipe data is adapted from [HowToCook](https://github.com/Anduin2017/HowToCook). Design inspiration came from [TheGodOfCookery / 食神](https://github.com/SmartFlowAI/TheGodOfCookery). This repository is licensed under the [MIT License](LICENSE).
