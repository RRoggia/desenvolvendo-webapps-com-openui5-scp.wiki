**Objetivo desse capítulo é aplicar a identidade visual do Fiori na nossa aplicação.**
### Casca de uma aplicação Fiori
Para melhorar a experiência do nosso usuário, podemos deixa-lo parecido com uma aplicação Fiori. Para isso podemos usar o elemento `sap.m.Shell` como elemento raiz da nossa aplicação, portanto precisamos alterar nosso `index.html`.

````html 
    <script>
        sap.ui.getCore().attachInit(function () {
            new sap.m.Shell().placeAt("content");            
        });
    </script>
````
Nosso app agora parece bem melhor mas as informações da palestra sumiram, antes de arrumarmos isso, vamos adicionar o conceito do **Componente** ao nosso aplicativo.

O papel do **componente** é transformar nossa aplicação independente do `index.html` assim poderemos rodar ela em diferentes ambientes como o Fiori Launchpad. O **componente** vai conter toda as configurações iniciais da nossa aplicação. Vamos criar o arquivo `Component.js` no caminho raiz do nosso projeto.
````javascript
    sap.ui.define([
         "sap/ui/core/UIComponent"
         ], function(UIComponent) {
            "use strict";
 
            return UIComponent.extend("com.rroggia.openui5.demo.Component", {
         
                metadata:{
                    manifest: "json"
                 },
                
                init: function() {
                    UIComponent.prototype.init.apply(this, arguments);
                }

            });
        }
    );
````

No código acima, definimos um modulo que tem como dependência a classe `sap.ui.core.UIComponent` parecido com o **controller** estendemos a classe usando o método `extend()`.

O atributo `metadata` indica que as configurações iniciais do app, serão obtidas do arquivo `manifest.json` que criaremos depois. O método `init()` inicializa nossa aplicação com os parâmetros do método `apply()`.

Agora que nossa aplicação vai ser inicializada por um componente, precisamos dizer para o elemento `sap.m.Shell` do `index.html` que ele precisa se preparar para receber o componente, para tal usaremos o `sap.ui.core.ComponentContainer` que vai 'enpacotar' nosso componente. O atributo `name` vai referenciar qual é o pacote do `Component.js`.
```` html
    <script>
        sap.ui.getCore().attachInit(function () {
            new sap.m.Shell({
                app: sap.ui.core.ComponentContainer({
                    name:"com.rroggia.openui5.demo"
                })
            }).placeAt("content");            
        });
    </script>
````

### Configurações da aplicação
Para separar as configurações necessárias da nossa aplicação do código vamos criar o arquivo `manifest.json`. O **manifesto** também é conhecido como **descriptor** ou **app descriptor**.
````json
{
    "_version": "1.1.0",
	
    "sap.app": {
        "_version": "1.1.0",
        "id": "com.rroggia.openui5.demo",
        "type": "application",
        "i18n": "i18n/i18n.properties",
        "applicationVersion": {
            "version": "1.0.0"
        },
        "title": "{{appTitle}}"
    },

    "sap.ui": {
        "_version": "1.1.0",
        "technology": "UI5",
        "deviceTypes": {
            "desktop": true,
            "tablet": true,
            "phone": true
        },
        "supportedThemes": [
            "sap_belize"
        ]
    },

    "sap.ui5": {
        "_version": "1.1.0",
        "rootView": {
        	"viewName": "com.rroggia.openui5.demo.view.Palestras",
        	"type": "XML"
        },
        "dependencies": {
            "minUI5Version": "1.30.0",
            "libs": {
                "sap.ui.core": {},
                "sap.m": {}
            }
        },
        "models": {
            "i18n": {
                "type": "sap.ui.model.resource.ResourceModel",
                "settings": {
                	"bundleName": "com.rroggia.openui5.demo.i18n.i18n"
                }
            }
        },
        "contentDensities": {
            "compact": true,
            "cozy": true
        }
    }
}
````
* **sap.app** Usado para especificar atributos específicos da aplicação
    * **id:** O **domínio** da nossa aplicação, mesmo valor atribuido ao `ComponentContainer` no `index.html`.
    * **type:** O tipo de arquivo que estamos configurando.
    * **i18n:** Define o caminho para o arquivo de internacionalização.
    * **title:** Titulo da aplicação.
    * **description:** Descrição do que a aplicação faz.
    * **applicationVersion:** A versão da aplicação.
