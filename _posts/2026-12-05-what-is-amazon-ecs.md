---
title: "Amazon ECS: o que é, por que usar e quando faz sentido?"
date: 2026-12-05 09:00:00 -0300
categories: [aws]
tags: [aws, ecs, docker, containers, devops]
description: "Entenda o que é o Amazon ECS, como ele funciona e quando faz sentido usar esse serviço para executar aplicações em containers."
image: /assets/img/ecs-introduction.webp
---

# Amazon ECS: o que é, por que usar e quando faz sentido?

## O que é o Amazon ECS?

O Amazon ECS  (Amazon Elastic Container Service) é um serviço gerenciado da AWS para **orquestrar aplicações em containers**. Ele oferece recursos para declarar como uma aplicação deve executar e coordenar essa execução ao longo do tempo.

Imagine uma API que precisa atender varios usuarios. Para testar localmente, podemos abrir um terminal em uma maquina virtual local, iniciar um processo e verificar uma requisição, se tudo atendeu esta ok, e então pensamos, meu app esta pronto vou disponibilizar para meus usuarios. 

Porém isso envolve apenas uma execução e local, na sua maquina (onde vem a frase, na minha maquina funciona). Mas ai você precisa levar isso para um ambiente na nuvem e em produção. Em produção, porém, a aplicação precisa de um padrão, uma configuração correta e precisa continuar disponível quando o processo falha, quando o tráfego aumenta ou quando uma nova versão é publicada.

Nesse ponto, executar uma aplicação e ter ela disponível são coisas totalmente diferentes. O segundo envolve lidar com falhas,monitoramente, escalabilidade, atualizações e a quantidade de réplicas em execução.

O ECS (Amazon Elastic Container Service) é um servido gerenciado da AWS, que pode justamente resolver esse nosso problema. Em vez de tratar cada execução como um processo isolado que alguém precisa ficar sempre de olho, nos podemos definir o que queremos e o ECS vai fornecer tudo que precismoas para manter nossa aplicação disponível, escalável e atualizada.

O ECS também se integra a outros serviços da AWS, como o Amazon ECR, o CloudWatch e o Elastic Load Balancing. Essas integrações ajudam a distribuir imagens, acompanhar a execução e receber tráfego sem precisar conectar cada recurso manualmente.

[visão geral oficial do Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html).

## Como o ECS funciona?

Podemos entender o funcionamento do ECS a partir de quatro componentes principais:

| Componente | O que representa |
| --- | --- |
| **Task Definition** | A configuração que descreve as imagens, os recursos e os containers que serão executados. |
| **Task** | Uma execução de uma Task Definition. |
| **Service** | Mantém a quantidade desejada de tasks em execução e pode substituir tasks que pararam. |
| **Cluster** | E um conjunto de vms, onde vai ser agrupado tasks, services e a capacidade de execução. |

Por exemplo: temos uma API de produtos empacotada em uma imagem. Registramos uma Task Definition com suas configurações e criamos um service para manter duas tasks executando.

Se uma delas parar, o ECS tenta iniciar outra para recuperar a quantidade desejada. Quando publicamos uma nova versão, o service também participa da coordenação da substituição das execuções.

Isso não significa que qualquer problema será resolvido automaticamente,por exemplo uma imagem com erro, uma task mal configurada, e outros problemas pode fazer com que o erro fique em loop e sua aplicação não suba. O ECS coordena a execução, a aplicação precisa funcionar corretamente. A [documentação de services](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html) explica esse comportamento.

Ao longo da serie sobre ECS, cada componente terá seu próprio artigo. Por enquanto, basta entender como essas peças se relacionam.

## Onde os containers executam?

Até aqui falamos que o ECS organiza as tasks. Mas ainda falta responder uma pergunta: onde essas tasks vão rodar?

Imagine que o ECS seja o gerente de um condomínio. Ele sabe quais apartamentos precisam estar ocupados e organiza onde cada morador deve ficar. Porém, alguém ainda precisa fornecer o prédio, a energia e os recursos necessários para que tudo funcione.

No ECS, essa estrutura é chamada de capacidade computacional. Podemos fornecê-la de algumas formas.

- **AWS Fargate:** a AWS fornece a infraestrutura necessária para executar as tasks. Nós definimos os containers, CPU e memória, mas não precisamos administrar servidores.

- **Amazon EC2:** nós fornecemos e administramos as instâncias que vão executar os containers. Essas máquinas EC2, vão ter instalado e configurado o ECS container agent nelas. Depois disso, essas máquinas são registradas no cluster como container instances e podem receber tasks.

  Nesse cenário, continuamos responsáveis pelas instâncias, precisamos escolher os tipos de máquina, aplicar atualizações, acompanhar o consumo e garantir que exista capacidade suficiente para executar as tasks.

