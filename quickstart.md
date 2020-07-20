## 安装pauth服务
```
git clone https://github.com/ppdaicorp/pauth.git
cd pauth/auth-server
```
把src/main/resources/init.sql和src/main/resources/data.sql导入到MySQL中

修改src/main/resources/application.properties中的数据配置：spring.datasource.url，spring.datasource.spring.datasource.username，spring.datasource.password

打包和执行
```
mvn clean package -DskipTests
java -jar pauth.jar
```
正常启动后，pauth服务在8090端口

## 安装atlas服务
```
git clone https://github.com/ppdaicorp/atlas.git
```
把src/main/resources/atlas.sql导入到MySQL中

修改src/main/resources/application.properties中的数据配置：spring.datasource.url，spring.datasource.spring.datasource.username，spring.datasource.password

打包和执行
```
mvn clean package -DskipTests
java -jar atlas.jar
```
正常启动后，atlas服务在8081端口