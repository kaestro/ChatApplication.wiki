Azure CLI를 통해 다음과 같은 명령으로 애플리케이션을 생성하려고 하는 중이다

az webapp create --resource-group ChatApplicationGroup --plan ASP-ChatApplicationgroup-9781 --name Purmir --multicontainer-config-type COMPOSE --multicontainer-config-file ./docker-compose.yml

현재 문제가 되는 지점은 docker-compose.yml에 정의된 main_server 이미지가 로컬에 있고 이를 docker-hub 혹은 acr에 업로드해야하는데, 인증부분에서 문제를 겪고 있다.

자세한 것은 [다음 링크](az webapp create --resource-group ChatApplicationGroup --plan ASP-ChatApplicationgroup-9781 --name Purmir --multicontainer-config-type COMPOSE --multicontainer-config-file ./docker-compose.yml) 참조