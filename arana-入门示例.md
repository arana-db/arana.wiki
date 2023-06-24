## 1、下载 arana 代码
```
git clone https://github.com/arana-db/arana
```

## 2、进入 arana 项目目录，通过 docker 启动一个 mysql docker

**提示**：如果使用苹果arm架构(M1,M2等)，需要在docker-compose.yaml的mysql下添加一行，因为没有支持苹果arm架构(M1,M2等)的镜像，所以需要使用x86架构的镜像。
![image](https://github.com/arana-db/arana/assets/5917359/2a9da79f-72a8-4f65-9c09-c4e2614607a1)

```
docker compose up -d
```

## 3、启动 arana

![image](https://github.com/arana-db/arana/assets/5917359/fc97b771-0f5f-459d-8bb1-ce8e8746945e)

注意 go 版本是 1.16

## 4、在本机 /etc/hosts 添加下面一行，配置 mysql 目标机器地址
```
127.0.0.1       arana-mysql
```

## 5、使用 mysql 命令行测试 arana

```
mysql -h127.0.0.1 -P13306 -uarana -p123456
```
![image](https://github.com/arana-db/arana/assets/5917359/7ca56491-556c-4426-b291-184718cec169)
