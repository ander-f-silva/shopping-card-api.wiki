# Simples descrição

Este documento contém informações de como organizei a arquitetura e design para desenvolver a solução.

### Desenho da arquitetura

Primeiramente eu pensei na arquitetura focado na parte de infra e depois na separação do código em camadas. Como a minha aplicação usa containers para funcionar, pensei em uma solução usando Docker com Docker Composer e abaixo os detalhes de como será a implementação.

**Infra**

![Infra](https://github.com/ander-f-silva/shopping-card-api/blob/main/application-infrastructure.png)

O desenho acima ilustra a arquitetura pensando no aplicativo que será executado localmente.

**Layer Model**

![Layer application](https://github.com/ander-f-silva/shopping-card-api/blob/main/application-layer.png)

O desenho acima ilustra a organização do código e como será o design/arquitetura do aplicativo.

No modelo acima a comunição entre camadas será feita via interface, pois cada camada esconde a sua implementação e assim cada camada não conhece a sua implementação, dessa forma também facilitamos o uso de mocks para simular chamadas externas.

Reparem que as classes de implementação esta com o modificar de subpacotes (no caso sem um marcação `public`), por que assim, somente os pacotes da classes visualizam a implementação se necessário.

### Organização do projeto

Para este projeto eu desenvolvi o seguinte planejamento para gerar o Kaban abaixo:

Fiz o planejamento e entreguei por emali , mas segue o planejamento que eu fiz . Começa no dia 3 até 18 de novembro.

Horas para desenvolver, entorno de 1 até 3 horas por dia.

1 dia → Discovery;

2 dia → Fim do Discovery e elaborando a solução de arquitetura (básico);

3 dia → Criar um board com as task's e criar um repositório remoto;

4 dia → Criar um projeto usando a linguagem Java 8, 11 ou 17 e escolher um framework como Spring, Micronault ou Quarkus;

5 dia → Criar o primeiro teste para relizar o processo na camada de business:

- Realizar a regra 1:
- Criar o client para consumir via gRPC;
- Fazer o calculo de desconto.
- Realizar a regra 2:
- Fazer o processo de quando o serviço esteja indisponível o calculo não será processado;

6 dia → Continuar o desenvolvimento :

- Realizar a regra 3:
- Regra para o processo da BlackFriday.
- Realizar a regra 4:
- Pegar somente um item de brind para o carrinho.

7 dia → Continuar o desenvolvimento:

- Realizar a regra 5:
- Ajustar a aplicação para funcionar com Docker e Docker - Compose;

8 dia → Inserir a documentação de API;

9 dia → Fazer o Readme (trabalhar o item de funcionamento das Regras);

10 dia → Testar e revisar tudo;

11 dia → Realizar a entrega.


![Kagan](https://github.com/ander-f-silva/shopping-card-api/blob/main/kanban.png)

Estou utilizando o Kaban para organizar as task's.