- **ECS Managed Instances:** a AWS fornece e administra a infraestrutura baseada em EC2 conforme os requisitos definidos. Assim, podemos escolher características da capacidade sem precisar cuidar diretamente do ciclo de vida das instâncias.

Também existe um caso diferente. Imagine que os servidores ou as VMs não estejam na AWS, mas em um datacenter próprio ou em outro provedor de nuvem. Nesse caso, podemos usar o **ECS Anywhere**.

Com o ECS Anywhere, registramos essas máquinas externas no cluster usando o AWS Systems Manager, o ECS container agent. Depois do registro, o ECS pode executar tasks nesses servidores. A AWS chama essas máquinas de **external instances**.

Portanto:

- **Fargate:** a AWS fornece a capacidade e nós cuidamos das tasks.
- **EC2:** nós fornecemos e administramos as instâncias dentro da AWS.
- **ECS Anywhere:** usamos servidores ou VMs externas registradas no cluster.
- **ECS Managed Instances:** a AWS administra a infraestrutura baseada em EC2 para nós.

## Por que usar?

Executar alguns containers manualmente pode funcionar em um ambiente de teste. Em uma aplicação contínua, porém, alguém precisa acompanhar os processos, substituir tasks que falharam, publicar novas versões e ajustar a quantidade de réplicas conforme a demanda, é isso não pde ser feito manualmente, pois é muito trabalho e sujeito a erros, e imagine quantas pessoas iria precisar para fazer isso em uma aplicação com dezenas de containers.

O ECS reduz esse trabalho ao permitir declarar como a aplicação deve executar e quantas tasks o service deve manter. A partir dessa configuração, o ECS coordena a execução e aplica as mudanças solicitadas.

Além disso, o ECS pode ser integrado a outros serviços da AWS:

- **Distribuição de imagens:** o Amazon ECR armazena as imagens que serão usadas pelas tasks. (já temos um artigo sobre o ECR, vale a pena ler)[https://blog.rafael.bhz.br/posts/what-is-aws-ecr/].
- **Observabilidade:** o CloudWatch pode receber logs, métricas e eventos da aplicação e da infraestrutura.
- **Recebimento de tráfego:** um Elastic Load Balancing pode receber requisições e encaminhá-las para as tasks saudáveis.
- **Atualizações:** o service coordena a substituição das tasks durante a publicação de uma nova versão.
- **Escalabilidade:** o Service Auto Scaling pode alterar a quantidade desejada de tasks com base em políticas e limites definidos.
- **Opções de infraestrutura:** podemos escolher entre diferentes formas de fornecer capacidade, como Fargate, EC2 e ECS Managed Instances.

Esses recursos não eliminam a necessidade de configuração. É preciso definir políticas de escalabilidade, health checks, limites e uma estratégia de atualização adequada para cada aplicação.

## Quando faz sentido usar?

Pense em uma aplicação web como uma loja que precisa ficar aberta. Enquanto houver clientes, precisamos manter alguém atendendo. No ECS, fazemos isso usando um service, que tenta manter a quantidade desejada de tasks executando.

Uma API, um sistema web ou um worker que fica consumindo mensagens de uma fila normalmente funciona desse jeito. A aplicação precisa ficar disponível, mesmo quando uma task falha ou quando precisamos aumentar a quantidade de cópias executando.

Agora imagine um relatório mensal. Ele recebe os dados, faz o processamento, gera o arquivo e termina. Não faz sentido manter uma task executando o mês inteiro apenas esperando o próximo relatório. Nesse caso, podemos usar uma task avulsa, que é iniciada apenas quando precisamos processar o relatório(também temos um carinha chamado AWS Batch, mas depois falamos dele para não confundir).

A escolha depende do tipo de workload, da necessidade de escalabilidade e do nível de gerenciamento de infraestrutura que a equipe deseja assumir e também experiência da equipe,eu falo um pouco mais disso no artigo [Workloads robustos sem Kubernetes](https://blog.rafael.bhz.br/posts/robust-workloads-without-kubernetes/) essa discussão aparece com mais contexto.

Para começar, guarde a ideia: o ECS ajuda a executar, manter e atualizar aplicações em containers. Nos próximos posts, vamos conhecer suas peças separadamente e entender como configurá-las.

## Leituras que ajudam a conectar as ideias

- [Amazon ECR: o que é, para que serve e por que usar?](https://blog.rafael.bhz.br/posts/what-is-aws-ecr/).
- [Workloads robustos sem Kubernetes](https://blog.rafael.bhz.br/posts/robust-workloads-without-kubernetes/).

## Fontes oficiais e referências

- [Amazon ECS — visão geral](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html).
- [Amazon ECS — Task Definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html).
- [Amazon ECS — services](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html).
- [Amazon ECS — clusters](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/clusters.html).
- [Amazon ECS — opções de capacidade](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-launch-type-comparison.html).
- [Amazon ECS — Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html).
