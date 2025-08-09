# Neo4J-Datenbank

Kubernetes Deployment mit der aktuellsten Version von Neo4J.

## Deployment

```bash
kubectl apply -f k8s/deployment.yaml
```

## Zugriff Neo4J
Wenn du NodePort nutzt, kannst du mit `kubectl get svc -n neo4j` die externe Portnummer sehen, z. B.:

```bash
NAME    TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)                         AGE
neo4j   NodePort   10.43.131.249   <none>        7474:30074/TCP,7687:30087/TCP   2m20s
```

Dann kannst du im Browser aufrufen: http://localhost:30074

Die Connect-Url im Login-Dialog von Neo4J muss geändert werden auf localhost:30087.