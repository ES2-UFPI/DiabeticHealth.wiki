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
***
# MongoDB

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

_ADICIONAR DPS_

[FONTE](https://blog.logrocket.com/react-native-geolocation-complete-tutorial/)

## FoodData Central API

API para recuperar informações dos macronutrientes das comidas
_ADICIONAR USO BASICO_
[FONTE](https://fdc.nal.usda.gov/api-guide.html)