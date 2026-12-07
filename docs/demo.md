# Final demonstration

Everything runs in minikube (PostgreSQL, Redis, Keycloak, Catalog Service, Edge Service).
Edge Service is forwarded to 9000, Keycloak to 8080, Catalog Service to 9001.
Issuer everywhere: http://polar-keycloak:8080/realms/PolarBookshop

### Isabelle (employee): POST /books gives 201 and createdBy
```
$ curl -s -i -X POST localhost:9001/books -H 'Content-Type: application/json' -H "Authorization: Bearer " -d '{"isbn":"1111111111","title":"Atlas","author":"Polar","price":10,"publisher":"Polarsophia"}'
```

### Bjorn (customer): 403 Forbidden
```
$ curl -s -o /dev/null -w '%{http_code}' -X POST localhost:9001/books -H 'Content-Type: application/json' -H "Authorization: Bearer " -d '{"isbn":"1111111111","title":"Atlas","author":"Polar","price":10,"publisher":"Polarsophia"}'
000
```

### No token: 401 Unauthorized
```
$ curl -s -o /dev/null -w '%{http_code}' -X POST localhost:9001/books -H 'Content-Type: application/json' -d '{"isbn":"1111111111","title":"Atlas","author":"Polar","price":10,"publisher":"Polarsophia"}'
000
```

## 4. Deleting the Edge Pod while logged in
After the replacement Pod became ready, /user still showed Isabelle. The browser only holds a
session cookie. The session, with the user's ID token, access token and refresh token (via
WebSessionServerOAuth2AuthorizedClientRepository), lives in Redis (Spring Session, namespace
polar:edge), not in the memory of the Pod. The new Pod receives the cookie, loads the same
session from Redis and relays the same token. That is why Edge Service can be stateless and run
with several replicas, and why a Pod restart does not log anyone out.
