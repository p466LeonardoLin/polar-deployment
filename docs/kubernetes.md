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

### Catalog scaled to 0: the edge answers the fallback (empty 200)
```
$ curl -s -o /dev/null -w '%{http_code}' localhost:9000/books
200```

### Catalog back to 1: books again
```
$ curl -s localhost:9000/books | head -c 200
[{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.89374```

## Rate limiting (edge-service)
Token bucket per key: 10 tokens/s, burst 20, state in Redis (keys request_rate_limiter.{catalog-route.anonymous}.tokens / .timestamp). Checked on Kubernetes below.


### Burst of 100 simultaneous requests through the edge (429 = rate limited)
```
$ curl -s -Z --parallel-max 100 -o /dev/null -w '%{http_code}
' localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books localhost:9000/books  | sort | uniq -c
  17 200
  27 500
  14 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]200
   3 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}][{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]200
   1 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}][{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}][{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]200
   1 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}][{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}][{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]{"timestamp":"2026-12-02T18:17:34.460+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"56a697fa-1075"}200
   1 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}][{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}][{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]{"timestamp":"2026-12-02T18:17:35.490+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"c813bab1-1086"}{"timestamp":"2026-12-02T18:17:34.773+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"bcdd0f70-1083"}200
   1 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}][{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]{"timestamp":"2026-12-02T18:17:34.932+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"faede7dd-1084"}500
   1 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]{"timestamp":"2026-12-02T18:17:31.078+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"a8718a89-1042"}500
   1 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]{"timestamp":"2026-12-02T18:17:33.979+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"9fe89c1d-1067"}500
   1 [{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]{"timestamp":"2026-12-02T18:17:34.273+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"c31bfbfe-1049"}{"timestamp":"2026-12-02T18:17:34.390+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"c00cd478-1072"}{"timestamp":"2026-12-02T18:17:34.222+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"2dc9737d-1052"}500
   1 {"timestamp":"2026-12-02T18:17:28.790+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"9bd550f9-1000"}500
   1 {"timestamp":"2026-12-02T18:17:29.062+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"5ae35839-996"}500
   1 {"timestamp":"2026-12-02T18:17:29.283+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"98a7660d-1003"}500
   1 {"timestamp":"2026-12-02T18:17:29.349+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"214ec396-1009"}500
   1 {"timestamp":"2026-12-02T18:17:29.413+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"ea76874e-1002"}500
   1 {"timestamp":"2026-12-02T18:17:29.478+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"21e6c255-994"}{"timestamp":"2026-12-02T18:17:31.010+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"57d09d30-1032"}{"timestamp":"2026-12-02T18:17:28.403+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"a42f5200-1006"}{"timestamp":"2026-12-02T18:17:28.577+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"2c858480-1001"}500
   1 {"timestamp":"2026-12-02T18:17:30.344+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"f038c88f-1025"}{"timestamp":"2026-12-02T18:17:29.292+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"1a59ebe9-995"}{"timestamp":"2026-12-02T18:17:30.979+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"8e7a4e89-1039"}{"timestamp":"2026-12-02T18:17:29.293+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"45ff52ce-999"}{"timestamp":"2026-12-02T18:17:30.917+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"92102bb7-1036"}500
   1 {"timestamp":"2026-12-02T18:17:30.413+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"4a021281-1031"}500
   1 {"timestamp":"2026-12-02T18:17:30.519+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"4fd6876a-1035"}{"timestamp":"2026-12-02T18:17:29.285+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"8dccf7cd-1004"}500
   1 {"timestamp":"2026-12-02T18:17:30.844+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"582b4765-1034"}{"timestamp":"2026-12-02T18:17:30.392+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"c27aa01b-1029"}{"timestamp":"2026-12-02T18:17:30.523+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"530ac92d-1026"}{"timestamp":"2026-12-02T18:17:30.679+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"be5b1018-1030"}500
   1 {"timestamp":"2026-12-02T18:17:31.023+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"e4451ffc-1038"}{"timestamp":"2026-12-02T18:17:30.493+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"7ff20c2b-1020"}500
   1 {"timestamp":"2026-12-02T18:17:31.054+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"11717f82-1037"}{"timestamp":"2026-12-02T18:17:31.101+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"786dfd44-1041"}500
   1 {"timestamp":"2026-12-02T18:17:31.224+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"7c7d051d-1021"}500
   1 {"timestamp":"2026-12-02T18:17:31.449+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"11d929de-1044"}{"timestamp":"2026-12-02T18:17:31.055+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"45b98d62-1033"}{"timestamp":"2026-12-02T18:17:31.203+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"529d0def-1043"}500
   1 {"timestamp":"2026-12-02T18:17:32.512+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"e5c2bfea-1054"}500
   1 {"timestamp":"2026-12-02T18:17:33.361+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"609fc855-1060"}500
   1 {"timestamp":"2026-12-02T18:17:33.468+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"b86b4206-1063"}500
   1 {"timestamp":"2026-12-02T18:17:33.519+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"3df37c37-1064"}500
   1 {"timestamp":"2026-12-02T18:17:33.715+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"d11fd433-1046"}{"timestamp":"2026-12-02T18:17:33.585+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"a9ad1571-1066"}500
   1 {"timestamp":"2026-12-02T18:17:33.761+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"84527119-1047"}{"timestamp":"2026-12-02T18:17:31.530+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"7c4ed570-1045"}{"timestamp":"2026-12-02T18:17:33.439+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"1823481a-1053"}{"timestamp":"2026-12-02T18:17:33.478+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"e97151ad-1065"}500
   1 {"timestamp":"2026-12-02T18:17:33.790+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"c51bdc8d-1070"}500
   1 {"timestamp":"2026-12-02T18:17:34.208+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"39ac6420-1056"}200
   1 {"timestamp":"2026-12-02T18:17:34.335+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"69c25cb2-1069"}500
   1 {"timestamp":"2026-12-02T18:17:34.445+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"295a0031-1071"}[{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]500
   1 {"timestamp":"2026-12-02T18:17:34.446+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"57bf2bfd-1068"}500
   1 {"timestamp":"2026-12-02T18:17:34.462+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"f74065ed-1076"}500
   1 {"timestamp":"2026-12-02T18:17:34.580+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"c2bf9530-1074"}{"timestamp":"2026-12-02T18:17:34.576+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"4f5e2436-1078"}500
   1 {"timestamp":"2026-12-02T18:17:34.584+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"d5a2b19d-1077"}[{"id":3,"isbn":"1234567891","title":"Northern Lights","author":"Lyra Silverstar","price":9.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.893746Z","lastModifiedDate":"2026-12-02T17:49:37.893746Z","version":1},{"id":4,"isbn":"1234567892","title":"Polar Journey","author":"Iorek Polarson","price":12.9,"publisher":null,"createdDate":"2026-12-02T17:49:37.962916Z","lastModifiedDate":"2026-12-02T17:49:37.962916Z","version":1}]500
   1 {"timestamp":"2026-12-02T18:17:34.591+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"662771c8-1073"}500
   1 {"timestamp":"2026-12-02T18:17:34.662+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"b81493b2-1080"}500
   1 {"timestamp":"2026-12-02T18:17:34.670+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"e1b2695f-1079"}500
   1 {"timestamp":"2026-12-02T18:17:34.868+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"bf4f93e3-1082"}{"timestamp":"2026-12-02T18:17:34.647+00:00","path":"/books","status":500,"error":"Internal Server Error","requestId":"11e0218e-1081"}500
```

