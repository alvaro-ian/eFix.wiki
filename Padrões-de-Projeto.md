Os seguintes Padrões de Projeto (Design Patterns) foram utilizados no desenvolvimento do eFix, segue uma breve descrição dos padrões e como foram implementados no desenvolvimento.

## Singleton
O Singleton é uma padrão criacional extremamente simples e útil que especifica que para uma classe deve existir apenas uma instância de objeto dela que será usada em toda a aplicação, definindo assim um ponto central de acesso a essa instância.

Exemplo de um Singleton em Java:
```
public class Singleton {
	private static Singleton instancia;

	private Singleton() {
	}

	public static synchronized Singleton obterInstancia() {
		if (instancia == null) {
			instancia = new Singleton();
		}
		return instancia;
	}
}
```
Suas principais vantagens são que ele proporciona um maior controle de acesso às propriedades e métodos da classe em questão e que reduz o consumo de memória, por estabelecer que exista apenas uma instância de tal classe. Uma desvantegem é que com ele não é possível inibir o acesso a essa classe, já que qualquer parte do código pode obter sua instância e ganhar acesso aos dados.

No **eFix** esse padrão foi implementado pela API, pois ela possui apenas uma instância tratada no arquivo API.js e pode ser acessada dessa forma por qualquer parte do código, centralizando em si todas as requisições a serem feitas para se comunicar com o banco de dados.

## Proxy

O Padrão de projeto Proxy é um padrão Estrutural definido pelo GoF (Gang of Four). O seu objetivo principal é encapsular um objeto através de um outro objeto que possui a mesma interface, de forma que o segundo objeto, conhecido como “Proxy”, controla o acesso ao primeiro, que é o objeto real.

Abaixo vemos um diagrama que exemplifica visualmente o padrão Proxy.

![Diagrama_padrao_proxy](https://arquivo.devmedia.com.br/artigos/Ricardo_Teixeira/Ricardo_Rodrigues/patproxyfig01.jpg)

As vantagens desse padrão são que ele permite deixar transparente o local (endereço) do objeto real. O cliente não precisa conhecer se o objeto é remoto ou não, este tipo de proxy é conhecido como Remote Proxy. Também é útil para realizar otimizações, como cache de objetos. Também pode ser implementado rotinas de logs e controle de acesso (segurança). Este tipo de proxy é conhecido como Virtual Proxy.

No **eFix** esse padrão foi implementado pelo objeto instanciado no arquivo [API.js](https://github.com/ES2-UFPI/eFix/blob/dev/src/services/API.js). O objeto funciona como um Proxy para o real objeto que realiza as requisições HTTP para a API remota, escondendo e tornando transparente para o cliente que vá utilizar seus métodos toda a complexidade das requisições, permitindo que o cliente apenas passe o que quer requisitar ou enviar para a API e ele se encarrega de realizar a operação pedida e devolver a resposta da requisição enviada pelo servidor.