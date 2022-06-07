# 1주차
## Docker Redis

1. **Redis 이미지 다운로드**

```bash
docker image pull redis 
```

> redis 뒤에 버전을 명시해주지 않으면 자동으로 최신 버전을 다운로드 합니다.
> 

> redis는 기본적으로 6379 포트를 사용합니다. Dockerfile에서 EXPOSE 6379
> 

## **Docker network 구성**

> 지금 상태로 run해도 되지만, redis-cli도 같이 구동하여 통신해야하므로 
2개의 컨테이너를 실행하여야하며,
생성된 두개의 컨테이너의 연결을 위하여 docker network 구성을 해야합니다.
> 

1. 네트워크 생성 및 확인

```bash
## redis-net 이라는 이름으로 네트워크 생성

docker network create redis-net

# 생성된 docker network 확인

docker network ls
```

![image](https://user-images.githubusercontent.com/86584999/172357146-dc6bfe6b-c776-44de-a5b4-163037593834.png)

1. redis-server 이름을 가진 컨테이너를 만들고, 포트는 6379, redis-net 브리지 사용

```bash
docker run --name redis-server -p 6379:6379 
--network redis-net -d redis redis-server
--appendonly yes
```

1. redis-cli 로 실행한 redis-server 에 접속하기

```bash
docker run -it --network redis-net --rm redis redis-cli -h redis-server

# --rm 기존 컨테이너가 존재하면 삭제하고 다시 실행
# 해당 컨테이너에서 나가고싶으면 Ctrl+p , Ctrl+q 를 차례로 누르면됩니다(윈도우,맥북 동일)
```

![image](https://user-images.githubusercontent.com/86584999/172357249-1d16fedd-4002-404f-b884-6d50b80f0d78.png)


## Redis 사용

```bash
# 데이터 저장) set key value
$ 127.0.0.1:6379> set 1 "wonuk"
OK

# 데이터 검색) get key
$ 127.0.0.1:6379> get 1
"wonuk"

# 데이터 변경) rename key value
$ 127.0.0.1:6379> rename 1 "hwang"
OK
$ 127.0.0.1:6379> get 1
"hwang"

# 저장된 모든 키를 검색) key [command]
$ 127.0.0.1:6379> keys *
1) "hwang"

# 저장된 키중 랜덤 검색) randomkey
$ 127.0.0.1:6379> randomkey
"1"

# 검색하려는 키가 존재하는지 확인) exists key
$ 127.0.0.1:6379> exists 1
(integer) 1   #값이 존재시
$ 127.0.0.1:6379> exists 2
(integer) 0   #값이 존재하지 않을시

# 검색하려는 key의 value 길이) strlen key
$ 127.0.0.1:6379> strlen 1
(integer) 5

# 현재 저장되어 있는 모든 key를 삭제할 때) flushall
$ 127.0.0.1:6379> flushall
OK
$ 127.0.0.1:6379> keys *
(empty list or set)
```
