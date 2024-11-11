# React Native

### O que é React

React é uma biblioteca de JavaScript que auxilia a criação de interfaces e de lógica de interface, com foco para o desenvolvimento web. A base do React é o JSX (JavaScript XML), que é uma extensão de sintaxe que permite escrever HTML diretamente no código JavaScript, permitindo a criação e organização facilitada de componentes HTML.

### Sobre o React Native 

O React Native é uma extensão da biblioteca React que permite a implementação de aplicativos móveis utilizando a lógica e a organização básica por trás do React. O React Native possui um conjunto de componentes que se traduzem diretamente em componentes nativos do sistema operacional, como `View`, `Text` e `Image`.
Esses componentes são interpretados pelo sistema operacional e renderizados diretamente na interface nativa, sem a necessidade de um navegador ou WebView.

## Instalação

### NodeJS e npm

NodeJS é essencial para rodar os projetos React Native, assim como o npm para gerenciamento de pacotes node.

### Windows

```powershell
# instala a fnm (Fast Node Manager, ou Gestor Rápido de Node)
winget install Schniz.fnm

# configurar o ambiente da fnm
fnm env --use-on-cd | Out-String | Invoke-Expression

# decarregar e instalar a Node.js
fnm use --install-if-missing 22

# verifica se a versão correta da Node.js está no ambiente
node -v # deve imprimir `v22.11.0`

# verifica se a versão correta da npm está no ambiente
npm -v # deve imprimir `10.9.0`
```
### Linux

```sh
# instala a fnm (Fast Node Manager, ou Gestor Rápido de Node)
curl -fsSL https://fnm.vercel.app/install | bash

# ativar a fnm
source ~/.bashrc

# decarregar e instalar a Node.js
fnm use --install-if-missing 22

# verifica se a versão correta da Node.js está no ambiente
node -v # deve imprimir `v22.11.0`

# verifica se a versão correta da npm está no ambiente
npm -v # deve imprimir `10.9.0`
```
##

### React Native CLI

Essencial para iniciar e gerenciar projetos React Native.

```sh
npm install -g react-native-cli
```

## Iniciando o Primeiro Projeto

```sh
npx react-native init MyNewApp
```

Este comando vai iniciar um projeto React Native novo em uma pasta chamada MyNewApp

Para executar o projeto, rode o seguinte comando na pasta que foi criada:

```sh
npx react-native run-android
```

## Exemplo básico

Neste exemplo básico, é dado um código em React Native que exibe uma mensagem e possui um botão que incrementa um contador.

```js
import React, { useState } from 'react'; // importa o React e o hook useState
import { Text, View, Button, StyleSheet } from 'react-native'; // importa os elementos básicos do React Native

// define o componente principal da aplicação
export default function App() {

  // usa o hook useState para criar um contador e uma função associada com o estado do contador
  const [count, setCount] = useState(0);

  // retonar o código "HTML" em formato JSX que será usado pela aplicação
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Hello World!</Text>
      <Text>Contador: {count}</Text>
      <Button title="Incrementar" onPress={() => setCount(count + 1)} />
    </View>
  );
}

// define estilos para os componentes usando StyleSheet.create do React Native
const styles = StyleSheet.create({
  // define o estilo do container
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#fff',
  },
  // define o estilo do título
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 20,
  },
});

```

***
# Django

Django é um framework de desenvolvimento web de alto nível para Python, que facilita a criação de aplicações web robustas, escaláveis e seguras. Ele foi criado com o objetivo de simplificar o desenvolvimento de projetos complexos, tornando-o mais rápido e produtivo. Django segue o princípio do DRY (Don’t Repeat Yourself – "Não se Repita") e promove o uso de padrões de desenvolvimento, como o MVC (Model-View-Controller) ou, mais especificamente, uma variação chamada MTV (Model-Template-View).

## Instalação
Por ser um framework web Python, Django requer que o Python esteja instalado. Obtenha a versão mais recente do Python em https://www.python.org/downloads/ ou com o gerenciador de pacotes do seu sistema operacional. Python inclui um banco de dados leve chamado SQLite, não sendo necessário configurar um banco de dados no primeiro momento. Para verificar se o python está instalado, e a sua versão:

