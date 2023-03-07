Galera, essas sao minhas anotacoes referente ao que eu estudei, isso eh para mim, entao sem criticancias referente ao que esta anotado. Se ajudar alguem worth.

Pods sao basicamente um processo sendo executado no meu cluster, dentro deste processo eu posso ter um ou mais container, entao imagine que pods sao o que armazena sua aplicacao e deixa a mesma em pe e nele pode ter N aplicacoes ou N instancias de uma mesma aplicacao, o que seria ideial, nao eh interessante deixar mais de 1 aplicacao diferente em um so pod.

Para criar um POD voce precisa criar um arquivo declarativo, ou entao baixar da internet algo, mas geralmente se usa o declarativo, exemplo:
apiVersion: v1
kind: Pod
metadata:
  name: primeiro-pod
  labels:
    name: primeiro-pod
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    resources:
      limits:
        memory: "128Mi"
        cpu: "500m"
    ports:
      - containerPort: 80


Apos criado o arquivo declarativo tu precisa aplicar o mesmo no kubernetes, ex:
kubectl apply -f caminhodoarquivo.yml

Comandos uteis:
Para consultar pods voce pode usar o comando:
kubectl get pods

Para deletar um pod voce pode utilizar o comando delete.
kubectl delete pod nomedopod 

Para editar um pod voce pode utilizar o comando edit.
kubectl edit pod nomedopod 
O comando acima vai abrir o yml para voce editar e depois fechar (nao sei se na cloud funciona assim)

Para aplicar novamente o pod com uma alteracao, eh so dar apply igual o primeiro comando acima.
kubectl apply -f caminhodoarquivo.yml

Para executar o pod de maneira interativa, tipo o docker exec o kubernetes tambem possui que eh o:
kubectl exec -it portal-noticias -- bash
curl localhost
