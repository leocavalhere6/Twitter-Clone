# Lista de Conceitos Técnicos para Revisão

## 1. Fundamentos de Engenharia de Software, Arquitetura e System Design

## POO (Programação Orientada a Objetos)
- **Encapsulamento:** Esconde o estado interno e controla o nível de acesso aos dados e métodos de uma classe.
- **Herança:** Cria extensões de uma classe pai que reaproveitam e expandem atributos e comportamentos.
- **Polimorfismo:** Permite que diferentes tipos respondam à mesma chamada de método cada um do seu jeito.
- **Abstração:** Esconde a complexidade interna expondo apenas o essencial por meio de interfaces e classes abstratas.

## SOLID
- **S:** Cada classe deve ter uma única responsabilidade (um único motivo para mudar).
- **O:** Aberta para extensão e fechada para modificação de código existente.
- **L:** Subclasses devem poder substituir a classe pai sem quebrar o comportamento esperado do sistema.
- **I:** Várias interfaces pequenas e específicas em vez de uma interface genérica e inchada.
- **D:** Módulos de alto nível e baixo nível devem depender de abstrações, não de implementações concretas.

## Inversão e Injeção de Dependência
- **DIP:** Regra de arquitetura onde alto nível e baixo nível dependem de abstrações em vez de detalhes concretos.
- **DI:** Passar as dependências de fora para dentro (ex.: via construtor) em vez de criá-las dentro da classe, muitas vezes gerenciado por um container IoC.

## Práticas de Qualidade de Código
- **KISS:** Mantenha a solução o mais simples possível; evite complexidade desnecessária.
- **YAGNI:** Não implemente funcionalidades hoje achando que talvez precisará no futuro.
- **DRY:** Evite duplicar a mesma regra ou lógica espalhada em vários lugares.

## Design Patterns
- **Repository:** Isola o acesso a dados (queries/ORM) por trás de uma interface para o resto do sistema não depender de banco.
- **Factory:** Centraliza e esconde a lógica de criação de objetos quando instanciá-los é complexo ou varia por tipo.
- **Strategy:** Encapsula diferentes algoritmos ou variações de comportamento em classes intercambiáveis em tempo de execução.
- **Singleton:** Garante que uma classe tenha apenas uma instância compartilhada durante o ciclo de vida da aplicação.
- **Adapter:** Converte a interface de uma classe/biblioteca externa para o formato que o seu sistema espera usar.
- **Decorator:** Adiciona novos comportamentos ou responsabilidades a um objeto dinamicamente sem alterar sua classe original.

## MVC (Model-View-Controller)
- **Model:** Representa os dados, o estado e as regras de domínio da aplicação.
- **View:** Exibe as informações ao usuário e captura interações da interface.
- **Controller:** Recebe a entrada do usuário, coordena o fluxo e atualiza Model/View.

## Arquitetura em Camadas (Layered Architecture)
- **Controller:** Recebe a requisição HTTP/entrada, valida o básico e chama a camada de serviço.
- **Service / Use Case:** Concentra as regras de negócio e orquestra o fluxo da operação.
- **Repository:** Faz a comunicação com o banco de dados ou fonte de persistência.
- **Domain / Model:** Define as entidades, regras intrínsecas do domínio e estruturas centrais do negócio.

## Monólito Modular
- **Monólito Modular:** Vários módulos bem separados por domínio dentro de uma mesma aplicação e deploy, evitando a dor de cabeça de rede e serviços espalhados.

## Microsserviços
- **Microsserviços:** Sistemas divididos em serviços independentes que conversam pela rede, trazendo independência de deploy e escala ao custo de maior complexidade operacional.

## DDD (Domain-Driven Design)
- **Bounded Contexts:** Fronteiras claras onde cada termo e regra do negócio tem um significado exato sem conflito.
- **Entidades:** Objetos que têm identidade própria ao longo do tempo (mesmo que os dados mudem, continuam sendo o mesmo registro).
- **Value Objects:** Objetos definidos apenas pelos seus valores (sem identidade própria), geralmente imutáveis.
- **Aggregates:** Conjunto de entidades e value objects tratados como uma unidade consistente com uma raiz de acesso.
- **Repositories:** Camada que abstrai como os aggregates são salvos e buscados na persistência.
- **Ubiquitous Language:** Vocabulário comum compartilhado entre desenvolvedores e especialistas de negócio no código e nas conversas.

