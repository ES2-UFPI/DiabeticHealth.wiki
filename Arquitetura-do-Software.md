# Visão Geral

O "DiabeticHealth" utiliza uma arquitetura em camadas, projetada para um aplicativo móvel voltado ao gerenciamento de saúde. A abordagem top-down facilita a modularidade e a manutenção do sistema, organizando-o em quatro camadas principais, cada uma com suas responsabilidades:

## Arquitetura Proposta:
### Camada de Visualização

Desenvolvida em React Native, esta camada é responsável pela interface gráfica do aplicativo, proporcionando uma experiência de usuário fluida e interativa. Nela, o usuário pode visualizar dados de saúde, gráficos, e interagir com formulários de entrada de dados.


### Camada de Interação

Implementada em Django, essa camada faz a ponte entre o front-end e o back-end, utilizando APIs RESTful para a comunicação. Está subdividida em módulos específicos, cada um responsável por funcionalidades como autenticação, gerenciamento nutricional e cálculo de insulina. O padrão Adapter é utilizado para garantir a integração consistente com as funcionalidades de back-end.

### Camada de Dados

Gerenciada pelo MongoDB, essa camada cuida da persistência e armazenamento de informações de saúde, histórico médico e dados nutricionais dos usuários. MongoDB foi escolhido por sua flexibilidade e escalabilidade para lidar com grandes volumes de dados não estruturados e semi-estruturados.

### Camada de Complementação

Esta camada integra o sistema com microserviços adicionais, utilizando o framework Ollama para comunicação com LLMs (Large Language Models). As interações com o servidor de LLM são feitas via APIs REST, permitindo que o chatbot do aplicativo forneça respostas mais avançadas e contextualizadas aos usuários. A comunicação entre essas camadas ocorre por meio de APIs internas usando JSON, garantindo interoperabilidade, escalabilidade e segurança na troca de dados.

# Detalhamento dos Módulos

A arquitetura do "DiabeticHealth" é organizada em camadas, com cada módulo implementando suas funcionalidades principais de maneira clara e objetiva. Os padrões de projeto Facade e Observer serão usados apenas nos módulos em que sua aplicação seja mais relevante, garantindo uma implementação simplificada e eficiente.

> Camada de Visualização

O módulo de Interface Gráfica é responsável por proporcionar a interação direta do usuário com o sistema. Ele inclui telas de login, gráficos de saúde, formulários para o registro de dados e lembretes. Desenvolvido em React Native, o módulo se concentra em oferecer uma interface intuitiva e responsiva, aproveitando a capacidade do framework de lidar com componentes reutilizáveis e atualizações em tempo real. A interação é baseada em eventos do usuário, como toques e deslizes, o que simplifica a navegação e facilita a visualização das informações. Como a lógica de atualização já é gerenciada pelo framework, não há necessidade de adotar um padrão de projeto específico neste módulo, garantindo que as operações de renderização ocorram de forma eficiente e direta.

> Camada de Interação

A camada de Interação é implementada em Django e atua como o intermediário principal entre o front-end e o back-end. Dentro dela, o módulo de Autenticação de Usuário gerencia operações como registro, login, autenticação e recuperação de senha, proporcionando segurança e controle de acesso. Para simplificar a integração do front-end com essas funcionalidades, o padrão Facade é utilizado, criando um ponto de acesso unificado que permite o gerenciamento eficiente das diferentes operações de autenticação. Já o módulo de Gerenciamento Nutricional permite que os usuários busquem, visualizem e gerenciem informações nutricionais dos alimentos, como macronutrientes e calorias, sem a necessidade de um padrão de projeto específico. Isso ocorre porque o acesso a esses dados é feito diretamente por meio das APIs RESTful do Django, garantindo a simplicidade na comunicação e manipulação das informações nutricionais.

O módulo de Lembretes de Medicamentos lida com a criação e envio de notificações de lembretes para os usuários, ajudando-os a manter uma rotina de medicação adequada. Para gerenciar as notificações de maneira eficiente, o padrão Observer é implementado, permitindo que, sempre que um novo lembrete é criado ou atualizado, as notificações sejam enviadas automaticamente aos usuários nos horários configurados. Essa abordagem garante que o sistema seja proativo em manter os usuários informados e lembrados de suas medicações, melhorando a adesão ao tratamento e o controle de saúde.

> Camada de Dados

O módulo de Banco de Dados é encarregado de todas as operações de armazenamento, recuperação e manipulação de dados no sistema. Utilizando MongoDB, ele gerencia registros de saúde, histórico médico, dados nutricionais e informações do usuário, garantindo a integridade e segurança dos dados. As operações de CRUD (Create, Read, Update, Delete) são realizadas diretamente por meio de chamadas feitas pela camada de interação, permitindo uma comunicação rápida e segura. Devido à natureza já bem organizada do MongoDB em termos de acesso e manipulação de dados, não há a necessidade de aplicar um padrão de projeto nesta camada, o que mantém o design mais simples e eficiente.

> Camada de Complementação

A camada de Complementação lida com a integração com serviços externos, tornando a aplicação mais completa e versátil. O módulo de Integração com APIs Externas é responsável por conectar o sistema a APIs de localização e alimentação, permitindo o acesso a dados em tempo real. Para simplificar a comunicação com essas APIs, o padrão Facade é utilizado, fornecendo uma interface única que facilita o acesso consistente aos serviços externos, seja para listar médicos próximos ou para atualizar dados nutricionais.

O módulo de Integração com LLM, por sua vez, utiliza o framework Ollama para se comunicar com o servidor de Large Language Model, fornecendo respostas avançadas e personalizadas nas interações do chatbot. O padrão Facade também é empregado aqui para gerenciar a complexidade das chamadas ao servidor de LLM, garantindo uma interface simplificada para o restante do sistema. Isso permite que o chatbot interaja de maneira fluida e eficiente com os usuários, proporcionando uma experiência mais envolvente e enriquecida.


# Diagrama de Implementação

