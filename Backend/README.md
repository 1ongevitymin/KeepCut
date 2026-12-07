### 백엔드 (FastAPI) 실행 방법

KeepCut의 사용자, 구독, 분석 API를 제공하는 서버입니다. PostgreSQL, Redis와 함께 실행합니다.
**Docker Compose** 또는 **Kubernetes(minikube)** 중 하나를 선택하세요.

**1. 사전 준비**
- Docker Desktop (실행 중이어야 합니다)
- Kubernetes로 실행할 경우: minikube, kubectl

**2. Firebase 비공개 키 배치**

Firebase 콘솔의 프로젝트 설정 → 서비스 계정에서 새 비공개 키를 받아 `Backend/service_account_key.json`으로 저장합니다.
- 이 파일은 git에 올라가지 않습니다(`.gitignore`).
- 현재 Docker 이미지를 빌드하면 이 파일도 이미지에 복사되므로, 빌드한 이미지를 외부 저장소에 올리지 마세요.

**3. Docker Compose로 실행**

`Backend` 폴더에 `.env` 파일을 만듭니다.
```
POSTGRES_USER=devuser
POSTGRES_PASSWORD=비밀번호
POSTGRES_DB=devdb
POSTGRES_PORT=5432
```
- `POSTGRES_PORT`는 서버가 DB에 접속할 때도 사용하므로 `5432`를 유지하세요.

```bash
cd KeepCut/Backend
docker compose up --build
```
- 서버는 `8000` 포트로 실행됩니다.
- 테이블과 분류 데이터(OTT, Music, Contents, AI, LifeStyle)는 서버가 시작할 때 자동으로 만듭니다.
- DB를 처음 초기화할 때는 테이블이 생기기 전에 `init-db`의 SQL이 실행되어 DB 컨테이너가 한 번 재시작될 수 있습니다.

**4. Kubernetes(minikube)로 실행**

`Backend` 폴더에서 순서대로 실행합니다.
```bash
minikube start --driver=docker
docker build -t fastapi-app:local .
minikube image load fastapi-app:local

kubectl create secret generic firebase-key-secret --from-file=service_account_key.json
kubectl create secret generic postgres-secret --from-literal=POSTGRES_USER=postgres --from-literal=POSTGRES_PASSWORD=비밀번호

kubectl apply -f k8s/
kubectl get pods -w          # 모두 Running이 되면 Ctrl + C
minikube service backend-service --url
```
- minikube는 Docker Desktop과 이미지를 따로 관리하므로 `image load`가 필요합니다.
- 마지막 명령이 출력한 주소로 접속합니다. Docker 드라이버를 쓰는 Windows, macOS에서는 이 터미널을 열어 두어야 합니다.
- Docker Desktop의 Kubernetes를 쓰는 방법은 [README-K8S.md](README-K8S.md)를 참고하세요.

문제가 있으면 아래 명령으로 확인합니다.
```bash
kubectl logs deployment/backend-deployment
kubectl describe pod <pod-name>
```

**5. 확인**
아래 주소는 Docker Compose 기준입니다. minikube는 위에서 출력한 주소로 바꾸세요.
- 서버 상태: http://localhost:8000/health
- Swagger UI: http://localhost:8000/docs
- 사용자별 API는 `Authorization: Bearer <Firebase ID 토큰>` 헤더가 필요합니다.

**테스트**

서버를 실행한 상태에서 다른 터미널로 실행합니다. `BACKEND_URL`을 지정하지 않으면 `8080` 포트로 접속하므로 꼭 설정하세요.
```bash
pip install pytest requests

# Windows (PowerShell)
$env:BACKEND_URL="http://localhost:8000"
# macOS/Linux
export BACKEND_URL="http://localhost:8000"

pytest test/test_api.py -v
```

**CI (GitHub Actions)**

| 워크플로 | 하는 일 |
| --- | --- |
| `docker_build_test.yml` | 백엔드 Docker 이미지 빌드 |
| `backend_api_test.yml` | minikube에 배포한 뒤 API 테스트. 저장소 Secret `FIREBASE_SERVICE_ACCOUNT_KEY` 필요 |