## System Design (Bê-á-bá)
- **Escalabilidade Vertical vs. Horizontal:** Vertical é aumentar recursos de uma máquina (CPU/RAM); horizontal é adicionar mais máquinas/instâncias para dividir a carga.
- **Load Balancer:** Distribui as requisições que chegam entre várias instâncias de servidor para evitar sobrecarga e aumentar disponibilidade.
- **Cache:** Guarda dados acessados com frequência em um lugar rápido (como memória) para responder mais rápido e aliviar o banco.
- **Filas Assíncronas:** Desacoplam tarefas pesadas ou demoradas do fluxo principal para serem processadas em segundo plano.
- **Índices e Particionamento de Banco:** Índices aceleram buscas sem varrer a tabela inteira; particionamento divide grandes volumes de dados em partes menores para manter performance.
- **Latência vs. Throughput:** Latência é o tempo de resposta de uma requisição; throughput é a quantidade total de operações processadas em um período.
- **Comunicação Síncrona vs. Assíncrona:** Síncrona espera a resposta na hora antes de seguir; assíncrona envia/registra e segue sem bloquear esperando o fim imediato.

## IA, LLMs e Busca Vetorial

### LLMs
- **Funcionamento Básico:** Modelos de linguagem treinados em grandes volumes de texto para prever o próximo token com base no contexto anterior.
- **Tokens:** Unidades básicas de texto (palavras, subpalavras ou caracteres) processadas pelo modelo.
- **Janela de Contexto:** Limite máximo de tokens (entrada + saída) que o modelo consegue processar de uma vez.
- **Geração Probabilística:** Em vez de uma resposta fixa, o modelo calcula probabilidades para os próximos tokens e escolhe conforme parâmetros como temperatura.

### Pré-treino vs. Fine-Tuning vs. Prompt Engineering
- **Pré-treino:** Treinamento base em larga escala para aprender padrões gerais de linguagem e conhecimento; altíssimo custo computacional.
- **Fine-Tuning:** Ajuste dos pesos do modelo em um dataset específico para adaptar estilo, formato ou tarefa; custo moderado/alto e exige manutenção.
- **Prompt Engineering:** Orientar o modelo via instruções, exemplos e contexto no prompt sem alterar pesos; custo baixíssimo e iteração rápida.

### RLHF (Reinforcement Learning from Human Feedback)
- **RLHF:** Técnica de pós-treinamento que usa avaliações humanas (utilidade, precisão, lógica, segurança) para treinar um modelo de recompensa e alinhar as respostas do LLM às preferências esperadas.

### Embeddings
- **Embeddings:** Vetores numéricos densos que representam o significado semântico de textos ou dados, colocando conceitos semelhantes próximos no espaço vetorial.

### RAG (Retrieval-Augmented Generation)
- **RAG:** Padrão que converte a consulta em embedding, busca trechos relevantes em uma base externa por similaridade e injeta esse contexto no prompt para reduzir alucinações e usar dados atualizados/privados.

### pgvector
- **pgvector:** Extensão do PostgreSQL para armazenar colunas vetoriais, criar índices de busca (como HNSW ou IVFFlat) e calcular similaridade (distância euclidiana, cosseno ou produto interno) direto no banco relacional.

## Backend, APIs e Comunicação

### Middleware
- **Middleware:** Função ou camada que intercepta a requisição antes da rota/handler para executar tarefas transversais como autenticação, logging, parsing de body ou bloqueio antecipado.

### Arquitetura NestJS (Request Lifecycle)
- **Middlewares:** Executam antes do roteamento/guards para preparar ou interceptar a requisição bruta.
- **Guards:** Decidem se a requisição pode prosseguir com base em autenticação, permissões ou roles.
- **Interceptors:** Envolvem a execução do handler para transformar respostas/erros, medir tempo ou adicionar lógica extra antes/depois.
- **Pipes:** Validam e transformam parâmetros/payloads de entrada antes de chegarem ao controller.
- **Controllers:** Recebem a requisição tratada, extraem dados de entrada e delegam ao service.
- **Services:** Concentram as regras de negócio e orquestram repositórios ou integrações.
- **Exception Filters:** Capturam exceções lançadas durante o fluxo e formatam a resposta HTTP de erro.

### REST
- **Recursos:** Entidades ou conceitos expostos via URIs (ex.: `/orders`, `/users`).
- **Verbos HTTP:** Definem a intenção da operação (`GET` leitura, `POST` criação, `PUT`/`PATCH` atualização, `DELETE` remoção).
- **Status Codes:** Indicam o resultado da requisição (ex.: `200`/`201` sucesso, `400`/`401`/`403`/`404` erro do cliente, `500` erro do servidor).
- **Statelessness:** O servidor não mantém estado de sessão do cliente entre requisições; cada chamada carrega o contexto necessário (ex.: token).
- **Idempotência:** Repetir a mesma requisição várias vezes produz o mesmo efeito final no estado do recurso (ex.: `PUT` e `DELETE` são idempotentes por definição; `POST` exige chave de idempotência para evitar duplicidade).

