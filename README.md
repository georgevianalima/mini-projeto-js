# Mini Projeto JavaScript – Gerenciador de Tarefas

Este projeto é um **mini gerenciador de tarefas** desenvolvido com **HTML, CSS e JavaScript**, utilizando o **json-server** para simular uma API REST local. Ele permite listar, pesquisar e criar tarefas, servindo como um excelente exemplo introdutório de integração entre front-end e uma API fake.

---

## 🎯 Objetivo do Projeto

O objetivo deste projeto é:

* Praticar a criação de interfaces com **HTML e CSS**
* Trabalhar com **JavaScript puro (Vanilla JS)**
* Simular um back-end utilizando o **json-server**
* Consumir dados de uma API local
* Compreender o fluxo básico de um CRUD (Create e Read)

---

## 🛠️ Tecnologias Utilizadas

* **HTML5** – Estrutura da aplicação
* **CSS3** – Estilização da interface
* **JavaScript** – Lógica da aplicação
* **Node.js / NPM** – Gerenciador de pacotes
* **json-server** – API fake para simular um back-end
* **Boxicons** – Ícones da interface

---

## 📁 Estrutura de Pastas do Projeto

```bash
mini-projeto-js/
│
├── index.html      # Estrutura principal da aplicação
├── index.css       # Estilos da aplicação
├── index.js        # Lógica em JavaScript
├── api.json        # Banco de dados fake (json-server)
├── package.json    # Configurações do projeto Node
└── node_modules/   # Dependências instaladas pelo NPM
```

---

## 🚀 Passo a Passo para Criar e Executar o Projeto

### 1️⃣ Criar a pasta do projeto

* Crie uma pasta em **Meus Documentos**
* Abra essa pasta no **Visual Studio Code**
* Dentro dela, crie a pasta:

```bash
mini-projeto-js
```

---

### 2️⃣ Criar os arquivos iniciais

Dentro da pasta `mini-projeto-js`, crie os seguintes arquivos:

* `index.html`
* `index.css`
* `index.js`
* `api.json`

---

### 3️⃣ Inicializar o projeto com NPM

No terminal, dentro da pasta do projeto, execute:

```bash
npm init -y
```

Esse comando cria automaticamente o arquivo `package.json` com as configurações padrão do projeto.

---

### 4️⃣ Instalar o json-server

Execute o comando abaixo para instalar o json-server:

```bash
npm install json-server@0.17.4
```

O json-server será responsável por simular uma API REST local.

---

### 5️⃣ Criar o arquivo `api.json`

Dentro do arquivo `api.json`, adicione o seguinte conteúdo:

```json
{
  "tarefas": [
    {
      "titulo": "Tarefa 1",
      "descricao": "Teste",
      "id": 1
    },
    {
      "titulo": "Tarefa 2",
      "descricao": "Teste",
      "id": 2
    }
  ]
}
```

Esse arquivo funciona como um **banco de dados fake**, onde as tarefas são armazenadas.

---

### 6️⃣ Executar o json-server

Para iniciar o servidor da API, execute:

```bash
npx json-server api.json --watch --port 3000
```

Após isso, a API estará disponível em:

```
http://localhost:3000/tarefas
```

---

## 🖥️ Funcionalidades da Aplicação

* 📋 **Listar tarefas** vindas da API
* 🔍 **Pesquisar tarefas** pelo título
* ➕ **Criar novas tarefas** através de um modal
* 💾 **Persistência de dados** usando o json-server

---

## 🧩 Explicação dos Arquivos

### `index.html`

* Estrutura principal da aplicação
* Campo de busca para filtrar tarefas
* Lista dinâmica de tarefas
* Modal para criação de novas tarefas
* Importação do CSS e do JavaScript

---

### `index.css`

* Responsável por toda a estilização da aplicação
* Layout moderno com cards para tarefas
* Estilização do modal, botões e campo de busca
* Uso de transições e efeitos de hover

---

### `index.js`

* Responsável pela lógica da aplicação
* Comunicação com a API (`fetch` no json-server)
* Funções para:

  * Buscar tarefas
  * Criar novas tarefas
  * Abrir e fechar o modal
  * Filtrar tarefas pelo campo de busca

---

## 📌 Observações Importantes

* O **json-server precisa estar rodando** para que a aplicação funcione corretamente
* Este projeto é indicado para **fins educacionais** e prática de conceitos básicos de front-end
* Não é necessário back-end real, pois a API é simulada

---

## 📚 Conclusão

Este mini projeto é ideal para quem está iniciando em **JavaScript** e deseja entender como funciona a integração entre uma interface web e uma API. Ele consolida conceitos importantes como organização de arquivos, consumo de dados e manipulação do DOM.

Sinta-se à vontade para evoluir o projeto adicionando edição, exclusão de tarefas ou melhorias visuais 🚀
