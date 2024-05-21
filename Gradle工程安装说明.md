## 1. 配置maven镜像地址
打开工程根目录的`build.gradle.kts`文件，修改`repositories`信息
```kotlin
repositories {
    mavenCentral()
    maven("https://raw.githubusercontent.com/D10NGYANG/maven-repo/main/repository")
}
```

## 2. 添加依赖
打开工程根目录的`build.gradle.kts`文件，修改`dependencies`信息
```kotlin
dependencies {
    // 通用计算工具(跨平台版本)，可以使用最新版本号替换动态版本号+
    implementation("com.github.D10NGYANG:DLCommonUtil:+")
    // JSON序列化
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.6.3")
    // 协程
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.8.1")
    // 可选，时间工具，如果使用了LogIt类则需要
    implementation("org.jetbrains.kotlinx:kotlinx-datetime:0.6.0")
}