# Logging Stack (EFK: Elasticsearch + Fluent Bit + Kibana)

이 디렉토리는 Kubernetes 클러스터의 로그 수집 및 분석을 위한 EFK 스택 설정을 포함합니다.

## 아키텍처

```
┌──────────────────────────────────────────────────────┐
│  Kubernetes Cluster (nks-infrastructure namespace)  │
│                                                      │
│  ┌────────────┐    ┌──────────────┐   ┌─────────┐ │
│  │ Fluent Bit │───▶│ Elasticsearch│◀──│ Kibana  │ │
│  │ DaemonSet  │    │  StatefulSet │   │  Deploy │ │
│  │ (각 노드)   │    │  (3 replicas)│   │         │ │
│  └────────────┘    └──────────────┘   └─────────┘ │
│        │                   │                │      │
│  컨테이너 로그          인덱싱/저장         시각화    │
└──────────────────────────────────────────────────────┘
```

## 구성 요소

### 1. Elasticsearch (StatefulSet)
- **역할**: 로그 데이터 저장 및 인덱싱
- **Replicas**: 3 (고가용성)
- **버전**: 8.11.3
- **스토리지**: 각 Pod당 10Gi PersistentVolume
- **리소스**:
  - Requests: CPU 500m, Memory 2Gi
  - Limits: CPU 1000m, Memory 3Gi
- **서비스**:
  - `elasticsearch`: Headless Service (StatefulSet 내부 통신)
  - `elasticsearch-client`: ClusterIP Service (외부 접근)

### 2. Kibana (Deployment)
- **역할**: 로그 데이터 시각화 및 검색 UI
- **Replicas**: 1
- **버전**: 8.11.3
- **리소스**:
  - Requests: CPU 200m, Memory 512Mi
  - Limits: CPU 500m, Memory 1Gi
- **서비스**: LoadBalancer (외부 접근)
- **접속**: `http://<LoadBalancer-IP>:5601`

### 3. Fluent Bit (DaemonSet)
- **역할**: 각 노드의 컨테이너 로그 수집 및 Elasticsearch 전송
- **버전**: 3.0.7
- **실행 위치**: 모든 노드 (DaemonSet)
- **리소스**:
  - Requests: CPU 100m, Memory 128Mi
  - Limits: CPU 500m, Memory 256Mi
- **수집 대상**:
  - 컨테이너 로그: `/var/log/containers/*.log`
  - kubelet 로그: systemd journal

## 배포 방법

### 방법 1: ArgoCD 사용 (권장)

1. ArgoCD Application 배포:
```bash
kubectl apply -f k8s/argocd/logging-application.yaml
```

2. ArgoCD에서 동기화 확인:
```bash
kubectl get application -n argocd logging-stack
```

3. 자동으로 모든 리소스가 `nks-infrastructure` namespace에 배포됩니다.

### 방법 2: kubectl 직접 사용

1. Namespace 확인 (이미 존재):
```bash
kubectl get namespace nks-infrastructure
```

2. 순서대로 배포:
```bash
# Elasticsearch 배포
kubectl apply -f k8s/logging/elasticsearch.yaml

# Elasticsearch가 Ready 상태가 될 때까지 대기 (약 2-3분)
kubectl wait --for=condition=ready pod -l app=elasticsearch -n nks-infrastructure --timeout=300s

# Kibana 배포
kubectl apply -f k8s/logging/kibana.yaml

# Fluent Bit RBAC 설정
kubectl apply -f k8s/logging/fluentbit-rbac.yaml

# Fluent Bit ConfigMap
kubectl apply -f k8s/logging/fluentbit-configmap.yaml

# Fluent Bit DaemonSet
kubectl apply -f k8s/logging/fluentbit-daemonset.yaml
```

## 검증 방법

### 1. Pod 상태 확인
```bash
# 모든 로깅 스택 Pod 확인
kubectl get pods -n nks-infrastructure -l app=elasticsearch
kubectl get pods -n nks-infrastructure -l app=kibana
kubectl get pods -n nks-infrastructure -l app=fluent-bit

# 모든 Pod이 Running 상태인지 확인
kubectl get pods -n nks-infrastructure
```

예상 출력:
```
NAME                       READY   STATUS    RESTARTS   AGE
elasticsearch-0            1/1     Running   0          5m
elasticsearch-1            1/1     Running   0          4m
elasticsearch-2            1/1     Running   0          3m
kibana-xxxxxxxxxx-xxxxx    1/1     Running   0          3m
fluent-bit-xxxxx           1/1     Running   0          2m
fluent-bit-yyyyy           1/1     Running   0          2m
fluent-bit-zzzzz           1/1     Running   0          2m
```

### 2. Elasticsearch 클러스터 상태 확인
```bash
# Elasticsearch 클러스터 health 확인
kubectl exec -n nks-infrastructure elasticsearch-0 -- curl -s http://localhost:9200/_cluster/health?pretty

# 인덱스 확인
kubectl exec -n nks-infrastructure elasticsearch-0 -- curl -s http://localhost:9200/_cat/indices?v
```

예상 출력 (health):
```json
{
  "cluster_name" : "nks-logs",
  "status" : "green",
  "number_of_nodes" : 3,
  "active_primary_shards" : 5,
  "active_shards" : 10
}
```

