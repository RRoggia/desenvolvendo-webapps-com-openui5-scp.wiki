**Nosso objetivo é inicializar a biblioteca OpenUI5 e mostrar o texto “Olá Mundo” escrito na tela.**
### Criando estrutura do projeto

O primeiro passo é criar uma pasta que será a raiz do projeto. Dentro dela criaremos o arquivo [index.html](https://github.com/RRoggia/learning-openui5/blob/d397b1a79f84660ea20f03798a07612d5146cd2c/index.html).

### Inicializando OpenUI5
O `index.html` tem duas tags `<script>` que nos interessam. Na primeira tag estamos fazendo a inicialização(bootstrap) da biblioteca.
* `src` caminho de origem para a biblioteca.
* `data-sap-ui-theme` o tema que a aplicação vai usar. Escolhemos o **sap_belize**, também conhecido como Fiori 2.0
* `data-sap-ui-libs` declaração das bibliotecas do openui5. Declaramos a biblioteca **sap.m** pois vamos precisar de objetos do seu pacote mais adiante.
* `data-sap-ui-resourceroots` recebe um objeto com o **domínio** e o caminho para o arquivo `index.html`. No nosso caso é o caminho atual **"./"**

````html
...
	<script
		id='sap-ui-bootstrap'
		src="https://openui5.hana.ondemand.com/resources/sap-ui-core.js"
		data-sap-ui-theme='sap_belize'
		data-sap-ui-libs='sap.m'
		data-sap-ui-resourceroots='{"com.rroggia.openui5.demo" : "./"}' >
	</script>
...
````
### Olá Mundo
Na segunda tag `<script>` usamos o método `getCore()` da classe `sap.ui` para receber a instância `Core` da biblioteca e usamos ela para adicionar nossa função como ouvinte usando o metodo `attachInit()`, uma vez que a biblioteca for inicializada, nossa função será chamada.

Nossa função cria um objeto `Text` do pacote `sap.m` que declaramos na inicialização. A classe `sap.m.Text` tem uma atributo chamado `text` que recebe uma string, nesse caso **Olá Mundo**.

A classe `sap.m.Text` também estende(herda) a classe `sap.ui.core.Control` o que garante a ela o método `placeAt()` que recebe uma referencia para outro objeto ou um ID do DOM. Passamos o valor **content** porque o declaramos como `id` da tag `<body>`. Em outras palavras, estamos adicionando o texto **Olá Mundo** ao corpo do HTML.
````html
...
	<script>
		sap.ui.getCore().attachInit(function () {
			new sap.m.Text({
				text: "Olá Mundo"
			}).placeAt("content");
		});
	</script>
	<body class='sapUiBody' id='content'>
	</body>
````

Agora podemos subir em um servidor local e ver o resultado final.
!["Olá Mundo" escrito no canto superior esquerdo do browser](./images/cap1_resultado.png)