``` bash
python --version
```

Esta é a maneira recomendada de instalar o Django.

  1.Instalar o pip. Se sua distribuição já tiver o pip instalado, talvez seja necessário atualizá-lo se ele estiver desatualizado. Se estiver desatualizado, a instalação não funcionará.

  2.Utilizar o venv. Esta ferramenta fornece ambientes Python isolados, que são mais práticos do que instalar pacotes em todo o sistema. Ela também permite instalar pacotes sem privilégios de administrador

  3.Após criar e ativar o ambiente virtual, digite na linha de comando:
  ```bash
  pip install django
  ```

  ## Criando um projeto
  Navegue até o diretório onde você quer que fique armazenado o seu projeto django e execute a seguinte linha de código:

  ```bash
  django-admin startproject myproject
  ```
  Este comando irá criar um projeto chamado mysite no diretório atual.

  A pasta do projeto criado terá a seguinte estrutura:

  ```
  myproject/
    manage.py
    myproject/
        __init__.py
        settings.py
        urls.py
        asgi.py
        wsgi.py
  ```

  Os arquivos e pastas criados são:

  `manage.py`: Um utilitário de linha de comando que permite que você interaja com este projeto Django de várias formas.

  `myproject/`: Um diretório que é o pacote Python real para seu projeto.

  `myproject/__init__.py`: Um arquivo vazio que informa ao Python que este diretório deve ser considerado um pacote Python.

  `myproject/settings.py`: Configurações para este projeto Django.

  `myproject/urls.py`: As declarações de URL para este projeto Django, um “índice” do seu site com Django.

  `myproject/asgi.py`: Um entry-point para servidores web compatíveis com ASGI para atender ao seu projeto.

  `myproject/wsgi.py`: Um entry-point para servidores web compatíveis com WSGI para atender ao seu projeto.

  ## Aplicação x Projeto
  
  Em Django, temos o conceito de aplicação, que nada mais é do que uma aplicação web que executa uma funcionalidade específica, como uma aplicação que mostra a cotação do dólar no dia, uma aplicação que exibe o carrinho do usuário. Um projeto é um conjunto de aplicações e configurações de um website, o projeto pode possuir várias aplicações, e uma aplicação pode existir em diferentes projetos.

  ## Exemplo Básico
  
  Para este exemplo, iremos criar uma página web que exige a mensagem "Hello World" na tela. Primeiramente devemos criar uma aplicação que irá executar esta funcionalidade, para isso, devemos navegar ao diretório em que está o arquivo manage.py e executar o seguinte comando:

  ```bash
  python manage.py startapp hello
  ```

  Este comando irá iniciar uma nova aplicação chamada hello, assim como um diretório da aplicação que será estruturado da seguinte maneira:
  ```
  hello/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py
  ```

Vamos agora escrever a primeira view(vizualização). Uma view contém as funções ou classes que processam as requisições e retornam as respostas para o usuário, seja uma página HTML ou uma resposta de API. É o responsável pela lógica de exibição dos dados. Abra o arquivo hello/views.py e coloque o seguinte código Python nele:

```python
from django.http import HttpResponse


def index(request):
    return HttpResponse("Hello world.")
```

Esta é a view mais básica possível no Django. Para acessá-la através do navegador, precisamos mapeá-la para uma URL, e para isso precisamos definir uma configuração de URL. Para definir um URLconf(configuração de URL) para a aplicação hello, crie um arquivo hello/urls.py com o seguinte conteúdo:

```python
from django.urls import path

from . import views

urlpatterns = [
    path("", views.index, name="index"),
]
```

