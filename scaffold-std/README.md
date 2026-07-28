# ddd-scaffold-std - DDD 脚手架

## 1. 本地构建

```shell
mvn clean install
```

- 在 IntelliJ IDEA 中执行该命令，会将脚手架安装到本地 Maven 仓库。

## 2. Maven Central 上传包

```shell
mvn clean install net.nicoulaj.maven.plugins:checksum-maven-plugin:1.10:artifacts
cd target
release_dir=central-bundle/io/github/quinlanxie/ddd-scaffold-std/1.0
mkdir -p "$release_dir"
pom=ddd-scaffold-std-1.0.pom
md5 -q "$pom" > "$pom.md5"
shasum -a 1 "$pom" | awk '{print $1}' > "$pom.sha1"
for artifact in ddd-scaffold-std-1.0.pom ddd-scaffold-std-1.0.jar ddd-scaffold-std-1.0-sources.jar; do
    cp "$artifact" "$artifact.asc" "$release_dir"
    if [ "$artifact" != "$pom" ]; then
        cp "$artifact.md5" "$artifact.sha1" "$release_dir"
    fi
done
cp "$pom.md5" "$pom.sha1" "$release_dir"
(cd central-bundle && zip -r ../bundle.zip io)
```

- 上传 Maven Central 时选择生成的 `target/bundle.zip`。其中的校验文件仅包含纯十六进制摘要。

## 3. 本地 Maven 仓库

```shell
/Users/xiekunlin/.m2/repository
```

- 将该 repository 路径配置为 IntelliJ IDEA 创建 Maven 工程时使用的本地仓库。