### GraphQL
- **Schema:** Contrato tipado que define os tipos de dados, queries e mutations disponíveis na API.
- **Queries:** Operações de leitura que permitem ao cliente pedir exatamente os campos desejados.
- **Mutations:** Operações de escrita/alteração de estado no servidor.
- **Resolvers:** Funções responsáveis por buscar ou calcular o valor de cada campo definido no schema.
- **Over-fetching / Under-fetching:** Evita receber campos a mais (over-fetching) ou ter que fazer várias requisições para montar uma tela (under-fetching).

### Validação de Schema (Zod)
- **Runtime vs. Compile-time:** Tipagem estática (como TypeScript) existe apenas em tempo de compilação e desaparece em execução; Zod valida e parseia dados reais em runtime (ex.: `req.body`, variáveis de ambiente, respostas externas) garantindo segurança na borda do sistema.

### Spring Boot & Spring Security
- **SecurityFilterChain:** Cadeia de filtros HTTP que intercepta requisições para autenticar, autorizar e aplicar políticas de segurança.
- **Beans:** Objetos gerenciados pelo container IoC do Spring (ciclo de vida e injeção de dependências).
- **Controllers:** Camada web que mapeia rotas HTTP e traduz requisições/respostas.
- **Services:** Camada de regras de negócio e transações.
- **Spring Data JPA:** Abstração de persistência sobre JPA/Hibernate que reduz boilerplate de repositórios e queries.

### Clientes HTTP & Integração Externa (`AuthorizerClient` / `NotificationClient`)
- **Integração Externa:** Encapsula chamadas síncronas via HTTP para outros serviços/APIs (ex.: autorizador ou serviço de notificação), serializando DTOs de saída, desserializando respostas e tratando falhas com timeouts, retries e circuit breaker/fallback para resiliência.

### E-mail Transacional (`MailService` & `Mailpit`)
- **E-mail Transacional:** Envio automatizado de mensagens disparadas por eventos do sistema (ativação de conta, recuperação de senha, boas-vindas) via SMTP com templates; em desenvolvimento, ferramentas como o Mailpit capturam e exibem os e-mails localmente sem disparar para caixas reais.

### OpenAPI / Swagger
- **OpenAPI / Swagger:** Especificação padrão para descrever o contrato de uma API HTTP (rotas, parâmetros, schemas de payload, autenticação e códigos de resposta), permitindo documentação interativa e geração de clientes/validações.

Segurança e Resiliência
Session-based Auth (HttpOnly Cookies)
Session-based Auth: Mantém o estado da sessão no servidor ou em memória rápida (como Redis), envia o identificador via cookie HttpOnly automaticamente pelo navegador e permite revogação imediata ao apagar a sessão.

JWT (Stateless Auth)
JWT: Token auto-contido e assinado (Header, Payload, Signature) validado sem consulta de sessão no servidor, facilitando escala stateless, mas dificultando revogação imediata antes da expiração sem listas de bloqueio ou tokens de curta duração.

Autorização Granular / RBAC (FeaturesGuard & @RequireFeatures)
Autorização Granular / RBAC: Separa autenticação (verificar a identidade do usuário) de autorização (validar roles, permissões ou features específicas exigidas pela rota/ação, como via guards e decorators/anotações).

Hashing de Senhas (Argon2)
Hashing de Senhas (Argon2): Transforma senhas em hashes unidirecionais com salt único por usuário e custo ajustável de memória/CPU para resistir a ataques de força bruta e aceleração por GPU.

Segurança Web (HttpOnly & SameSite)
HttpOnly: Impede que scripts no navegador (como via XSS) leiam o cookie pela API de document.cookie.

SameSite: Controla quando o cookie é enviado em requisições cross-site (Strict, Lax, None), reduzindo a exposição a ataques CSRF.

Rate Limiting
Rate Limiting: Limita a quantidade de requisições por chave (como IP, usuário ou token) em uma janela de tempo para prevenir abuso, brute force e sobrecarga do serviço.

Logging Estruturado (Pino) e Exception Handling
Logging Estruturado (Pino): Registra eventos em formato JSON padronizado (com campos consistentes, nível e contexto) para facilitar busca, correlação e observabilidade.

Exception Handling: Centraliza o tratamento de erros em filtros/handlers globais para traduzir exceções em respostas HTTP consistentes e impedir vazamento de stack traces ou detalhes internos.

