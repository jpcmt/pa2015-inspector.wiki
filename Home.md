# Descrição detalhada. 

Esta wiki da uma breve descrição de como fazer uma extensão para o ponto de extensão chamado InspectorAction.


InspectorAction é um ponto de extensão que possibilita para com que os utilizadores consigam ligar a algumas das funcionalidades do plugin inspector. O InspectorAction pode ser ligado para fazer acções no diagrama dos bundles.

É obrigatório o uso da interface IAction para ligar ao ponto de extensão.

Quando um utilizador faz uma selecção no diagrama dos bundles, o plugin é responsável por enviar a widget seleccionada a todas as extensões. O utilizador só pode seleccionar dois tipos de widget, o GraphNode e o GraphConnection. Quando a seleção for um node(GraphNode) e se esse node tiver associado um bundle que está instalado esse bundle também é enviado para as extensões. O objetivo é possibilitar todo o tipo de ações possiveis com esses três objetos: Bundle, GraphConnection e GraphNode.

O action composite é um objeto da class Composite, aonde podemos colocar os botões que representam as ações como: rename, stop, make invisible, etc..  

Para testar o ponto de extensão faça o clone e verifica o projecto plugin test.
 
# The graph and the composite to extent

![](https://github.com/jpcmt/pa2015-inspector/blob/master/pa.iscde.inspector/images/inspector.png)


# The Hello world