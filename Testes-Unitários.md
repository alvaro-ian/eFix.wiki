## Configurando Jest

Para rodar os testes utilizaremos o Jest, um runner de testes unitários para JavaScript tido como o padrão e o Supertest que serve para realizar ou simular requisições HTTP para a API.
Para instalar execute
```
npm install   jest supertest --save-dev
```

Crie uma pasta `__tests __`. Nesta pasta irão nossas suítes de teste que o Jest executará. Crie um arquivo *routes.test.js* com o seguinte conteúdo:
```
const supertest = require('supertest');
//importa os módulos e aqruivos necessários
const server = require('../app');
const request = supertest(server);

//o que será executado antes de todos os testes
beforeAll(async () => {
   console.log('Iniciando TDD com jest!');
});

//o que será executado após todos os testes
afterAll(() => {
console.log('servidor fechado');
});

describe('inicio dos testes', () => {
   //descrição do caso de testes
   test('acessa a rota da teste e verifica o conteúdo que é exibido ', async () => {
      //qual a rota que ele deve acessar e qual requisição deve fazer
      const response = await request.get('/test');
      //se todos esses passos passarem, verifica o conteúdo exibido dentro desta rota
      expect(response.text).toContain("TDD funcionando!");
   });
});
```
Experimente agora rodar seu teste. Adicione ao seu arquivo *package.json* na parte de scripts o seguinte conteúdo:
```
"scripts": {
    "test": "jest --watchAll"
  },
```
Agora tente executar `npm test`.<br>
Claramente irá falhar, pois ainda não implementamos o servidor para receber e tratar a requisição, mas isso é a ideia de Teste Drive Development. Fazer o teste primeiro, que irá falhar, depois fazê-lo passar no teste implementando o que está sendo testado. <br>
Agora com o básico feito, vamos criar uma aplicação básica para fazer nosso teste passar. Crie um arquivo chamado *app.js* ao lado da pasta `__tests__` e cole o seguinte código:
```
const http = require('http');

const server = http.createServer()

server.listen(3000);

const express = require('express');

const app = express();
const router = express.Router();

const test = router.get('/test', function (req, res, next) {
    res.status(200).send({
        title: "Node Express API",
        version: "0.0.1"
    });
});

app.use('/', test);
```

Agora basta executar o comando `npm test` e pronto, o teste será rodado.

## Teste Update de Serviços

Esse teste é referente a Issue [#94](https://github.com/ES2-UFPI/eFix/issues/94) feita por Edson Cavalcante de Albuquerque Bisneto. O código referente ao teste pode ser visualizado abaixo e em [app.test.js](https://github.com/ES2-UFPI/eFix/blob/dev/__tests__/app.test.js): 
```
import api from '../src/services/API';


it('Update Serviço', async (done) => {

  var json = {
    categoria: "Encanador",
    descricao: "Troco canos",
    id_prestador: "9e73686573656ae66d7a99e3fbbb2912802a3ff0da9d856f75bb8e31c73219ec",
    id_servico: "e81daf8fbc2af021a87a9340c33572aa7def531a6d330ecb66c2bd42a0d89cf1",
    nome: "Troca de Canos",
    preco: "130"
  }

  var x = null;

  try{
    const response = await api.updateService(json);
    x = response;
  }
  catch(response){
      console.log("Error: " + x.status);
  }

  expect(x.status).toBe(406);
});
```
<p align="justify">    O intuito deste teste é verificar se é possível atualizar os dados de um serviço na API inserindo um id de serviço inexistente. Caso seja possível, o valor recebido da API na constante response.status seria igual a 200 e seria criado um serviço inválido com o id correspondente no banco de dados, caso o contrário retornaria o número 406 e seria enviado no reponse uma mensagem afirmando a invalidez.</p>

## Teste Criação de Serviço na API sem Id de Prestador

Esse teste foi desenvolvido na Issue [#100](https://github.com/ES2-UFPI/eFix/issues/100) feita por Caio Bruno Brito de Medeiros. O código referente ao teste pode ser visualizado abaixo e em [app.test.js](https://github.com/ES2-UFPI/eFix/blob/dev/__tests__/app.test.js): 
```
it('Create service with wrong id_prestador', async (done) => {

   var json = {
    categoria: "Encanador",
    descricao: "Troco canos",
    id_prestador: "1233686573656ae66d7a99e3fbbb2912802a3ff0da9d856f75bb8e31c73219ec",
    id_servico: "e81adf8fbc2af021a87a9340c33572aa7def531a6d330ecb66c2bd42a0d89cf1",
    nome: "Troca de Canos",
    preco: "130"
  }

   var x = null;

   try{
    const response = await api.updateService(json);
    x = response;
  }
  catch(response){
      console.log("Error: " + x.status);
  }

   expect(x.status).toBe(406);
  done();
});
```
<p align="justify">    O intuito deste teste é verificar se é possível criar um serviço na API inserindo um id de Prestador inexistente. Caso seja possível, o valor recebido da API na constante response.status seria igual a 200 e seria criado um serviço inválido com o id correspondente no banco de dados, caso o contrário retornaria o número 406 e seria enviado no reponse uma mensagem afirmando a invalidez. O teste foi desenvolvido devido ao fato de erros anteriores permitirem que se criassem serviços com id de Prestador invalido, o que causou inúmeras complicações no desenvolvimento, sendo então corrigido</p>

## Teste de CRUD de Horário de prestador
Foi testado as operações básicas de Criar, Ler, Atualizar e Deletar horários de um prestador, tanto teste para dar certo quanto para darem errado, mas um erro esperado, resultando em dois testes para cada funcionalidade. Ao todo estes 8 testes foram feitos referentes ao que foi implementado na issue [#40](https://github.com/ES2-UFPI/eFix/issues/40). O testes podem ser encontrados no arquivo [schedule.tests.js](https://github.com/ES2-UFPI/eFix/blob/dev/api/__tests__/integration/schedule.test.js) que são definidos com a função `it()`.

## Teste update de prestador com id inválido
Foi feito um teste para a requisição da API de atualizar informações de um prestador na [issue 102](https://github.com/ES2-UFPI/eFix/issues/102). Primeiramente foi desenvolvido o teste e em seguida a solução para o teste, seguindo o processo TDD. Detalhes de implementação e código podem ser vistos nos commits da issue referida anteriormente.

Com a implementação do teste foi corrigido um erro existente na requisição que permitia que fosse feito um update para um prestador de serviço inexistente no banco de dados. Teste desenvolvido por Álvaro Ian de Andrade Sousa.