# Introdução
Está página tem por objetivo definir os modelos de documentação para códigos utilizados no projeto ABCx.
A documentação de código será separada em: Documentação para código Android e Documentação para código Arduíno; separadas por seções neste documento.

## Código para Android
Para documentação de código Android, será utilizado o Javadoc que já é integrado ao Android Studio. 
Para mais informações sobre o Javadoc acesse: 
* https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html
* https://pt.wikipedia.org/wiki/Javadoc

O modelo de documentação seguirá as seguintes regras:
* A Activity deverá conter um cabeçalho, com comentários javadoc(/** */), informando o autor (@author) e uma descrição da tela, os frameworks ou bibliotecas utilizadas e os links de modelos, conforme exemplo 1;
* Os métodos utilizados deverão seguir comentários javadoc informando uma descrição, todos os parâmetros e retornos explicados. Na descrição, Explicar a lógica do método.

`   /**
     * @author Carlos pelegrin
     *
     * Esta activity exibe uma lista de dispositivos conectados
     * utiliza ReciclerView e Cardview
     *
     * @see RecyclerView
     * @link https://developer.android.com/guide/topics/ui/layout/recyclerview
     */`
> Exemplo 1