Bancos de Dados, ORM e Mensageria
SQL
SQL: Modelo relacional baseado em tabelas, chaves e relacionamentos com schema estruturado, JOINs e consultas declarativas.

PostgreSQL
PostgreSQL: Banco relacional robusto com suporte a transações ACID, índices variados, tipo JSONB para dados semiestruturados e extensões como pgvector para busca vetorial.

NoSQL
NoSQL: Modelos não relacionais (como documento, chave-valor, colunar ou grafo) com schema mais flexível e foco em padrões específicos de acesso, latência ou escala horizontal.

MongoDB
MongoDB: Banco orientado a documentos (armazenados em BSON) adequado para estruturas aninhadas/variáveis, alta taxa de escrita e casos como logs, catálogos ou eventos.

ACID
Atomicidade: A transação é executada por completo ou nada dela é efetivado.

Consistência: A transação leva o banco de um estado válido a outro respeitando regras e constraints.

Isolamento: Execuções concorrentes não interferem indevidamente umas nas outras conforme o nível de isolamento.

Durabilidade: Uma vez confirmada (commit), a alteração persiste mesmo após falhas ou quedas de energia.

Transações Financeiras
Transações Financeiras: Exigem atomicidade, validação rigorosa de regras (como saldo suficiente), controle de concorrência (locks otimistas/pessimistas ou isolamento adequado) e idempotência para evitar débito/crédito duplicado ou race conditions.

ORM (Drizzle ORM & Spring Data JPA)
ORM: Mapeia tabelas/linhas para objetos ou estruturas de código; ferramentas como Drizzle ORM priorizam tipagem próxima ao SQL/query builder, enquanto Spring Data JPA abstrai repositórios e entidades sobre JPA/Hibernate — ambos exigem atenção ao problema N+1 (muitas queries extras ao carregar relações em loop).

Migrations (node-pg-migrate & Flyway)
Migrations: Scripts versionados e controlados no código que aplicam alterações de schema de forma incremental, rastreável e reprodutível entre ambientes.

Redis
Redis: Armazenamento em memória de altíssima velocidade usado para cache (Cache-Aside com TTL e estratégia de invalidação), sessões, filas leves, locks distribuídos e rate limiting.

RabbitMQ
RabbitMQ: Broker de mensageria assíncrona onde Producers publicam mensagens em Exchanges, que roteiam para Queues (filas) consumidas por Consumers para desacoplar fluxos e processar eventos como post.created.

Linguagens e Frontend
JavaScript / Node.js Runtime
JavaScript / Node.js Runtime: Executa código single-thread usando Call Stack, Event Loop, Microtask Queue (ex.: Promises) e Callback/Task Queue, delegando operações de I/O de forma não-bloqueante e organizando fluxo assíncrono com async/await.

TypeScript
TypeScript: Superset de JavaScript com tipagem estática e estrutural, interfaces, types, generics e inferência para detectar erros em tempo de compilação e melhorar refatoração e legibilidade.

Java 21 & JVM
Java 21 & JVM: Linguagem de tipagem estática forte compilada para bytecode e executada na JVM com Garbage Collector, suporte a records, inferência local com var, collections/streams e tratamento explícito de exceções (incluindo try-with-resources).

Python
Python: Linguagem de tipagem dinâmica e sintaxe baseada em indentação com estruturas nativas (list, dict, set, tuple), funções, módulos e ambientes virtuais (venv), muito usada em automação, APIs, manipulação de dados e IA.

React
React: Biblioteca de UI baseada em componentes declarativos com JSX, props imutáveis/somente leitura, estado local (useState), efeitos colaterais (useEffect), renderização condicional/listas e re-renderização reativa quando estado ou props mudam.

Data Fetching (SWR)
Data Fetching (SWR): Hook/estratégia de busca de dados no cliente que gerencia cache, revalidação automática (ao focar, reconectar ou por intervalo) e estados de loading, erro e atualização otimista.

Next.js (Pages Router)
Next.js (Pages Router): Framework React baseado em arquivos dentro de pages/ que oferece renderização no cliente (CSR), no servidor por requisição (SSR), geração estática e endpoints backend via API Routes.

Angular
Angular: Framework frontend estruturado e opinionado baseado em componentes e templates (interpolação, diretivas, bindings de eventos), serviços, injeção de dependência nativa, roteamento e programação reativa com RxJS/Observables.

Cloud, DevOps e Infraestrutura como Código
Docker & Docker Compose
Docker & Docker Compose: Imagens são pacotes imutáveis com código e dependências; containers são instâncias em execução dessas imagens; camadas de build cacheiam etapas do Dockerfile para acelerar builds; volumes persistem dados fora do ciclo do container; redes isolam ou conectam serviços; readiness/wait scripts (ou healthcheck) garantem que dependências como o banco estejam prontas antes da app subir; Docker Compose orquestra múltiplos serviços locais via YAML.

