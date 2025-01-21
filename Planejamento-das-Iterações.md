# 1ª Iteração

## Informações da Sprint

| Detalhe           | Informação         |
|-------------------|--------------------|
| Data de Início    | 14/11/2024         |
| Data de Término   | 28/11/2024         |
| Total de Pontos   | 29                 |
| Duração           | 14 dias            |
| Líder             | [Benjamim](https://github.com/ben-sabino)     |

## História Planejada da Sprint

| Backlog Item                      | Atividade                                     | Issues | Pontos | Conclusão |
|-----------------------------------|-----------------------------------------------|--------|--------|----------|
| **Histórico de Glicemia**         | Criar gráfico para monitorar níveis de glicose ao longo do tempo | [#1](https://github.com/ES2-UFPI/DiabeticHealth/issues/1)     | 2      | ✅ |
|                                   | Conectar com  o banco de dados | [#2](https://github.com/ES2-UFPI/DiabeticHealth/issues/2) | 2 | ✅ |
|                                   | Coletar dados a partir da interface gráfica | [#3](https://github.com/ES2-UFPI/DiabeticHealth/issues/3) | 2 | ❌ |
|                                   | Armazenar histórico   | [#5](https://github.com/ES2-UFPI/DiabeticHealth/issues/5)     | 2      | ❌ |
| **Cálculo de Dose de Insulina**   | Implementar cálculo ajustado para insulina     | [#6](https://github.com/ES2-UFPI/DiabeticHealth/issues/6)    | 2      | ✅ |
| **Cálculo de macronutrientes**      | Implementar conexão com a API de dados nutricionais | [#7](https://github.com/ES2-UFPI/DiabeticHealth/issues/7)   | 3      | ✅ |
|                                   | Implementar base de dados de alimentos válidos para consulta        | [#8](https://github.com/ES2-UFPI/DiabeticHealth/issues/8)    | 4      | ✅ |
| **Interface Básica** | Criar botões para cada funcionalidade | [#9](https://github.com/ES2-UFPI/DiabeticHealth/issues/9) | 1 | ✅ |
|                      | Criar menu | [#10](https://github.com/ES2-UFPI/DiabeticHealth/issues/10) | 3 | ✅ |
|                      | Criar tela de cada funcionalidade | [#11](https://github.com/ES2-UFPI/DiabeticHealth/issues/11) | 3 | ✅ |
| **Listagem de Alimentos**         | Criar lista de alimentos com macronutrientes   | [#12](https://github.com/ES2-UFPI/DiabeticHealth/issues/12)     | 2      | ✅ |
|                                   | Conectar com banco de dados nutricional        | [#4](https://github.com/ES2-UFPI/DiabeticHealth/issues/4)     | 3      | ✅ |

## Avaliação da Iteração

### Avaliação da Equipe

| **Integrante**  | **Atividades Desenvolvidas**                                 | **Pontuação** |
|-----------------|---------------------------------------------------------------|---------------|
| Benjamim de Pinho Sabino   | Gerenciou os integrantes da equipe, realizou a conexão com o banco de dados e implementou partes específicas da interface gráfica, como gráficos e mudança entre telas.      | 1          |
| Caio Burton Alves Alencar Pereira  | Integrou os códigos dos integrantes e coletou dados para criar uma base de dados para alimentar o aplicativo. | 1          |
| Paulo Henrique Rodrigues de Araújo   | Desenvolveu as telas e implementou as fórmulas para serem usadas nos cálculos do aplicativo. | 1          |
| Guilberth de Sousa Bruno       | Implementou o backend para comunicação com uma API (que acabou não sendo usada) e trabalhou na construção do banco de dados.   | 1          |

Observações:

- Todos os membros contribuiram para o projeto segundo suas atribuições, estudando os conteúdos quando necessário e não houve dificuldades em fazer com que os membros trabalhassem. Não houve atribuição de tarefas que não fosse cumprida, apesar de não conseguirmos alcançar 100% o objetivo da interação (#3 e #5 pendentes).

## Sprint Review

### Planejado

- Histórico de Glicemia: Criar gráfico para monitorar glicose, conectar ao banco e armazenar histórico de dados.
- Cálculo de Dose de Insulina: Implementar cálculo ajustado com base nos níveis de glicose e peso do usuário.
- Cálculo de Macronutrientes: Conectar com API nutricional e criar banco de alimentos para consultas sobre macronutrientes.
- Interface Básica: Criar botões, menu e telas para interação com o usuário no aplicativo.
- Listagem de Alimentos: Criar lista de alimentos com macronutrientes e conectá-la ao banco de dados nutricional.

### Implementado

- Cálculo de Dose de Insulina
- Cálculo de Macronutrientes
- Interface Básica
- Listagem de Alimentos

## Sprint Retrospective

### Problemas

- Pouco domínio das tecnologias utilizadas.
- Dificuldade no uso da API do USDA inicialmente escolhida, resultando na decisão de não utilizá-la.
- Necessidade de implementar a integração do back-end com a interface gráfica.

### Ações

- Expandir o conhecimento sobre as tecnologias envolvidas no projeto.
- Corrigir os dados incorretos de alguns alimentos cadastrados no banco de dados.
- Coletar os dados diretamente por meio da interface gráfica.
- Finalizar as issues em aberto.

# 2ª Iteração

## Informações da Sprint

| Detalhe           | Informação         |
|-------------------|--------------------|
| Data de Início    | 10/12/2024         |
| Data de Término   | 24/12/2024         |
| Total de Pontos   | 22                 |
| Duração           | 14 dias            |
| Líder             | [Paulo](https://github.com/PauloHenriqueRod)     |

## História Planejada da Sprint

| Backlog Item                      | Atividade                                     | Issues | Pontos | Conclusão |
|-----------------------------------|-----------------------------------------------|--------|--------|----------|
| **Histórico de Glicemia**         | Coletar dados a partir da interface gráfica | [#3](https://github.com/ES2-UFPI/DiabeticHealth/issues/3) | 1 |    ❌      |
|                                   | Armazenar histórico   | [#5](https://github.com/ES2-UFPI/DiabeticHealth/issues/5) | 1 |    ✅      |
| **Alarmes**                     | Criar sistema de cadastro de lembretes        | [#27](https://github.com/ES2-UFPI/DiabeticHealth/issues/27) | 2 |    ✅      |
|                                   | Implementar notificações de lembretes para medicamentos | [#28](https://github.com/ES2-UFPI/DiabeticHealth/issues/28) | 3 |    ✅      |
|                                   | Implementar notificações de lembretes para medir glicemia | [#29](https://github.com/ES2-UFPI/DiabeticHealth/issues/29) | 3 |    ✅      |
| **Registro de Pressão**           | Criar tela para registro de pressão arterial | [#30](https://github.com/ES2-UFPI/DiabeticHealth/issues/30) | 2 |    ✅      |
|                                   | Validar e salvar dados de pressão arterial no banco | [#31](https://github.com/ES2-UFPI/DiabeticHealth/issues/31) | 2 |    ❌      |
| **Histórico Médico**              | Criar funcionalidade para salvar histórico médico | [#32](https://github.com/ES2-UFPI/DiabeticHealth/issues/32) | 2 |    ✅      |
|                                   | Acesso a exames armazenados        | [#33](https://github.com/ES2-UFPI/DiabeticHealth/issues/33) | 1 |    ❌      |
| **Login**                         | Criar tela de login                           | [#34](https://github.com/ES2-UFPI/DiabeticHealth/issues/34) | 2 |    ✅      |
|                                   | Implementar autenticação segura               | [#35](https://github.com/ES2-UFPI/DiabeticHealth/issues/35) | 3 |    ❌      |


## Avaliação da Iteração

### Avaliação da Equipe

| **Integrante**  | **Atividades Desenvolvidas**                                 | **Pontuação** |
|-----------------|---------------------------------------------------------------|---------------|
| Benjamim de Pinho Sabino   | Trabalhou no desenvolvimento das telas, realizou a implementação dos testes criados.      | 1          |
| Caio Burton Alves Alencar Pereira  |  Trabalhou no Desenvolvimento das telas e integrações do banco de dados. | 1          |
| Paulo Henrique Rodrigues de Araújo   |  Gerenciou os integrantes da equipe e Trabalhou no Desenvolvimento das telas | 1          |
| Guilberth de Sousa Bruno       | Trabalhou na comunicação da aplicação com o servidor, implementou o envio do histórico médico para o servidor   | 1          |

Observações:

- Todos os membros contribuiram para o projeto segundo suas atribuições, estudando os conteúdos quando necessário e não houve dificuldades em fazer com que os membros trabalhassem. Não houve atribuição de tarefas que não fosse cumprida, apesar de não conseguirmos alcançar 100% o objetivo da interação (#3, #31, #33 e #35 pendentes).

## Sprint Review

### Planejado

- Histórico de Glicemia: Criar gráfico para monitorar glicose, conectar ao banco e armazenar histórico de dados.
- Alarmes: Criar sistema de cadastro de lembretes e notificações.
- Registro de Pressão: Criar registro e visualização de valores da pressão arterial.
- Histórico Médico: Possibilitar o armazenamento de históricos médicos na aplicação.
- Login: Tela de login.

### Implementado

- Alarmes
- Login
- Histórico de glicemia
- Registro de pressão

## Sprint Retrospective

### Problemas

- Pouco domínio das tecnologias utilizadas.
- Dificuldade na implementação dos testes.
- Dificuldade na realização da integração contínua
- Pouca integração do front-end com o back-end

### Ações

- Expandir o conhecimento sobre as tecnologias envolvidas no projeto.
- Melhorar a implementação dos testes e integração contínua.
- Coletar os dados diretamente por meio da interface gráfica.
- Finalizar as issues em aberto.

# 3ª Iteração

## Informações da Sprint

| Detalhe           | Informação         |
|-------------------|--------------------|
| Data de Início    | 14/01/2025         |
| Data de Término   | 21/01/2025         |
| Total de Pontos   | 22                 |
| Duração           | 7 dias            |
| Líder             | [Caio](https://github.com/CaioBurton)     |

## História Planejada da Sprint

| Backlog Item                          | Atividade                                                                                   | Issues | Pontos | Conclusão |
|---------------------------------------|---------------------------------------------------------------------------------------------|--------|---------------------|-----------|
| **Histórico de Glicemia**             | Coletar dados a partir da interface gráfica                                                 | [#3](https://github.com/ES2-UFPI/DiabeticHealth/issues/3) | 1                   |     ✅      |
| **Registro de Pressão**               | Validar e salvar dados de pressão arterial no banco                                         | [#31](https://github.com/ES2-UFPI/DiabeticHealth/issues/31) | 2                   |     ✅      |
|                                       | Testar a funcionalidade de registro de pressão arterial                    | [#47](https://github.com/ES2-UFPI/DiabeticHealth/issues/47)    | 1                   |     ✅      |
| **Histórico Médico**                  | Acesso a exames armazenados                                                                 | [#33](https://github.com/ES2-UFPI/DiabeticHealth/issues/33) | 1                   |     ❌      |
|                                       | Testar a funcionalidade de acesso a exames armazenados                     | [#49](https://github.com/ES2-UFPI/DiabeticHealth/issues/49)    | 1                   |      ❌     |
| **Login**                             | Implementar autenticação segura                                                             | [#35](https://github.com/ES2-UFPI/DiabeticHealth/issues/35) | 3                   |     ❌      |
|                                       | Testar a funcionalidade de autenticação segura                             | [#51](https://github.com/ES2-UFPI/DiabeticHealth/issues/51)    | 1                   |     ❌      |
| **Registro de Glicemia**              | Salvar e acessar histórico médico e relatórios de exames     | [#54](https://github.com/ES2-UFPI/DiabeticHealth/issues/54)    | 5                   |      ❌     |
| **Lembretes Personalizados de Saúde** | Desenvolver sistema de lembretes personalizados com dicas de saúde                          | [#55](https://github.com/ES2-UFPI/DiabeticHealth/issues/55)    | 5                   |    ✅       |
## Avaliação da Iteração

### Avaliação da Equipe

| **Integrante**  | **Atividades Desenvolvidas**                                 | **Pontuação** |
|-----------------|---------------------------------------------------------------|---------------|
| Benjamim de Pinho Sabino   | Trabalhou no desenvolvimento das telas, realizou a implementação dos testes criados.      | 1          |
| Caio Burton Alves Alencar Pereira  |  Trabalhou no Desenvolvimento das telas e integrações do banco de dados. | 1          |
| Paulo Henrique Rodrigues de Araújo   |  Gerenciou os integrantes da equipe e Trabalhou no Desenvolvimento das telas | 1          |
| Guilberth de Sousa Bruno       | Trabalhou na comunicação da aplicação com o servidor, implementou o envio do histórico médico para o servidor   | 1          |

Observações:

- apesar de não conseguirmos alcançar 100% do objetivo da sprint, todos os membros contribuíram para o projeto segundo suas atribuições, estudando os conteúdos quando necessário e não houve dificuldades em fazer com que os membros trabalhassem.

## Sprint Review

### Planejado

- Implementação de testes
- Integração com banco de dados
- Refatoramento do código

### Implementado

- Testes
- Refatoração de Código
- Integração contínua

## Sprint Retrospective

### Problemas

- Pouca implementação de novas funcionalidades.
- Dificuldade na integração com banco de dados
- Dificuldade na integração do backend com o frontend (conflito de versões)

### Implementação de Testes

| Nome         | Link                          |
|--------------|--------------------------------|
| Benjamim         | [#70](https://github.com/ES2-UFPI/DiabeticHealth/pull/70) |
| Caio        | [#73](https://github.com/ES2-UFPI/DiabeticHealth/pull/73/commits/2871b734c1020b5e0df320126b80d2b0682cd181) |
| Guilberth        | [#75](https://github.com/ES2-UFPI/DiabeticHealth/pull/75/commits/9560ab7a985a895d30a7f4c89351c2f6e02e7257) |
| Paulo          | [#64](https://github.com/ES2-UFPI/DiabeticHealth/pull/64) |

### Refatoração

| Nome         | Link                          |
|--------------|--------------------------------|
| Benjamim         |  |
| Caio        | [#73](https://github.com/ES2-UFPI/DiabeticHealth/pull/73/commits/2871b734c1020b5e0df320126b80d2b0682cd181) |
| Guilberth        | [#75](https://github.com/ES2-UFPI/DiabeticHealth/pull/75/commits/180d662b486b98ae0252f9cf3c828873d2678411) |
| Paulo          | [#60](https://github.com/ES2-UFPI/DiabeticHealth/pull/60/commits/6966dbfd69d5beec60dce974973e5716cedbe775) |

### Padrões de Projeto Adotados:

- Facade: Utilizado no código do Backend para comunicação da REST API a partir da biblioteca Django [#68](https://github.com/ES2-UFPI/DiabeticHealth/pull/68)
- Container-Presenter: Utilizado na tela de AdicionarMedicamentos [#74](https://github.com/ES2-UFPI/DiabeticHealth/pull/74/commits/82345c1d1e1c5d2dd200cdafc6b99add179689be)