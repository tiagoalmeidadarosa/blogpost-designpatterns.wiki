
No processo de desenvolvimento de software é comum se deparar com desafios, e conforme o passar do tempo, através da experiência adquirida, nota-se que alguns desses problemas são recorrentes em diferentes projetos. Para a solução de alguns destes, existem padrões de código já previamente testados. Esses mecanismos são denominados como Design Patterns.

## O que são Design Patterns?

Design Patterns são soluções para problemas recorrentes que envolvam a escrita de código orientado a objeto. Essa resolução de problemas normalmente são referentes a modelagem e estrutura do código, auxiliando para uma arquitetura mais flexível, deixando o código mais testável, separado em responsabilidades e com baixo acoplamento, respeitando assim os padrões SOLID. 
Trata-se então de uma definição de alto nível de como um problema comum pode ser solucionado.

### Objetivo
O objetivo desses Design Patterns é não reinventar a roda e aplicar uma solução com um bom design de código.

### Origem

Este conceito de padrões foi introduzido por quatro desenvolvedores intitulados como "Gang of Four" (GoF) que escreveram o livro “Design Patterns: Elements of Reusable Object-Oriented Software” com o objetivo de catalogar problemas comuns aos projetos de desenvolvimento de software e a forma de como resolvê-los. 
Hoje este conceito conta com 23 padrões fundamentais.
  
![](https://miro.medium.com/max/1050/1*SPrJy2ScYlqKoy_wdvFyRQ.png)

(Fonte: https://medium.com/@djesusnet/design-patterns-gof-o-que-s%C3%A3o-e-quais-os-benef%C3%ADcios-9cd0cfdd6ebf)
(Legenda da imagem: "Cada letra representa uma família de pattern que estará descrito com mais detalhes na seção 'Família de Design Patterns' deste post: C = Creational Design Patterns / B = Behavioral Patterns / S = Structural Design Patterns")
  
Alguns desses padrões são muito utilizados e outros nem tanto. Atualmente existem mais de 80 padrões conhecidos, que no geral são variações dos 23 patters de GoF.

## Quais os benefícios?

1. Design patterns são modelos que já foram previamente utilizados e testados, portanto podem representar um bom ganho de produtividade para os desenvolvedores, encurtando o caminho para novas features.
2. Utilizar esses padrões também contribui para a organização e manutenção de projetos, já que esses padrões se baseiam em baixo acoplamento entre as classes e padronização do código.
3. Além disso, com a padronização dos termos, as discussões técnicas são facilitadas. Citar o nome de um design pattern é mais prático do que explicar todo o seu comportamento.
  
## Família de Design Patterns:
### Creational Patterns:
Fornecem meios de criação de um objeto e de como ele será instanciado. Alguns dos padrões mais utilizados desse tipo são: Abstract Factory, Factory Method e Singleton. Veremos abaixo um trecho de código que representa o padrão Factory Method:
* Factory Method
   * Cria uma instância de diversas derivações de classes. A classe abstrata pode fornecer um objeto padrão, mas cada subclasse pode instanciar uma versão estendida do objeto.

<Code: Seção 'Structural code in C#', na url: https://www.dofactory.com/net/factory-method-design-pattern>
https://repl.it/languages/csharp
https://carbon.now.sh/
Output?

### Structural Patterns:
Tratam da composição de objetos por heranças e interfaces para diferentes funcionalidades. Os mais usuais são: Adapter, Facade e Composite. O trecho de código a seguir ilustra o que representa o padrão Adapter.
* Adapter
   * Compatibiliza objetos de interfaces diferentes. É uma forma inteligente de adaptar uma mudança na aplicação, sem precisar alterar a classe principal.

<Code: Seção 'Structural code in C#', na url: https://www.dofactory.com/net/factory-method-design-pattern>

### Behavioral Patterns:
Tratam das interações e comunicação entre os objetos além da divisão de responsabilidades. Pode-se citar aqui os seguintes padrões: Command, Strategy e Observer. O próximo mostrará um caso prático de uso do padrão Observer.
* Observer
   * Uma forma de notificar mudanças a uma série de classes, toda vez que a classe abstrata muda, a lista de observadores subscritos é notificada.

<Code: Seção 'Structural code in C#', na url: https://www.dofactory.com/net/observer-design-pattern>

## Outros Design Patterns
No site https://www.dofactory.com/net/design-patterns estão listados vários outros tipos de Design Patterns, com exemplos de código do mundo real escritos em C#, diagramas UML, bem como sua frequência de uso.

> Vale salientar que esses padrões só devem ser utilizados com conhecimento e se necessário, pois acarretam numa maior complexidade de código, às vezes desnecessariamente.

## Conclusão
Conhecer Design Patterns é algo de extrema importância no desenvolvimento de qualquer software atualmente, a demanda por serviços computacionais é cada vez mais exigente e estar de acordo esses padrões eleva o nível de qualidade da entrega. 
A utilização desses mecanismos economiza o tempo de trabalho, auxilia na organização do código fonte, além de fornecer uma linguagem comum durante a documentação e discussões técnicas.
O ideal para um desenvolvedor não é decorar todos, mas sim saber que existem e de que forma é possível aplicá-los.

## Referência: 
Curso de Fundamentos básicos de Arquitetura de Software, Desenvolvedor.io.
https://www.opus-software.com.br/design-patterns/
