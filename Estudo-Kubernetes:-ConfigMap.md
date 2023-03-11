ConfigMap eh bem simples, se trata de um arquivo de configuracao para adicionar em 1 ou N projetos,

Neste arquivo basicamente possui chave e valor, exatamente como eh um arquivo appsettings.json, o interessante eh que voce pode guardar ali todas as sua configuracoes a mesma alem de ficar segura apenas dentro do Kubernetes, voce pode compartilhar ela com outros projetos.

Entao vamos la
Para criar um configmap a sintax esta dentro do projeto. Mas vale alencar que eh interessante eu adicionar para saber como funciona dentro do POD.

Para vincular um configmap a um pod basta adicionar a seguinte sintax dentro de "spec:":

Sintax para adicionar o configmap inteiro:
`    envFrom:`
      `- configMapRef:`
          `name: portal-configmap`

Sintax para adicionar um configmap especifico OBS: Este substitui o outro caso tenha um com o mesmo nome no configmap anterior:
`    env:`
      `- name: IP_SISTEMA`
        `valueFrom:`
          `configMapKeyRef:`
            `name: db-configmap`
            `key: TESTE`