* **sap.ui** Usado para especificar atributos específicos da interface do usuário
    * **technology:** Define a tecnologia que está sendo usada.
    * **deviceTypes:** Os dispositivos que a aplicação é suporta
    * **supportedThemes:** Os temas que a aplicação suporta
* **sap.ui5** Configurações que serão processadas pelo OpenUI5 quando inicializar o app.
    * **rootView:** Define a **view** que o componente vai instanciar ao inciar.
    * **dependencies:** Declaração das bibliotecas usadas no app.
    * **models:** Instancia automaticamente os **modelos** declarados aqui. Normalmente o **modelo** de internacionalização é declarado aqui.

Agora se inicializarmos a aplicação nossa **view** é instanciada dentro do `Shell`.

### Melhorando a experiência do usuário
Primeiro vamos criar uma hierarquia na nossa **view** usando o elemento `sap.m.App`. Esse elemento tem a **aggregation** (recebe 0 ou n objetos) `pages` que é usado como container para as telas de aplicação mobile(`sap.m.Page`). A aggregation `pages` recebe o objeto `sap.m.Page` que é importante por três motivos:
* Adiciona atributos necessários para a visualização no mobile.
* Habilita navegação entre as `Pages`.
* A `sap.m.Page` também tem o atributo `title` que usamos para adicionar um Título.
````xml
<mvc:View xmlns="sap.m" xmlns:mvc="sap.ui.core.mvc" controllerName="com.rroggia.openui5.demo.controller.Palestras">
    <App>
        <pages>
            <Page title="Sap Inside Track Novo Hamburgo 2016">
                <Text text="Inicio"/>
                <Text text="{agenda>/inicio}"/>
                <Text text="Fim"/>
                <Text text="{agenda>/fim}"/>
                <Text text="Track técnica (A)"/>
                <Text text="{agenda>/trackA/assunto}"/>
                <Text text="Palestrante"/>
                <Text text="{agenda>/trackA/palestrante}"/>
                <Text text="Track técnica (B)"/>
                <Text text="{agenda>/trackB/assunto}"/>
                <Text text="Palestrante"/>
                <Text text="{agenda>/trackB/palestrante}"/>
            </Page>
        </pages>
    </App>
</mvc:View>
````
Para melhorar a apresentação do conteúdo vamos adicionar nossos textos em uma tabela. O elemento `sap.m.Table` tem a **aggregation** `columns` que define a estrutura da tabela (colunas) e a **aggregation** `items` que podemos vincular nosso conteúdo.
````xml
<mvc:View xmlns="sap.m" xmlns:mvc="sap.ui.core.mvc" controllerName="com.rroggia.openui5.demo.controller.Palestras">
    <App>
        <pages>
            <Page title="Sap Inside Track Novo Hamburgo 2016">

                <Table>
                   <columns>
                       <Column>
                           <Text text="Inicio"/>
                       </Column>
                       <Column>
                           <Text text="Fim"/>
                       </Column>
                       <Column>
                           <Text text="Track funcional (A)"/>
                       </Column>
                       <Column>
                           <Text text="Palestrante"/>
                       </Column>
                       <Column>
                           <Text text="Track funcional (B)"/>
                       </Column>
                       <Column>
                           <Text text="Palestrante"/>
                       </Column>
                   </columns>
                   <items>
                       <ColumnListItem>
                           <cells>
                               <Text text="{agenda>/inicio}"/>
                               <Text text="{agenda>/fim}"/>
                               <Text text="{agenda>/trackA/assunto}"/>
                               <Text text="{agenda>/trackA/palestrante}"/>
                               <Text text="{agenda>/trackB/assunto}"/>
                               <Text text="{agenda>/trackB/palestrante}"/>
                           </cells>
                       </ColumnListItem>
                   </items>
               </Table>
            </Page>
        </pages>
    </App>
