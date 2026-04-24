
## install

https://medium.com/blueeast/environment-setup-for-development-in-typescript-20f98206edea



## source

https://www.jianshu.com/p/f311a3a155ff


## 常用 npm 命令

- npm install / npm i
  - 在当前项目目录安装 package.json 中的依赖
- npm install <包名> / npm i <包名>
  - 安装新的依赖，并写入 package.json（默认为 dependencies）
- npm install <包名> --save-dev
  - 安装开发依赖到 devDependencies
- npm ci
  - 基于 package-lock.json 精准重装，适合 CI/持续集成
- npm update
  - 更新依赖到符合语义版本范围的最新版本
- npm uninstall <包名> / npm remove <包名>
  - 卸载依赖
- npm run <script>
  - 运行 package.json 中 scripts 定义的命令，比如 npm run dev
- npm init
  - 初始化新项目
- npm audit
  - 安全审计依赖
- npm outdated
  - 检查依赖是否有可用更新
- npm ls
  - 显示当前项目依赖树

```
miles@miless-Mac-mini TEXTURE-PIPELINE-TESTER % npm ls
phantom-bottle@0.1.0 /Users/miles/git/TEXTURE-PIPELINE-TESTER
├── @emnapi/core@1.8.1 extraneous
├── @emnapi/runtime@1.8.1 extraneous
├── @emnapi/wasi-threads@1.1.0 extraneous
├── @napi-rs/wasm-runtime@0.2.12 extraneous
├── @react-three/drei@10.7.7
├── @react-three/fiber@9.5.0
├── @tailwindcss/postcss@4.2.1
├── @tybys/wasm-util@0.10.1 extraneous
├── @types/node@20.19.37
├── @types/react-dom@19.2.3
├── @types/react@19.2.14
├── eslint-config-next@16.1.6
├── eslint@9.39.4
├── next@16.1.6
├── react-dom@19.2.3
├── react@19.2.3
├── tailwindcss@4.2.1
├── three@0.183.2
```

at :   scoped package