### 3. Kibana 접속 확인
```bash
# Kibana Service의 External IP 확인
kubectl get svc -n nks-infrastructure kibana

# 브라우저에서 접속
# http://<EXTERNAL-IP>:5601
```

### 4. Fluent Bit 로그 수집 확인
```bash
# Fluent Bit Pod의 로그 확인
kubectl logs -n nks-infrastructure -l app=fluent-bit --tail=50

# Fluent Bit health endpoint 확인
kubectl exec -n nks-infrastructure <fluent-bit-pod-name> -- curl -s http://localhost:2020/api/v1/health
```

### 5. 실제 로그 확인

1. Kibana 웹 UI 접속 (`http://<EXTERNAL-IP>:5601`)

2. Stack Management → Index Patterns → Create index pattern
   - Index pattern name: `kube-logs-*`
   - Time field: `@timestamp`

3. Discover 메뉴에서 로그 검색
   - 네임스페이스별 필터: `k8s_namespace_name : "nks-newsfeed"`
   - Pod별 필터: `k8s_pod_name : "your-pod-name"`
   - 로그 레벨 필터: `level : "ERROR"`

### 6. 테스트 로그 생성
```bash
# 테스트용 Pod 생성 및 로그 출력
kubectl run test-logger --image=busybox --restart=Never -n nks-newsfeed -- sh -c "while true; do echo 'Test log from nks-newsfeed namespace'; sleep 5; done"

# 1-2분 후 Kibana에서 "Test log from nks-newsfeed namespace" 검색
```

## 로그 보존 정책

현재 설정에서는 Elasticsearch의 기본 보존 정책을 사용합니다. 프로덕션 환경에서는 ILM(Index Lifecycle Management) 정책을 설정하여 오래된 로그를 자동으로 삭제하는 것을 권장합니다.

### ILM 정책 설정 예시
```bash
kubectl exec -n nks-infrastructure elasticsearch-0 -- curl -X PUT "localhost:9200/_ilm/policy/logs-policy?pretty" -H 'Content-Type: application/json' -d'
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "50GB",
            "max_age": "7d"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}'
```

## 트러블슈팅

### Elasticsearch Pod이 시작되지 않는 경우

**증상**: Elasticsearch Pod이 `CrashLoopBackOff` 상태

**원인**: `vm.max_map_count` 설정 부족

**해결방법**:
```bash
# 각 워커 노드에서 실행
sudo sysctl -w vm.max_map_count=262144

# 영구 적용
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### Fluent Bit이 로그를 수집하지 못하는 경우

**증상**: Kibana에 로그가 표시되지 않음

**확인 방법**:
```bash
# Fluent Bit 로그 확인
kubectl logs -n nks-infrastructure -l app=fluent-bit --tail=100

# Elasticsearch 연결 확인
kubectl exec -n nks-infrastructure <fluent-bit-pod> -- curl -v http://elasticsearch-client:9200
```

**일반적인 원인**:
1. Elasticsearch가 아직 준비되지 않음 → Elasticsearch Pod 상태 확인
2. 네트워크 정책 문제 → Service 및 endpoint 확인
3. ConfigMap 설정 오류 → ConfigMap 내용 확인

### 디스크 공간 부족

**증상**: Elasticsearch가 read-only 모드로 전환

**확인**:
```bash
kubectl exec -n nks-infrastructure elasticsearch-0 -- curl -s "localhost:9200/_cluster/allocation/explain?pretty"
```

**해결방법**:
```bash
# 오래된 인덱스 삭제
kubectl exec -n nks-infrastructure elasticsearch-0 -- curl -X DELETE "localhost:9200/kube-logs-2024.01.01"

# 또는 PVC 크기 증가 (StatefulSet spec 수정)
```

## 성능 튜닝

### Elasticsearch JVM 힙 크기 조정
`elasticsearch.yaml`의 `ES_JAVA_OPTS` 환경변수 수정:
```yaml
- name: ES_JAVA_OPTS
  value: "-Xms2g -Xmx2g"  # 물리 메모리의 50%로 설정
```

### Fluent Bit 버퍼 크기 조정
로그 양이 많은 경우 `fluentbit-configmap.yaml` 수정:
```
[INPUT]
    Name tail
    Path /var/log/containers/*.log
    Mem_Buf_Limit 10MB  # 기본 5MB에서 증가
```

## 보안 고려사항

현재 설정은 개발/테스트 환경을 위한 것으로, 프로덕션 환경에서는 다음을 고려해야 합니다:

1. **Elasticsearch 보안 활성화**:
   - X-Pack Security 활성화
   - TLS/SSL 설정
   - 사용자 인증 및 권한 관리

2. **Kibana 접근 제어**:
   - RBAC 설정
   - 인증 메커니즘 추가 (LDAP, SAML 등)
   - LoadBalancer 대신 Ingress 사용

3. **네트워크 정책**:
   - NetworkPolicy를 사용한 Pod 간 통신 제한

## 참고 자료

- [Elasticsearch Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Kibana Documentation](https://www.elastic.co/guide/en/kibana/current/index.html)
- [Fluent Bit Documentation](https://docs.fluentbit.io/manual/)
- [Fluent Bit Kubernetes Filter](https://docs.fluentbit.io/manual/pipeline/filters/kubernetes)
