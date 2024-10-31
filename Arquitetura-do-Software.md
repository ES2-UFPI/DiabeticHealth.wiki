# Visão Geral

O "DiabeticHealth" adota uma arquitetura em camadas, organizada para facilitar a modularidade e eficiência do sistema. Suas principais camadas e funções são:

**Camada de Visualização**: Desenvolvida em React Native, esta camada lida com a interface gráfica, oferecendo interatividade e uma experiência responsiva ao usuário.

**Camada de Interação**: Implementada em Django, serve de ponte entre o front-end e o back-end, com módulos para autenticação de usuário, gerenciamento nutricional e lembretes de medicamentos. O padrão Facade é aplicado no módulo de autenticação para simplificar o acesso, enquanto o Observer é usado nos lembretes para envio automático de notificações.

**Camada de Dados**: Utiliza MongoDB para armazenamento dos registros de saúde e histórico médico, gerenciando as operações de dados diretamente, de forma segura e eficiente.

**Camada de Complementação**: Integra o sistema a serviços externos, como APIs de localização e alimentos, e ao servidor de LLM por meio do Ollama, utilizando o padrão Facade para facilitar o acesso a esses serviços.

Essa estrutura modular garante comunicação eficiente, manutenção simplificada e escalabilidade para futuras expansões do sistema.

<p align="center">
  <img src="https://github.com/user-attachments/assets/766910b2-5988-4f4c-bb6a-55bdd9d44bbf" alt="arquitetura" width="500">
</p>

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

# Diagrama de Implantação

<p align="center">
  <img src="https://github.com/user-attachments/assets/75bba79b-ad39-4a0b-96cc-2af28a9492cd" alt="implantacao" width="700">
</p>

O diagrama de implantação do "DiabeticHealth" descreve a comunicação segura (via HTTPS) entre os principais componentes do sistema: cliente, servidor, banco de dados e APIs externas.

O Cliente é o aplicativo móvel utilizado pelos usuários para acessar funcionalidades, como visualização de dados de saúde. Ele se comunica com o Servidor, que centraliza a lógica de negócios e processa as requisições do cliente, retornando dados e gerenciando operações.

O Banco de Dados (MongoDB) armazena informações sensíveis dos usuários, como históricos médicos, sendo acessado pelo servidor de forma segura via HTTPS. As APIs Externas fornecem dados nutricionais e de localização, integrando-se ao servidor para complementar a experiência do usuário.

Esse uso de HTTPS em todas as conexões garante a segurança dos dados em trânsito, tornando o sistema escalável e confiável.

# Definição Tecnológica

O projeto **DiabeticHealth** utilizará as seguintes tecnologias para implementação:

| Componente       | Tecnologia      | Linguagem   |
|------------------|-----------------|-------------|
| Cliente          | React Native    | JavaScript  |
| Servidor (API)   | Django          | Python      |
| Banco de Dados   | MongoDB         | NoSQL       |

Além dessas tecnologias principais, serão utilizados outros serviços gratuitos para o desenvolvimento e a implantação do sistema:

- **Visual Studio Code**: Editor de código-fonte principal para o desenvolvimento.
- **Render**: Plataforma gratuita para a hospedagem do back-end (Django) e do banco de dados (MongoDB), adequada para ambientes de teste e produção de pequeno porte.
- **Expo**: Plataforma que facilita o desenvolvimento e teste de aplicativos móveis com React Native.
- **Ollama**: Framework para integração com o modelo de linguagem LLM (Large Language Model), utilizado no chatbot do aplicativo.

Essas tecnologias foram escolhidas para proporcionar um ambiente de desenvolvimento acessível, escalável e eficiente, visando oferecer uma experiência robusta e responsiva para o usuário final.