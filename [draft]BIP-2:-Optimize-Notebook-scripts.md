## 背景
目前 notebook 脚本不够完善，用户在使用时存在以下问题：
- 没有进行环境检查，包括 jvm、mysql、Byzer-lang 和可能存在的 redis
- 程序运行参数写死，如果需要改动必须更改脚本，引入了额外的问题
- 用户在 notebook 运行前必须手动创建数据库
- 日志信息不够清晰
## 预期收益
优化 notebook 脚本，达成如下结果：
- 启动时进行环境检查
- 读取配置文件中的启动参数
- 自动创建数据库
- 输出不同级别的日志
## 使用介绍
打包后，项目目录结构如下：
```
Byzer-Notebook-{version}
├── CHANGELOG.md
├── VERSION
├── bin
│   ├── bootstrap.sh
│   ├── check-env.sh
│   ├── get-properties.sh
│   └── notebook.sh
├── commit_SHA1
├── commit_SHA1.frontend
├── conf
│   └── notebook.properties
├── logs
│   ├── access_log.log
│   ├── notebook.error
│   ├── notebook.log
│   └── notebook.out
├── notebook-console.jar
└── sample
```
