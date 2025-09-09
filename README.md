# k8s-and-cicd-practice

1. 기본 개념 잡기 (이론 최소화)

쿠버네티스를 배우려면 너무 많은 이론을 한 번에 집어넣으면 금방 지쳐요.
우선 꼭 필요한 키워드만 이해하세요:

Pod: 컨테이너가 도는 최소 단위

Deployment: Pod를 관리하는 방식

Service: 네트워크 접근 (ClusterIP, NodePort, LoadBalancer)

ConfigMap / Secret: 환경 설정 관리

Ingress: 외부 트래픽 진입점

Namespace: 리소스 구분

👉 이 정도만 이해해도 로컬에서 쿠버네티스 앱 배포까지 가능합니다.

2. 로컬에서 실습하기 (빠른 체득)

쿠버네티스는 직접 배포하고 깨지는 경험이 제일 빠른 학습법이에요.
Mac 환경이라면:

Minikube: 가장 단순, 학습용

Kind (Kubernetes in Docker): 가볍고 빠름, 개발환경에 적합

Rancher Desktop: GUI 지원, 설치 간단

👉 저는 Kind 추천합니다. Docker만 있으면 바로 실행 가능해요.

brew install kind
kind create cluster
kubectl cluster-info


여기서 바로 Pod, Deployment, Service 만들어보는 게 핵심 🚀

3. 공식 튜토리얼 & 실습 플랫폼 활용

쿠버네티스 공식 문서
 → 짧은 튜토리얼 제공

Katacoda
 (무료, 웹 터미널 제공)

Play with Kubernetes
 → 브라우저에서 바로 클러스터 체험 가능

👉 별도의 환경 세팅 없이 바로 실습 가능하니, 빠르게 감 잡을 때 유용합니다.

4. 실제 프로젝트 따라하기

단순 Pod 배포만 해서는 감이 안 와요. 작게라도 서비스를 구성해보는 게 중요합니다. 예를 들어:

Nginx + Spring Boot + MySQL 세트 올려보기

Ingress Controller 붙여서 도메인 연결

ConfigMap/Secret으로 DB 접속 정보 분리

👉 이렇게 하면 쿠버네티스가 "추상적인 개념"에서 "내 프로젝트를 돌려주는 시스템"으로 와닿습니다.

5. CI/CD와 모니터링 맛보기

기본이 익숙해졌다면:

GitHub Actions → GKE/EKS 배포

Helm Chart로 배포 관리

Prometheus + Grafana로 모니터링

👉 운영에 가까운 흐름을 경험하면서 "왜 쿠버네티스를 쓰는지" 명확하게 이해할 수 있어요.

✅ 추천 학습 순서 요약

핵심 개념 이해 (Pod, Deployment, Service, Ingress)

로컬 클러스터 설치 (Kind/Minikube) → kubectl apply 연습

Katacoda 같은 온라인 실습으로 개념 보강

작은 서비스 직접 배포해보기

CI/CD & 모니터링 확장
