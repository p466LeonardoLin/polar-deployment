# Kubernetes notes

## What runs in the cluster
minikube cluster `polar` (docker driver). PostgreSQL, Catalog Service, later Redis, Edge
Service and Keycloak, each as a Deployment plus a ClusterIP Service. Services give Pods a
stable name and load-balance across them (server-side service discovery).

## Probes
- Readiness probe (`/actuator/health/readiness`): is this Pod ready for traffic? If it fails,
  the Pod is removed from the Service endpoints but NOT restarted.
- Liveness probe (`/actuator/health/liveness`): is the process stuck? If it fails, Kubernetes
  restarts the container.

## Graceful shutdown
On delete, Kubernetes runs the preStop hook (`sleep 5`) so that the Pod is removed from the
Service endpoints before the app stops getting SIGTERM. Then Spring finishes in-flight
requests (up to 15 s, `timeout-per-shutdown-phase`) and exits. So rolling updates and
scale-downs do not drop requests.

## Scaling and self-healing
A Deployment keeps the desired number of replicas. I set replicas to 2, deleted one Pod,
and the ReplicaSet created a replacement at once. The evidence is below.


### Two replicas running
```
$ kubectl get pods -l app=catalog-service
NAME                               READY   STATUS    RESTARTS      AGE
catalog-service-598bcd4844-jsl7b   1/1     Running   3 (59m ago)   145m
catalog-service-598bcd4844-w565r   1/1     Running   4 (59m ago)   151m
```

### Service endpoints (both Pod IPs)
```
$ kubectl get endpoints catalog-service 2>/dev/null
NAME              ENDPOINTS                           AGE
catalog-service   10.244.0.11:9001,10.244.0.12:9001   2d10h
```

### After deleting one Pod: the Deployment created a replacement
```
$ kubectl get pods -l app=catalog-service
NAME                               READY   STATUS    RESTARTS      AGE
catalog-service-598bcd4844-w2j7h   1/1     Running   0             9m12s
catalog-service-598bcd4844-w565r   1/1     Running   4 (71m ago)   163m
```

### Deployment events
```
$ kubectl describe deployment catalog-service | tail -12
    Mounts:                    <none>
  Volumes:                     <none>
  Node-Selectors:              <none>
  Tolerations:                 <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Progressing    True    NewReplicaSetAvailable
  Available      True    MinimumReplicasAvailable
OldReplicaSets:  catalog-service-6696fcc485 (0/0 replicas created), catalog-service-5d5bfdd49c (0/0 replicas created)
NewReplicaSet:   catalog-service-598bcd4844 (2/2 replicas created)
Events:          <none>
```

## Circuit breaker experiment (edge-service)
Catalog stopped, 21 requests sent through the edge: every answer is the fallback (200 with empty body);
after enough failures the breaker goes CLOSED -> OPEN and calls are rejected immediately without waiting for timeouts.

Paste 3 or 4 representative log lines from the edge here:
