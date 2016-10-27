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
````
* **sap.app** usado para especificar atributos específicos da aplicação
    * **id:** O domínio da nossa aplicação, mesmo valor atribuido ao `ComponentContainer` no `index.html`.
    * **type:** O tipo de arquivo que estamos configurando.
    * **i18n:** Define o caminho para o arquivo de internacionalização.
    * **title:** Titulo da aplicação.
    * **description:** Descrição do que a aplicação faz.
    * **applicationVersion:** A versão da aplicação.

sap.ui

The sap.ui namespace contributes the following UI-specific attributes:
technology: This value specifies the UI technology; in our case we use OpenUI5

deviceTypes: Tells what devices are supported by the app: desktop, tablet, phone (all true by default)

supportedThemes: An array containing a list of SAP themes supported by the app, for example sap_bluecrystal

sap.ui5

The sap.ui5 namespace adds OpenUI5-specific configuration parameters that are automatically processed by OpenUI5. The most important parameters are:
rootView: If you specify this parameter, the component will automatically instantiate the view and use it as the root for this component

dependencies: Here we declare the UI libraries used in the application

models: In this section of the descriptor we can define models that will be automatically instantiated by OpenUI5 when the app starts. Here we can now define the local resource bundle. We define the name of the model "i18n" as key and specify the bundle file by namespace. As in the previous steps, the file with our translated texts is stored in the i18n folder and named i18n.properties. We simply prefix the path to the file with the namespace of our app. The manual instantiation in the app component's init method will be removed later in this step.