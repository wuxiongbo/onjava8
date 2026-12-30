# AGENTS.md

本文件为 AI 编码代理提供本仓库的工作约定。修改代码前请先阅读。

## 项目概览

- 《On Java 8》（Bruce Eckel）示例代码仓库（中文注释/练习版）。
- 整个仓库是一个 Gradle Java 项目；`arrays`、`collections`、`concurrent`、`generics`、`streams` 等只是 `src/main/java` 下的主题包，不再是 Gradle 子项目或源码根。
- `onjava` 是公共工具包。
- Java 主源码集中放在 `src/main/java/<topic>/`，所有文件都声明与实际目录一致的包名；例如 `src/main/java/arrays/ArrayOfGenericType.java` 使用 `package arrays;`。
- 单元测试位于 `src/test/java/<topic>/`，JMH 基准位于 `src/jmh/java/<topic>/`，资源位于 `src/main/resources/`。
- 数据文件、脚本、图表和其他非 Java 资料也随主题放在 `src/main/java/<topic>/` 中。
- 共享构建脚本位于 `gradle/`，根目录的 `build.gradle` 负责引入。

## 环境与构建

- 目标语言级别：**Java 21**（通过 Gradle Java toolchain 固定为 21）。
- 构建工具：Gradle Wrapper **9.9.4**。Gradle、编译和运行统一使用 JDK 21。

常用命令：

```bash
./gradlew compileJava                  # 编译主源码
./gradlew compileTestJava              # 编译测试源码
./gradlew test                         # 运行全部测试
./gradlew checkstyleMain               # 代码风格检查（不阻断构建）
```

- `settings.gradle` 不注册子项目，仓库和插件仓库统一在其中配置，依赖使用 Maven Central。
- 公共依赖（logback、guava、slf4j、xom）在 `gradle/java.gradle`；测试使用 JUnit 5（`gradle/junit-jupiter.gradle`）；JMH 使用新版 `me.champeau.jmh` 插件（`gradle/jmh.gradle`）。
- 新依赖使用 `implementation`、`testImplementation`、`runtimeOnly`、`compileOnly` 等现代 Gradle 配置，不使用已移除的 `compile`、`testCompile` 或 `jcenter()`。
- `build/`、`out/`、`dist/` 等生成目录不要提交。

## 代码约定

- 示例默认保持原书的传统写法；新增代码以 JDK 21 toolchain 编译通过为准。
- 保留文件头注释：

```java
// <module>/<FileName>.java
// (c)2021 MindView LLC: see Copyright.txt
// We make no guarantees that this code is fit for any purpose.
// Visit http://OnJava8.com for more book information.
```

- 保留书中的标记注释，例如 `//-`（原书中被注释掉的代码）和 `// error:` 等，不要擅自启用、删除或改写。
- 示例应尽量自包含、简洁，与所在章节风格一致，不引入新框架或额外依赖。
- 测试使用 JUnit 5（`org.junit.jupiter.api.*`），放在 `src/test/java/<topic>/`，类名以 `Test`/`Tests` 结尾。
- 风格规则见 `checkstyle.xml`（约 4 空格缩进，无 Tab，无行尾空格，避免未使用/冗余 import）。Checkstyle 配置了 `ignoreFailures = true`，但新增代码应尽量遵守。
- 修改示例后，至少运行 `./gradlew compileJava` 或 `./gradlew test` 进行验证。

## 注意事项

- 除非任务明确要求，不要升级 Gradle Wrapper、Java 版本或整体构建配置。
- 新增依赖请修改根目录的 Gradle 配置，不要在示例代码目录中随意加仓库或版本号。
- 中文注释和中文提交信息是可以接受的。
- 仓库内的 `OnJava8_Zh_latest.pdf`、`README.md`、`Copyright.txt` 等文档一般无需改动。