### Redis token bucket right after the burst
```
$ kubectl exec deploy/polar-redis -- redis-cli keys 'request_rate_limiter*'

```


### Burst of 40 simultaneous requests through the edge (429 = rate limited)
$ seq 40 | xargs -P 40 -I{} curl -s -o /dev/null -w '%{http_code}\n' localhost:9000/books | sort | uniq -c
38 200
2 429
### Redis token bucket right after the burst
$ kubectl exec deploy/polar-redis -- redis-cli keys 'request_rate_limiter*'
request_rate_limiter.{catalog-route.anonymous}.timestamp
request_rate_limiter.{catalog-route.anonymous}.tokens
Note: on this laptop Redis commands first timed out (1s) and the edge answered 500, so the Redis timeout was raised to 5s and Redis got more CPU. After that the limiter answered 429 as expected.

## Exercise E1: readiness versus liveness
### Explanation: why db belongs in readiness, not in liveness
Readiness answers "should this Pod receive traffic right now?". When the database is down the
Pod really cannot serve requests, so it is taken out of the Service endpoints, the edge falls
back, and the Pod comes back automatically when the database returns. Nothing is restarted.

Liveness answers "is this process broken so that only a restart helps?". A database outage is
not a fault of the Pod, so a restart cannot fix it. With db in liveness, every Pod is killed
and restarted in a loop (RESTARTS grows, CrashLoopBackOff), which adds load, loses connection
pools and caches, and makes recovery slower once the database is back. A dependency check in
liveness also couples the failure of one component to the restart of all of its clients
(a cascade). Rule: liveness only looks at the process itself; external dependencies go in readiness.
