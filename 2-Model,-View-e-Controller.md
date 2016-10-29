**Nosso objetivo é separar logicamente nossos arquivos de dados, lógica de negócio e componentes de tela.**

### Visualização das palestras
Agora que já inicializamos nossa aplicação web, podemos começar a montar a agenda de um evento. 

Nossa agenda vai conter as seguintes informações das palestra:
* **inicio**: Horário que a palestra vai começar
* **fim**: Horário de termino da palestra
* **track A**: Contem as informações(**Assunto** e **Palestrante**) da track A.
* **track B**: Contem as informações(**Assunto** e **Palestrante**) da track B.

Nesse caso já podemos começar a criar os textos no nosso `index.html`.

````javascript
    new sap.m.Text({
        text: "Inicio"
    }).placeAt("content");

    new sap.m.Text({
        text: "19h15"
    }).placeAt("content");
 
    new sap.m.Text({
        text: "Fim"
    }).placeAt("content");
 
    new sap.m.Text({
         text: "19h45"
    }).placeAt("content");
 
    new sap.m.Text({
        text: "Track técnica (B)"
    }).placeAt("content");
 
    new sap.m.Text({
        text: "Assunto"
    }).placeAt("content");
 
    new sap.m.Text({
        text: "Desenvolvendo web apps com Openui5 e implantação em HANA Cloud Platform"
    }).placeAt("content");
 
    new sap.m.Text({
        text: "Palestrante"
    }).placeAt("content");
 
    new sap.m.Text({
        text: "Renan Roggia"
    }).placeAt("content");
````
Agora a `index.html` ficou cheia de código, e imagina se quiséssemos adicionar mais elementos, nosso arquivo iria ficar uma confusão. Seria ótimo se pudêssemos separar esses elementos que vamos mostrar na tela em um outro arquivo. No OpenUI5, assim como em outros frameworks de desenvolvimento web temos o conceito de **view**. As **views** vão guardar o código do que iremos mostrar na tela, assim sempre que quisermos alterar algo que diga respeito aos elementos da tela vamos as **views**. Normalmente uma **view** representa uma página da aplicação web.

Então, dentro da pasta raiz do nosso projeto, vamos criar uma nova pasta chamada **view** e nela vamos criar um novo arquivo chamado `Palestras.view.xml`. São convenções que no OpenUI5 as views comecem com letra maiúscula e que contenham `.view` em seus nomes. Podemos criar views nas extensões `.xml`, `.hmtl`,`.json` ou mesmo em `javascript`.
````xml
    <mvc:View xmlns="sap.m" xmlns:mvc="sap.ui.core.mvc">
        <Text text="Inicio"/>
        <Text text="19h15"/>
        <Text text="Fim"/>
        <Text text="19h45"/>
        <Text text="Track técnica (A)"/>
        <Text text="Desenvolvendo web apps com Openui5 e implantação em HANA Cloud Platform"/>
        <Text text="Palestrante"/>
        <Text text="Renan Roggia"/>
    </mvc:View>
````
Declaramos o pacote `sap.m` como o padrão do nosso arquivo xml, ou seja podemos usar qualquer `Classe` desse pacote sem nenhum prefixo na tag, por isso a tag `<Text/>` não precisa de prefixo. Já para os elementos do pacote `sap.ui.core.mvc` devemos usar o prefixo `mvc`, como por exemplo `<mvc:View></mvc:view>`.

Agora que modularizamos nosso código em um arquivo especifico de visão. Também precisamos fazer com que o `index.html` considere ele ao invés dos textos. Para isso vamos usar o método `xmlview()` da classe `sap.ui` para instanciar nossa **view**, passando no atributo `viewName` o caminho para a **view** `Palestrante.view.xml`.
````hmtl
    <script>
        sap.ui.getCore().attachInit(function () {
            sap.ui.xmlview({
                viewName:"com.rroggia.openui5.demo.view.Palestras"
            }).placeAt("content");
        });
    </script>
````
Note que `com.rroggia.openui5.demo` é o **domínio** da nossa aplicação, que aponta para a raiz do projeto.

### Modelo de Palestra
Agora que modularizamos o código, fica mais fácil de notar que ainda temos um problema. A informação da palestra está codificada (hardcoded) no nosso código da **view**, isso significa que se a organização do evento alterar as informações da palestra teremos que alterar nossa **view**, e isso não é bom. Gostaríamos que, agora que já sabemos qual é a estrutura da palestra, os dados fossem dinâmicos e então não precisaríamos mais nos preocuparmos com isso.

Normalmente, aplicações web recebem os dados de serviços web. Esses serviços podem usar diferentes tecnologias e protocolos. Com OpenUI5 podemos trabalhar com diferentes tipos de models sendo os mais populares `JSON`, `oData v2`, `oData v4` e `XML`.

Nossa aplicação vai receber um arquivo `JSON` como resposta do serviço do evento. Como não temos um serviço de verdade, vamos criar uma pasta nova chamada **model** que será onde guardamos nossos dados, e dentro dela vamos criar um arquivo chamado `palestras.json` conforme descrito abaixo.
````JSON
{
    "inicio":"19h15",
    "fim":"19h45",
    "trackA":{
       "assunto":"A transformação digital para pequenas e médias empresas SAP Business One",
       "palestrante":"Rodrigo Feula"
    },
    "trackB":{
        "assunto":"Desenvolvendo web apps com Openui5 e implantação em HANA Cloud Platform",
        "palestrante":"Renan Roggia"
    }
}
````
Agora precisamos criar um comportamento na nossa **view** para carregar esse arquivo e mostrar os textos na tela dinamicamente, para isso vamos criar um **controller**.

