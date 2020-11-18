# Design Patterns
No processo de desenvolvimento de software é comum se deparar com desafios, e conforme o passar do tempo, através da experiência adquirida nota-se que alguns desses problemas são recorrentes em diferentes projetos. Para a solução de alguns destes existem padrões de código já previamente testados, esses mecanismos são conhecidos como Design Patterns.

## O que são Design Patterns?

Design Patterns são soluções de código para problemas recorrentes que envolvam a escrita de código orientado a objeto. Essa resolução de problemas normalmente são referentes a modelagem e estrutura do código, ou seja, quando a arquitetura não está flexível, o código não está testável, ou muito menos separado em responsabilidades, não respeitando os padrões SOLID.

### Objetivo
O objetivo desses Design Patterns é não reinventar a roda e aplicar uma solução com um bom design de código.

### Origem

Este conceito de padrões foi introduzido por quatro desenvolvedores intitulados como "Gang of Four" (GoF) que escreveram o livro “Design Patterns: Elements of Reusable Object-Oriented Software” com o objetivo de catalogar problemas comuns aos projetos de desenvolvimento de software e a forma de como resolvê-los. 
Hoje este conceito conta com 23 padrões fundamentais.
  
  (imagem com a lista de padrões)
  
Alguns desses padrões são muito utilizados e outros nem tanto. Atualmente existem mais de 80 padrões conhecidos que no geral são variações dos vinte e três patters de GoF.

## Quais os benefícios?

  
## Família de Design Patterns:
### Creational Patterns:
Fornecem meios de criação de um objeto e de como ele será instanciado. Os padrões mais utilizados desse tipo são: Abstract Factory, Factory Method e Singleton. Veremos abaixo um trecho de código que representa o padrão Abstract Factory.
* Abstract Factory
   * Cria uma instância de diversas famílias de classes.

### Structural Patterns:
Tratam da composição de objetos por heranças e interfaces para diferentes funcionalidades. Os mais usuais são: Adapter, Facade e Composite. O trecho de código a seguir ilustra o que representa o padrão Adapter.
* Adapter
   * Compatibiliza objetos de interfaces diferentes. É uma forma inteligente de adaptar uma mudança na aplicação, sem precisar alterar a classe principal.

### Behavioral Patterns:
Tratam das interações e comunicação entre os objetos além da divisão de responsabilidades. Pode-se se citar aqui os seguintes padrões: Command, Strategy e Observer. O próximo mostrará como um caso prático de uso do padrão Observer.
* Observer
   * Uma forma de notificar mudanças a uma série de classes, toda vez que a classe abstrata muda, a lista de observadores subscritos são notificados.

## Outros Design Patterns
No site https://www.dofactory.com/net/design-patterns estão listados vários outros tipos de Design Patterns, com exemplos de código do mundo real escritos em C#, diagramas UML, bem como sua frequência de uso. O ideal para um desenvolvedor não é decorar todos, mas sim saber que existem.

> Vale salientar que esses padrões só devem ser utilizados com conhecimento e se necessário, pois acarretam numa maior complexidade de código, às vezes desnecessariamente.

## Conclusão

## Referência: 
Curso de Fundamentos básicos de Arquitetura de Software, Desenvolvedor.io.
https://www.opus-software.com.br/design-patterns/
