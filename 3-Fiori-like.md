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
 
                init: function() {
                    UIComponent.prototype.init.apply(this, arguments);
                }

            });
        }
    );
````