O próximo passo é configurar o URLconf global no projeto mysite para incluir o URLconf definido em hello.urls. Para fazer isso, adicione uma importação para django.urls.include em mysite/urls.py e insira um include() na lista urlpatterns, assim teremos:

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("hello/", include("hello.urls")),
    path("admin/", admin.site.urls),
]
```

A função path() espera pelo menos dois argumentos: route e view. A função include() permite referenciar outros URLconfs.

Agora que você conectou uma view de índice ao URLconf, verifique se está tudo funcionando corretamente com o seguinte comando:

```bash
python manage.py runserver
```

Acesse o servidor que irá aparecer no Terminal (http://localhost:8000/hello/) através do navegador e você deverá ver o texto “Hello World.”, que você definiu na view index.

## Exemplo de Comunicação com Servidor

Neste exemplo mostraremos como configurar um back-end com Django REST Framework e um aplicativo front-end com React Native que se comunica com o servidor para realizar operações básicas de cadastro, listagem e exclusão de usuários.

### Criando e Configurando o Ambiente Virtual

1. Abra um terminal e crie um ambiente virtual para isolar as dependências do projeto:

   ```bash
   python3 -m venv env
   ```

2. Ative o ambiente virtual:

   - No Linux/macOS:

     ```bash
     source env/bin/activate
     ```

   - No Windows:

     ```bash
     .\myenv\Scripts\Activate
     ```

### Instalando Django e Django REST Framework

1. Instale o Django e o Django REST Framework:

   ```bash
   pip install django djangorestframework
   ```

### Criando o Projeto Django

1. Crie o projeto Django chamado `myproject` e entre no diretório:

   ```bash
   django-admin startproject myproject
   cd myproject
   ```

2. Crie uma aplicação chamada `users`:

   ```bash
   django-admin startapp users
   ```

### Configurando o Projeto Django

1. No arquivo `myproject/settings.py`, adicione `rest_framework` e a aplicação `users` à lista de aplicativos instalados:

   ```python
   INSTALLED_APPS = [
       ...,
       'rest_framework',
       'users',
   ]
   ```

2. Crie um modelo de usuário básico no arquivo `users/models.py`:

   ```python
   from django.db import models

   class User(models.Model):
       name = models.CharField(max_length=100)
       email = models.EmailField(unique=True)

       def __str__(self):
           return self.name
   ```

3. Em seguida, faça as migrações para criar a tabela no banco de dados:

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
### Configurando ALLOWED_HOSTS

O Django utiliza a configuração `ALLOWED_HOSTS` para proteger sua aplicação contra ataques de *Host Header Injection*, que podem ocorrer se o servidor aceitar solicitações de qualquer domínio. 

A configuração `ALLOWED_HOSTS` define uma lista de domínios ou endereços IP que têm permissão para acessar a aplicação Django.

1. No arquivo `myproject/settings.py`, localize a configuração `ALLOWED_HOSTS` e atualize-a para incluir os seguintes valores:

   ```python
   ALLOWED_HOSTS = ['127.0.0.1', 'localhost', '10.0.2.2']
   ```

2. **Explicação dos valores adicionados**:

   - **`127.0.0.1` e `localhost`**: Permitem que o Django responda a solicitações feitas do próprio computador local.
   - **`10.0.2.2`**: Esse endereço IP é usado para comunicação entre o emulador Android e o servidor de desenvolvimento Django. Como o emulador Android executa em uma máquina virtual, ele usa `10.0.2.2` para se conectar ao host (seu computador) quando o Django está em execução.


### Criando a API para o Modelo de Usuário

1. Crie um serializer para o modelo `User` em `users/serializers.py`:

   ```python
   from rest_framework import serializers
   from .models import User

   class UserSerializer(serializers.ModelSerializer):
       class Meta:
           model = User
           fields = ['id', 'name', 'email']
   ```

2. Crie uma ViewSet para expor as operações da API em `users/views.py`:

   ```python
   from rest_framework import viewsets
   from .models import User
   from .serializers import UserSerializer

   class UserViewSet(viewsets.ModelViewSet):
       queryset = User.objects.all()
       serializer_class = UserSerializer
   ```

3. Configure as rotas para a API em `users/urls.py`:

   ```python
   from django.urls import path, include
   from rest_framework.routers import DefaultRouter
   from .views import UserViewSet

   router = DefaultRouter()
   router.register(r'users', UserViewSet)

   urlpatterns = [
       path('', include(router.urls)),
   ]
   ```

4. Inclua as URLs da aplicação `users` no arquivo `myproject/urls.py`:

   ```python
   from django.contrib import admin
   from django.urls import path, include

   urlpatterns = [
       path('admin/', admin.site.urls),
       path('api/', include('users.urls')),
   ]
   ```

### Iniciando o Servidor Django

Inicie o servidor Django para confirmar que a API está funcionando:

```bash
python manage.py runserver
```

Agora, você poderá acessar a API em `http://127.0.0.1:8000/api/users/`. 

