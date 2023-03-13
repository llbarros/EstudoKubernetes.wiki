O deployment eh a mesma coisa que o replicaset, mas possui alguns comandos extras de controle de versao o que faz com que seja mais completo para o mundo real onde temos diversas versoes de sistemas e diversas versoes em producao, entao fica mais facil para dar rollback ou ate mesmo usar uma versao diferente do seu projeto.

Para buscar os seus deployments voce pode usar o comando abaixo:
kubectl get deployments

Para consultar as informacoes de deployment e saber quais versoes ja foram publicadas basta rodar o comando abaixo com o nome do seu deployment
o nome fica em metade.name dentro do arquivo yml, onde voce definiu ao criar, ex: 
kubectl rollout history deployment portal-noticias-deployment

Para adicionar uma anotacao com a versao do deploy eh so rodar o comando abaixo:
kubectl annotate deployment portal-noticias-deployment kubernetes.io/change-cause="Definindo a versao com a versao latest"

Para fazer rollback de versao do deployment basta utilizar o comando:
kubectl rollout undo deployment portal-noticias-deployment --to-revision=3