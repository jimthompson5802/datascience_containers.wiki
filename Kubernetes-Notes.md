`docker stack deploy --compose-file jpynb/to/docker-compose.yml jpynb`

`docker stack down jpynb`

`docker stack services jpynb`


`kubectl get svc -o json`

`kubectl delete jpynb`

Work-in-progress to find assigned port:
```
kubectl get service -o json jpynb-random-ports | jq -r '.spec.ports[0].nodePort'
```