---

### Criando o Projeto React Native

1. Abra outro terminal e crie um novo projeto React Native:

   ```bash
   npx @react-native-community/cli@latest init UserApp
   cd UserApp
   ```

2. Instale o Axios para fazer requisições HTTP:

   ```bash
   npm install axios
   ```

### Criando o Arquivo `App.tsx` e Configurando o Front-end

1. Abra o arquivo `App.tsx` no editor de código e substitua o conteúdo pelo seguinte código, que inclui funcionalidades para listar, cadastrar e excluir usuários:

   ```typescript
   import React, { useState, useEffect } from 'react';
   import { View, Text, TextInput, Button, FlatList, StyleSheet, TouchableOpacity, Alert } from 'react-native';
   import axios from 'axios';

   interface User {
       id: number;
       name: string;
       email: string;
   }

   const App: React.FC = () => {
       const [users, setUsers] = useState<User[]>([]);
       const [name, setName] = useState('');
       const [email, setEmail] = useState('');

       // Função para buscar usuários da API
       const fetchUsers = async () => {
           try {
               const response = await axios.get<User[]>('http://10.0.2.2:8000/api/users/?format=json');
               setUsers(response.data);
           } catch (error) {
               console.error("Erro ao buscar usuários:", error);
           }
       };

       // Função para criar um novo usuário
       const createUser = async () => {
           try {
               await axios.post<User>('http://10.0.2.2:8000/api/users/?format=json', { name, email });
               setName('');
               setEmail('');
               fetchUsers();  // Atualiza a lista
           } catch (error) {
               console.error("Erro ao criar usuário:", error);
           }
       };

       // Função para excluir um usuário
       const deleteUser = async (id: number) => {
           try {
               await axios.delete(`http://10.0.2.2:8000/api/users/${id}/`);
               fetchUsers();  // Atualiza a lista
           } catch (error) {
               console.error("Erro ao excluir usuário:", error);
           }
       };

       // Confirmação de exclusão
       const confirmDelete = (id: number) => {
           Alert.alert(
               "Confirmar Exclusão",
               "Você tem certeza que deseja excluir este usuário?",
               [
                   { text: "Cancelar", style: "cancel" },
                   { text: "Excluir", onPress: () => deleteUser(id), style: "destructive" }
               ]
           );
       };

       useEffect(() => {
           fetchUsers();  // Carrega os usuários na inicialização
       }, []);

       return (
           <View style={styles.container}>
               <Text style={styles.title}>Cadastro de Usuários</Text>
               <TextInput
                   style={styles.input}
                   placeholder="Nome"
                   value={name}
                   onChangeText={setName}
               />
               <TextInput
                   style={styles.input}
                   placeholder="Email"
                   value={email}
                   onChangeText={setEmail}
                   keyboardType="email-address"
               />
               <Button title="Cadastrar" onPress={createUser} />
               <FlatList
                   data={users}
                   keyExtractor={(item) => item.id.toString()}
                   renderItem={({ item }) => (
                       <View style={styles.userContainer}>
                           <Text style={styles.user}>{item.name} - {item.email}</Text>
                           <TouchableOpacity onPress={() => confirmDelete(item.id)} style={styles.deleteButton}>
                               <Text style={styles.deleteText}>Excluir</Text>
                           </TouchableOpacity>
                       </View>
                   )}
                   ListEmptyComponent={<Text style={styles.empty}>Nenhum usuário cadastrado.</Text>}
               />
           </View>
       );
   };

   const styles = StyleSheet.create({
       container: {
           flex: 1,
           padding: 20,
           backgroundColor: '#fff',
       },
       title: {
           fontSize: 20,
           fontWeight: 'bold',
           marginBottom: 20,
       },
       input: {
           borderColor: '#ccc',
           borderWidth: 1,
           padding: 10,
           marginBottom: 10,
       },
       userContainer: {
           flexDirection: 'row',
           justifyContent: 'space-between',
           alignItems: 'center',
           paddingVertical: 10,
       },
       user: {
           fontSize: 16,
       },
       deleteButton: {
           backgroundColor: 'red',
           padding: 5,
           borderRadius: 5,
       },
       deleteText: {
           color: 'white',
           fontSize: 12,
       },
       empty: {
           textAlign: 'center',
           fontSize: 16,
           color: '#888',
           marginTop: 20,
       },
   });

   export default App;
   ```

### Testando o Aplicativo React Native

1. No terminal, inicie o aplicativo no emulador ou no dispositivo físico:

   - Para Android:

     ```bash
     npx react-native run-android
     ```

   - Para iOS (em um Mac):

     ```bash
     npx react-native run-ios
     ```

2. Com o backend rodando e o aplicativo aberto, você poderá cadastrar, listar e excluir usuários diretamente no app. 


# MongoDB
### O que é mongoDB?
O MongoDB é um sistema de banco de dados NoSQL orientado a documentos, conhecido por sua flexibilidade e escalabilidade. Ao invés de armazenar dados em tabelas e linhas como nos bancos de dados relacionais, ele usa documentos no formato JSON (JavaScript Object Notation) ou BSON (Binary JSON), permitindo uma estrutura de dados mais flexível e hierárquica. Cada documento pode conter diferentes tipos de dados, sendo adequado para lidar com grandes volumes de dados não estruturados ou semi-estruturados.

Algumas características do MongoDB incluem:
* Escalabilidade horizontal: permite a adição de novas máquinas para suportar maiores volumes de dados, distribuindo a carga entre vários servidores (sharding).
* Alta disponibilidade: com o uso de réplicas (replica sets), o MongoDB garante a continuidade do serviço mesmo em caso de falhas de hardware.
* Consultas avançadas: suporta consultas complexas, agregações e índices, o que possibilita operações avançadas de pesquisa.
* Modelagem de dados flexível: por não seguir esquemas rígidos, permite que diferentes documentos em uma coleção tenham estruturas distintas, o que facilita a adaptação do banco conforme os requisitos mudam.
### Instalação
[Link de Instalação](https://www.mongodb.com/try/download/community)
* Windows: o MongoDB fornece um instalador para Windows que pode ser baixado a partir da página de download do site oficial. Basta clicar no link de download e seguir as instruções na tela para instalar o MongoDB.
* macOS: o MongoDB também fornece um instalador para macOS que pode ser baixado a partir da página de download do site oficial. Além disso, o MongoDB também pode ser instalado usando o gerenciador de pacotes Homebrew. Para instalar o MongoDB usando o Homebrew, basta abrir o terminal e executar o seguinte comando: brew install mongodb.
* Linux: o MongoDB pode ser instalado em distribuições Linux usando o gerenciador de pacotes do sistema. Por exemplo, em sistemas baseados em Debian ou Ubuntu, você pode instalar o MongoDB executando o seguinte comando: sudo apt-get install mongodb. Em sistemas baseados em Red Hat ou CentOS, você pode instalar o MongoDB executando o seguinte comando: sudo yum install mongodb.

### Inicialização
Para Inicializar o mongoDB deve ser executado o seguinte comando:
```sh
mongod
```
Este comando irá inicializar o servidor do mongoDB em segundo plano
Enquanto ele estiver em execução, pode adicionar o parâmetro --logpath seguido do caminho de um arquivo de log. Por exemplo:
```sh
mongod --logpath /path/to/logfile.log
```
Conexão ao mongoDB
Basta abrir o Terminal e executar o seguinte comando:

```sh
mongo
```
### Criando e usando uma base de dados
Para criar uma base de dados basta utilizar o comando "use"

```sh
use mydatabase
```

Isso irá criar uma base de dados com nome "mydatabase"

Para criar uma coleção deve-se usar o comando db.createCollection com o nome da coleção

```sh
db.createCollection("mycollection")
```

### Lidando com documentos
Para inserir um documento em uma coleção basta utilizar o comando db.collection.insertOne
```python
db.mycollection.insertOne({
   name: "John Smith",
   age: 30,
   occupation: "software developer"
})
```

Para consultar documentos em uma coleção, você pode usar o comando db.collection.find, seguido de um filtro opcional.

```python
db.mycollection.find({ age: { $gt: 25 } })
```

Esse comando irá retornar todos os documentos da coleção mycollection com a campo age maior que 25.

Para atualizar um documento em uma coleção, você pode usar o comando db.collection.updateOne, seguido do filtro para encontrar o documento que você quer atualizar e das alterações que você quer fazer, exemplo:

```python
db.mycollection.updateOne({ name: "John Smith" }, { $set: { occupation: "web developer" } })
```

Para excluir um documento em uma coleção, você pode usar o comando db.collection.deleteOne, seguido do filtro para encontrar o documento que você quer excluir. Esse comando irá excluir o primeiro documento que corresponder ao filtro especificado.

```python
db.mycollection.deleteOne({ name: "John Smith" })
```

É possível excluir vários documentos de uma vez com o comando db.collection.deleteMany de maneira análoga ao deleteOne

***
# Ollama

Ollama é um framework que permite a execução local de modelos de linguagem (LLMs). O Ollama, ao executar um modelo, permite também que possam ser feitas requisições à esse modelo de maneira remota, a partir de um API Rest de acesso à maquina na qual o modelo LLM está sendo executado. O framework oferece diversos modelos de linguagem treinados em diferentes conjuntos de texto e quantizados em diferentes quantidades, o que permite flexibilidade de uso para diferentes aplicações.

## Primeiros Passos

### Instalação no Windows
Para instalar o Ollama no windows, o arquivo executável disponível na [página do Ollama](https://ollama.com/download/windows) deve ser baixado e instalado.

### Instação no Linux
Para instalar o Ollama no Linux, abra o terminal de comandos e execute o código:

```sh
curl -fsSL https://ollama.com/install.sh | sh
```

Este código vai baixar um script shell para Linux e instalar o ollama.

## Executar o Ollama

Para executar o Ollama sem inicializar a aplicação desktop, é usado o seguinte comando:

```sh
ollama serve
```

Se quiser iniciar um modelo específico (o Llama3.1 8B por exemplo):

```sh
ollama run llama3.1:8b
```

Uma lista de modelos que podem ser rodados pelo ollama está disponível em: [modelos Ollama](https://ollama.com/library)

## Rest API
O Ollama usa uma API Rest para rodar e gerenciar modelos.

### Gerando uma resposta

```sh
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.1",
  "prompt":"Por quê o céu é azul?"
}'
```

### Conversando com o modelo (Chat)

```sh
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.1",
  "messages": [
    { "role": "user", "content": "Por quê o céu é azul?" }
  ]
}'
```

A documentação completa da API está disponível em: [documentação Rest API Ollama](https://github.com/ollama/ollama/blob/main/docs/api.md)

## Biblioteca para python
Para integrar o Ollama com outros projetos, é fornecida uma biblioteca para python, que pode ser acessada em projetos python das versões 3.8+.

### Instalação

```sh
pip install ollama
```

### Uso

```python
import ollama
response = ollama.chat(model='llama3.1', messages=[
  {
    'role': 'user',
    'content': 'Por quê o céu é azul?',
  },
])
print(response['message']['content'])
```

***
# Outras Tecnologias
## Geolocation API

A Geolocation API é utilizada nos projetos React Native para obter a geolocalização do dispositivo.

### Instalação de dependências necessárias

```sh
npm install react-native-geolocation-service --save
```
Para utilizar a API, devemos habilitar as permissões do app. Para isso, devemos alterar o arquivo em `android/src/main/AndroidManifest.xml`:

```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