</mvc:View>
```` 

### Mais dados
Um evento não é composto somente de uma palestra então vamos aprimorar nosso `palestras.json` para receber toda a agenda do evento.
````json
{
	"agenda":[
		{
			"inicio":"19h15",
			"fim":"19h45",
			"trackA":
				{
					"assunto":"A transformação digital para pequenas e médias empresas SAP Business One",
					"palestrante":"Rodrigo Feula"
				},
			"trackB":
				{
					"assunto":"Desenvolvendo web apps com Openui5 e implantação em HANA Cloud Platform",
					"palestrante":"Renan Roggia"
				}
		},
		{
			"inicio":"19h50",
			"fim":"20h20",
			"trackA":
				{
					"assunto":"Design Thinking para o Planejamento Estrátegico Organizacional",
					"palestrante":"Matheus Souza e Márcio Martins"
				},
			"trackB":
				{
					"assunto":"De CDS Views para Smart Templates criando um visualizador de Nfe em 30min",
					"palestrante":"Samuel Armbrust"
				}
		},
		{
			"inicio":"20h45",
			"fim":"21h10",
			"trackA":
				{
					"assunto":"Como a expêriencia transforma nossa rotina: uma palestra sobre UX",
					"palestrante":"Deyse Daneze"
				},
			"trackB":
				{
					"assunto":"Arquitetura e Padrão de Projetos em ABAP",
					"palestrante":"Licaro Dorneles"
				}
		},
		{
			"inicio":"21h15",
			"fim":"21h45",
			"trackA":
				{
					"assunto":"Assistência ao Usuario na SAP",
					"palestrante":"Marina Sette e Aline Kuhn"
				},
			"trackB":
				{
					"assunto":"Internet das coisas e suas possibilidades",
					"palestrante":"Carolina Darski"
				}
		}
	]
}
````

Se estamos modelando um evento faz sentido mudarmos o nome do nosso **model** de **agenda** para **evento**.
````javascript
...
onInit: function() {
				var oModel = new JSONModel();
				oModel.loadData(this.pegaCaminhoArquivoPalestras(), "", false);
				this.getView().setModel(oModel, "evento");
			},
...
````
Agora que alteramos o nome do **model** precisamos atualizar o **bind** da **view**. Porém, ao invés de acessar somente um  objeto queremos acessar um array deles. Então podemos fazer um **bind** em uma **aggregation** que ela vai iterar o array e podemos acessar todos os objetos.
````xml
<mvc:View xmlns="sap.m" xmlns:mvc="sap.ui.core.mvc" controllerName="com.rroggia.openui5.demo.controller.Palestras">
    <App>
        <pages>
            <Page title="Sap Inside Track Novo Hamburgo 2016">

                <Table items="{evento>/agenda/}">
                   <columns>
                       <Column>
                           <Text text="Inicio"/>
                       </Column>
                       <Column>
                           <Text text="Fim"/>
                       </Column>
                       <Column>
                           <Text text="Track funcional (A)"/>
                       </Column>
                       <Column>
                           <Text text="Palestrante"/>
                       </Column>
                       <Column>
                           <Text text="Track funcional (B)"/>
                       </Column>
                       <Column>
                           <Text text="Palestrante"/>
                       </Column>
                   </columns>
                   <items>
                       <ColumnListItem>
                           <cells>
                              <Text text="{evento>inicio}"/>
                              <Text text="{evento>fim}"/>
                              <Text text="{evento>trackA/assunto}"/>
                              <Text text="{evento>trackA/palestrante}"/>
                              <Text text="{evento>trackB/assunto}"/>
                              <Text text="{evento>trackB/palestrante}"/>
                             </cells>
                       </ColumnListItem>
                   </items>
               </Table>
            </Page>
        </pages>
    </App>
</mvc:View>
````
Como resultado final alcançaremos essa aplicação.
![foto da aplicação final](https://raw.githubusercontent.com/wiki/RRoggia/sapInsideTrackNH2016/images/cap3_result.PNG)