### Comportamentos da view de Palestras
Para adicionar comportamento para nossa **view** precisamos criar um arquivo `Palestras.controller.js` e atribui-lo a ela. Assim como para a **view**, é uma convenção do OpenUI5 começar o nome do arquivo com letra maiúscula e ele deve conter o `.controller` em seu nome. O **controller** vai ser o responsável por fazer o tratamento dos eventos dos elementos da tela como por exemplo o reagir a um clique de botão.
````javascript
    sap.ui.define([
        "sap/ui/core/mvc/Controller",
        ], function (Controller) {
            "use strict";
        
            return Controller.extend("com.rroggia.openui5.demo.controller.Palestras", {
                //O código javascript vai aqui
            });
        }
    );
````
No código acima usamos o método `sap.ui.define()` para definirmos um modulo novo na nossa aplicação. Também dissemos que a classe `sap.ui.core.mvc.Controller` é uma dependência desse modulo. Isso significa que quando nosso modulo for inicializado ele vai carregar as dependências e passa-la para o parâmetro `Controller` definido na nossa função.

Dentro da função chamamos o método `extend()` da `Controller` para criarmos uma subclasse (Herança) com o nome `com.rroggia.openui5.demo.controller.Palestras`. No comentário `//O código javascript vai aqui` podemos adicionar nosso código javascript com a sintaxe `atributo: valor`.

Agora podemos sobrescrever o evento `onInit()` que é chamado sempre que a **view** é inicializada.
````javascript
    sap.ui.define([
        "sap/ui/core/mvc/Controller",
        "sap/ui/model/json/JSONModel"
        ], function (Controller, JSONModel) {
            "use strict";
        
            return Controller.extend("com.rroggia.openui5.demo.controller.Palestras", {
                onInit: function() {
                    var oModel = new JSONModel();
                    oModel.loadData("../model/palestras.json", "", false);
                    this.getView().setModel(oModel, "agenda");
                }
            });
        }
    );
````
Quando a **view** for inicializada, criaremos um **modelo** (`JSONModel`) do tipo `JSON` e vamos usar seu método `loadData()` para carregar os dados. Passando o terceiro parâmetro como `false` dizemos para o **modelo** carregar os dados sincronamente. Além disso temos de passar o caminho para os nossos dados relativo a o nosso **controller**.

Por ultimo, pegamos a **view** atrelada ao nosso **controller** com o método `getView()` e atribuímos a ela o **modelo** que criamos com o nome **agenda**. Isso significa que agora podemos acessar os atributos do nosso **modelo** na **view** com o o prefixo `{agenda>/nomeDoAtributo}`.

Antes de acessar os dados na **view**, podemos melhorar nosso código pegando o caminho relativamente. Portanto, vamos adicionar ao **controller** o método `pegaCaminhoArquivoPalestras()` que vai nos fornecer o caminho para o arquivo. Nele vamos passar o **domínio** para o método `jQuery.sap.getModulePath()` que vai retornar o caminho da raiz do projeto.
````javascript
    sap.ui.define([
        "sap/ui/core/mvc/Controller",
        "sap/ui/model/json/JSONModel"
        ], function (Controller, JSONModel) {
            "use strict";
        
            return Controller.extend("com.rroggia.openui5.demo.controller.Palestras", {

                onInit: function() {
                    var oModel = new JSONModel();
                    oModel.loadData(this.pegaCaminhoArquivoPalestras(), "", false);
                    this.getView().setModel(oModel, "agenda");
                },
 
                 pegaCaminhoArquivoPalestras: function(){
                     var caminhoRaiz = jQuery.sap.getModulePath("com.rroggia.openui5.demo");
                     return caminhoRaiz + "/model/palestras.json";
                 }
            });
        }
    );
````
Pronto, muito melhor!

Já podemos ver que o arquivo está sendo carregado na aba **network** da **ferramentas do desenvolvedor**.
![Foto do das ferramentas do desenvolvedor do chrome mostrando o json carregado](https://raw.githubusercontent.com/wiki/RRoggia/sapInsideTrackNH2016/images/cap2_load_palestras.png)

Agora só precisamos atribuir o **controller** a **view** e acessar os atributos do **modelo**. Para atribuir o **controller** a **view** só precisamos definir o atributo `controllerName` na nossa **view**.
````xml
    <mvc:View xmlns="sap.m" xmlns:mvc="sap.ui.core.mvc" controllerName="com.rroggia.openui5.demo.controller.Palestras">
        <Text text="Inicio"/>
        <Text text="19h15"/>
        <Text text="Fim"/>
        <Text text="19h45"/>
        <Text text="Track técnica (B)"/>
        <Text text="Assunto"/>
        <Text text="Desenvolvendo web apps com Openui5 e implantação em HANA Cloud Platform"/>
        <Text text="Palestrante"/>
        <Text text="Renan Roggia"/>
    </mvc:View>
````
Como dito anteriormente para fazer a conexão (**bind**) da **view** e do **model** precisamos usar o prefixo `{agenda>/nomeDoAtributo}`
````xml
    <mvc:View xmlns="sap.m" xmlns:mvc="sap.ui.core.mvc" controllerName="com.rroggia.openui5.demo.controller.Palestras">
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
    </mvc:View>
````

Agora se quisermos alterar os dados da nossa aplicação, poderíamos alterar somente o arquivo `Palestras.json` e isso refletiria na nossa aplicação. Num caso ainda melhor esses dados viriam de um serviço web e não precisaríamos mante-los na nossa aplicação. Nossa aplicação deve estar parecida com a foto abaixo.
![resultado do segundo capitulo](https://raw.githubusercontent.com/wiki/RRoggia/sapInsideTrackNH2016/images/cap2_result.PNG)