E então rodar `npx react-native run-android` para confirmar as alterações.

### Adicionando a geocalização ao app React Native

Abaixo um exemplo de um app básico com dois botôes: um que mostra a geolocalização do dispositivo e outro que é capaz de enviar a geolocalização para outro serviço.

```javascript
import React, {useState, useEffect} from 'react';
import {StyleSheet, View, Text,
  Button, PermissionsAndroid, Linking,
} from 'react-native';

import Geolocation from 'react-native-geolocation-service';

// Função para solicitar permissão de localização ao usuário
const requestLocationPermission = async () => {
  try {
    // Solicita a permissão de localização com uma mensagem personalizada
    const granted = await PermissionsAndroid.request(
      PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION,
      {
        title: 'Geolocation Permission', // Título da solicitação de permissão
        message: 'Can we access your location?', // Mensagem para o usuário
        buttonNeutral: 'Ask Me Later', // Botão para decidir depois
        buttonNegative: 'Cancel',
        buttonPositive: 'OK',
      },
    );
    console.log('granted', granted); // Loga o status da permissão

    if (granted === 'granted') {
      console.log('You can use Geolocation');
      return true; // Retorna true indicando sucesso na permissão
    } else {
      console.log('You cannot use Geolocation');
      return false; // Retorna false indicando falha na permissão
    }
  } catch (err) {
    return false; // Em caso de erro, retorna false
  }
};

// Componente principal do app
const App = () => {
  // Define um estado para armazenar a localização atual
  const [location, setLocation] = useState(false);

  // Função para verificar a permissão e, se permitido, obter a localização
  const getLocation = () => {
    const result = requestLocationPermission();
    result.then(res => { // Após a verificação, prossegue com a resposta
      console.log('res is:', res);
      if (res) { // Se a permissão for concedida
        Geolocation.getCurrentPosition(
          position => {
            console.log(position);
            setLocation(position); // Atualiza o estado com a localização atual
          },
          error => {
            // Trata erros no acesso à localização
            console.log(error.code, error.message);
            setLocation(false);
          },
          {enableHighAccuracy: true, timeout: 15000, maximumAge: 10000}, // Configurações de precisão e timeout
        );
      }
    });
    console.log(location); // Loga o estado de localização atualizado
  };

  // Função para abrir o Twitter e enviar a localização
  const sendLocation = () => {
    try {
      if (location) {// Se a localização estiver disponível
        const tweet = `latitude is ${location.coords.latitude} and longitude is ${location.coords.longitude}`;
        const url = `https://twitter.com/intent/tweet?text=${tweet}`;
        Linking.openURL(url); // Abre o link de tweet no Twitter
      }
    } catch (error) {
      console.log(error);
    }
  };
  return (
    <View style={styles.container}>
      <Text>Welcome!</Text>
      <View
        style={{marginTop: 10, padding: 10, borderRadius: 10, width: '40%'}}>
        <Button title="Get Location" onPress={getLocation} />
      </View>
      <Text>Latitude: {location ? location.coords.latitude : null}</Text>
      <Text>Longitude: {location ? location.coords.longitude : null}</Text>
      <View
        style={{marginTop: 10, padding: 10, borderRadius: 10, width: '40%'}}>
        <Button title="Send Location" onPress={sendLocation} />
      </View>
    </View>
  );
};

