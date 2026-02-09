# Arquitetura de Software — Resumo

## 1. Definição e Princípios Fundamentais
A arquitetura de software é a estrutura principal de um sistema, definindo como os componentes são organizados, como se comunicam e as regras que guiam seu desenvolvimento. Um dos maiores desafios é decompor sistemas em unidades modulares pequenas com responsabilidades bem delimitadas.

### Princípios de Qualidade
- **Alta Coesão**: Cada parte do sistema deve ter uma responsabilidade única e focada.
- **Baixo Acoplamento**: As partes devem ser independentes, permitindo mudanças locais sem impactos globais.

---

## 2. Evolução Histórica das Arquiteturas Físicas
O documento detalha como a estrutura física dos sistemas evoluiu para reduzir custos e aumentar a flexibilidade:

- **Era do Mainframe**: Tudo centralizado em uma única máquina poderosa, com terminais "burros" para acesso.
- **Modelo Cliente-Servidor (2 Camadas)**: A lógica de negócio ficava no computador do cliente, que acessava diretamente o banco de dados. O problema era a manutenção difícil, exigindo atualizações manuais em cada máquina.
- **Três Camadas (3-Tier)**: Introduziu o Servidor de Aplicação, centralizando a lógica de negócio e facilitando manutenções.
- **Quatro Camadas (4-Tier)**: Adicionou o Servidor Web, permitindo que a interface fosse acessada via navegador (browser), eliminando a necessidade de instalar programas nos clientes.

---

## 3. Padrões e Estilos Arquiteturais
Existe uma distinção entre estilos (nível macro, como Monolítico ou Microsserviços) e padrões (nível tático, como MVC ou Clean Architecture).

### MVC (Model-View-Controller)
Organiza a aplicação em:
- **Model**: dados
- **View**: interface
- **Controller**: lógica e coordenação

Embora popular, pode gerar acoplamento excessivo e misturar regras de negócio se não for bem aplicado.

### Anti-padrões
- **Architecture Sinkhole**: ocorre quando a camada de apresentação chama diretamente o banco de dados, ignorando as camadas intermediárias e gerando problemas de manutenção.

---

## 4. Arquiteturas Modernas e Desacoplamento
Para lidar com a complexidade, surgiram estruturas que protegem a regra de negócio.

### Inversão de Dependência
O núcleo do sistema (Domínio) não deve depender de detalhes externos, como banco de dados ou frameworks. A infraestrutura é que deve depender das interfaces definidas pelo domínio.

### Arquitetura Hexagonal (Ports and Adapters)
Foca em proteger o núcleo da aplicação por meio de **portas** (interfaces) e **adaptadores** (implementações), tornando o sistema independente de tecnologias externas.

### Clean Architecture
Organiza o sistema em círculos concêntricos onde as dependências sempre apontam para o centro (Entidades e Casos de Uso), garantindo que as regras de negócio sejam o coração do sistema.

---

## 5. Escalabilidade e Comunicação entre Serviços
À medida que os sistemas crescem em usuários e complexidade, novas estratégias são necessárias.

### Microsserviços
- Aplicações autônomas focadas em domínios específicos
- Bancos de dados próprios
- Deploy independente

### SOA (Arquitetura Orientada a Serviços)
- Comum em grandes corporações
- Integra sistemas legados por meio de contratos bem definidos
- Pode utilizar um barramento de serviço (ESB)

### Comunicação
- **Síncrona**: REST APIs, GraphQL
- **Assíncrona**: Message Brokers como RabbitMQ e Kafka, utilizando modelos Pub/Sub

A comunicação assíncrona é ideal para aumentar a resiliência e o desacoplamento.

### CQRS
Separa as operações de escrita (**Commands**) das de leitura (**Queries**), otimizando o desempenho em sistemas com alto volume de dados.


## 6. Infraestrutura e Qualidade
O deploy é parte integrante da arquitetura.

### Infraestrutura
- Docker (containers)
- Nginx (proxy reverso)
- Load Balancers

### Qualidade de Software
- **TDD (Test-Driven Development)**: prática que auxilia a pensar no design antes da implementação, resultando em código mais limpo e modular.

## Considerações Finais

Através da aplicação e estudo dos conceitos e padrões de arquitetura, Alex pode realizar um processo de evolução de seus projetos aplicando padrões arquiteturais, oque o permitiu entender porque eles são aplicados e como eles facilitam seu trabalho na construção do produto, promovendo escalabilidade ,manutenibilidade conforme cada tipo de projeto exige. Entendendo como funciona o mercado de trabalho, quais são as exigências no ambiente coorporativo e como se projetar para acompanhar os requisitos que ele pede.