Kubernetes (Kind)
Kubernetes (Kind): Kind roda clusters Kubernetes localmente dentro de containers Docker. Um Cluster agrupa Nodes (máquinas/workers); um Pod é a menor unidade executável (um ou mais containers compartilhando rede/armazenamento); Deployment gerencia réplicas e rollouts de Pods; Service expõe e balanceia rede estável para Pods; ConfigMap guarda configurações não sensíveis e Secret guarda dados sensíveis.

Terraform
Terraform: Define infraestrutura de forma declarativa em código (HCL), usa providers para falar com APIs de cloud (ex.: AWS), rastreia recursos reais no state para calcular diffs e segue o fluxo terraform init (baixa providers), terraform plan (mostra o que vai mudar) e terraform apply (executa as mudanças).

AWS — IAM
AWS — IAM: Gerencia identidade e acesso na AWS. Users representam identidades fixas, Roles concedem permissões temporárias assumidas por serviços/usuários, Policies são documentos JSON com permissões e o princípio do menor privilégio exige dar apenas as permissões mínimas necessárias para a tarefa.

AWS — VPC
AWS — VPC: Rede virtual isolada na AWS. Subnets públicas têm rota para a internet e subnets privadas ficam isoladas de acesso direto externo; Route Tables definem para onde o tráfego vai; Internet Gateway conecta a VPC à internet; Security Groups atuam como firewall stateful no nível de instância/interface controlando portas e origens/destinos.

AWS — Computação e Escala
AWS — Computação e Escala: EC2 fornece máquinas virtuais (VMs); ECS orquestra containers na AWS; ELB (Elastic Load Balancing) distribui tráfego entre alvos saudáveis; Auto Scaling ajusta automaticamente a quantidade de instâncias conforme métricas de carga/demanda.

AWS — Armazenamento e Banco
AWS — Armazenamento e Banco: S3 é armazenamento de objetos escalável e durável (arquivos, backups, mídia); EFS oferece sistema de arquivos compartilhado em rede (NFS) montável por múltiplas instâncias; RDS entrega bancos relacionais gerenciados (como PostgreSQL/MySQL) com automação de backups, patches e replicação.

Testes, Qualidade e Entrega Contínua
Smoke Tests
Smoke Tests: Conjunto curto e rápido de verificações críticas (ex.: healthcheck, login básico ou rota principal) executado após build ou deploy para garantir que o sistema subiu sem falhas graves antes de rodar testes mais pesados ou liberar tráfego.

Testes Unitários (Jest & JUnit)
Testes Unitários (Jest & JUnit): Validam pequenas unidades isoladas (funções, métodos, classes ou regras de domínio) usando mocks (simulam comportamentos/chamadas e verificam interações) e stubs (fornecem respostas fixas para dependências externas) para testar rápido e de forma determinística.

Testes de Integração
Testes de Integração: Verificam o funcionamento conjunto de componentes reais — como controller, service, repository, banco de dados real (ou container/test database) e integrações HTTP — garantindo que queries, transações e contratos funcionem na prática.

Testes E2E (Playwright)
Testes E2E (Playwright): Automatizam um navegador real para testar fluxos ponta a ponta da perspectiva do usuário (navegação, preenchimento de formulários, chamadas de rede e renderização da interface).

Cobertura de Código (JaCoCo)
Cobertura de Código (JaCoCo): Mede quais instruções, branches (desvios condicionais como if/else), classes e métodos foram executados durante os testes. Alta cobertura não garante bons testes: cobertura mostra o que foi tocado, enquanto a qualidade das asserções mostra se o comportamento correto e os casos de borda foram de fato verificados.

Governança de Código & Git Hooks (ESLint, Prettier, Spotless, Husky, Commitlint)
Governança de Código & Git Hooks: ESLint e Spotless aplicam regras de estilo e análise estática; Prettier padroniza formatação; Husky intercepta eventos Git locais (como pre-commit ou commit-msg); Commitlint valida mensagens no padrão Conventional Commits (ex.: feat:, fix:); Makefile ou scripts padronizam comandos locais de lint, build e teste.

CI/CD (GitHub Actions)
CI/CD (GitHub Actions): Automatiza pipelines em eventos de push ou pull request para rodar etapas de verificação (lint, type-check, testes unitários/integração e build) antes do merge/deploy, evitando que código quebrado ou fora do padrão avance.
