# React Native

### O que é React

React é uma biblioteca de JavaScript que auxilia a criação de interfaces e de lógica de interface, com foco para o desenvolvimento web. A base do React é o JSX (JavaScript XML), que é uma extensão de sintaxe que permite escrever HTML diretamente no código JavaScript, permitindo a criação e organização facilitada de componentes HTML.

### Sobre o React Native 

O React Native é uma extensão da biblioteca React que permite a implementação de aplicativos móveis utilizando a lógica e a organização básica por trás do React. O React Native possui um conjunto de componentes que se traduzem diretamente em componentes nativos do sistema operacional, como `_View_`, `_Text_` e `_Image_`.
Esses componentes são interpretados pelo sistema operacional e renderizados diretamente na interface nativa, sem a necessidade de um navegador ou WebView.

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
    'content': 'Why is the sky blue?',
  },
])
print(response['message']['content'])
```