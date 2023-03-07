As services servem para adicionar enderecos para os pods, assim os pods nao ficam perdidos dentro do cluster kubernetes, com isto um pod que nao possui um IP fixo, pode ter um endereco apenas para ele, independente de qual IP ele ser recriado ou nao, e tambem com esta service eh possivel expor seu servico usando um proxy reverse (nginx) para expor e se comunicar com service.

ClusterIP: Servem para nada mais nada menos para fazer comunicacao entre os pods dentro do cluster, lembrando que este clusterIP eh interno entao, nao podera ser consultado de fora, e cada pod deve ter um service clusterip para se comunicar entre si, ou seja se temos 4 pods e 4 pods devem se comunicar, os 4 precisam ter o cluster, caso contrario ele nao se comunica ele apenas consulta e nao pode ser consultado.