// Estilos para o componente
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
});
export default App;
```

[Tutorial detalhado](https://blog.logrocket.com/react-native-geolocation-complete-tutorial/)

## FoodData Central API

API para recuperar informações dos macronutrientes das comidas

A API disponibiliza dois endpoints: o endpoint Food Search (Pesquisa de alimentos), que apresenta os alimentos que correspondem aos critérios de pesquisa pretendidos, e o endpoint Food Details (Detalhes dos alimentos), que apresenta detalhes sobre um determinado alimento. 

### Uso básico

| URL             | Verb        | Purpose                                               |
|-----------------|-------------|-------------------------------------------------------|
| /food/{fdcId}   | GET         | Consulta detalhes de um item alimentar pelo ID FDC           |
| /foods          | GET \| POST | Consulta detalhes de múltiplos itens alimentares usando IDs FDC de entrada |
| /foods/list     | GET \| POST | Devolve uma lista de alimentos por páginas, no formato 'abreviado' |
| /foods/search   | GET \| POST | Devolve uma lista de alimentos que correspondem às palavras-chave de pesquisa |

### Exemplos
```sh
curl https://api.nal.usda.gov/fdc/v1/food/372189?api_key=DEMO_KEY
```
O número (372189) no exemplo acima deve ser um ID FoodData Central válido.
```sh
curl https://api.nal.usda.gov/fdc/v1/foods/list?api_key=DEMO_KEY
```
```sh
curl https://api.nal.usda.gov/fdc/v1/foods/search?api_key=DEMO_KEY&query=Cheddar%20Cheese
```
