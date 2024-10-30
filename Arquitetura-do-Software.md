# Visão Geral

O "DiabeticHealth" utiliza uma arquitetura em camadas, projetada para um aplicativo móvel voltado ao gerenciamento de saúde. A abordagem top-down facilita a modularidade e a manutenção do sistema, organizando-o em quatro camadas principais, cada uma com suas responsabilidades:

# Arquitetura Proposta:
## Camada de Visualização

Desenvolvida em React Native, esta camada é responsável pela interface gráfica do aplicativo, proporcionando uma experiência de usuário fluida e interativa. Nela, o usuário pode visualizar dados de saúde, gráficos, e interagir com formulários de entrada de dados.


## Camada de Interação

Implementada em Django, essa camada faz a ponte entre o front-end e o back-end, utilizando APIs RESTful para a comunicação. Está subdividida em módulos específicos, cada um responsável por funcionalidades como autenticação, gerenciamento nutricional e cálculo de insulina. O padrão Adapter é utilizado para garantir a integração consistente com as funcionalidades de back-end.

## Camada de Dados

Gerenciada pelo MongoDB, essa camada cuida da persistência e armazenamento de informações de saúde, histórico médico e dados nutricionais dos usuários. MongoDB foi escolhido por sua flexibilidade e escalabilidade para lidar com grandes volumes de dados não estruturados e semi-estruturados.

## Camada de Complementação

Esta camada integra o sistema com microserviços adicionais, utilizando o framework Ollama para comunicação com LLMs (Large Language Models). As interações com o servidor de LLM são feitas via APIs REST, permitindo que o chatbot do aplicativo forneça respostas mais avançadas e contextualizadas aos usuários. A comunicação entre essas camadas ocorre por meio de APIs internas usando JSON, garantindo interoperabilidade, escalabilidade e segurança na troca de dados.

# Diagrama de Implementação

