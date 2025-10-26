# psmdb-practice

## kind로 클러스터 생성
```
cd kind
kind create cluster --name 1.32 --config cluster.yaml
```

## operator 설치
```
cd helm
helm install psmdb-operator charts/psmdb-operator -f values/psmdb-operator/values.yaml
```

## mongodb cluster 설치
```
cd helm
helm install cluster-1 charts/psmdb-db -f values/psmdb-db/values.yaml
```

## mongodb shell 접속
```
kubectl exec -it cluster-1-psmdb-db-rs0-0 -- mongosh "mongodb://clusterAdmin:ShdEOvY3nSLB1LXElmr@localhost:27017/admin"
```

## mongosh 쉘 명령어 기록
```
// 레플리카셋 상태 확인
rs.status()

// members 항목만 출력 (기본적으로 javascript 문법을 따라가는 것으로 기억)
rs.status().members

// hidden인지 아닌지 확인
rs.conf().members

// database 생성
use employ
```

## 임시 데이터 insert (mongosh 에 접속한 상태에서 붙여넣기 후 엔터)
```
kubectl exec -it cluster-1-psmdb-db-rs0-0 -- mongosh "mongodb://databaseAdmin:itUSHr20UuUo2M4Ih@localhost:27017/admin"
use employ
db.employees.insert({"name": "abc"})

db.employees.findOne()
{ _id: ObjectId('68fdd064f2d4161963248378'), name: 'abc' }
```