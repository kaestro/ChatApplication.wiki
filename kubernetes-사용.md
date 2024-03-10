로컬 환경에서 kubernetes를 현재 작성된 aks-chatapplication.yaml을 통해 띄우고 내릴 수 있다.

다음의 명령어를 사용하면 된다.

```sh
kubectl apply -f aks-chatapplication.yaml
```

```sh
kubectl delete -f aks-chatapplication.yaml
```

대시보드는 다음과 같이 하면 된다하는데, 아직 상세한 것은 확인해야함.

```sh
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0/aio/deploy/recommended.yaml
```