# Diálogos

## Introdução

Espera-se que uma visual novel tenha diálogos textuais.

De fato, seria perfeitamente possível ter uma visual novel somente com diálogos, sem escolhas.

Como parte do planejamento da VN, deve-se formalizar os diálogos em um esquema entidade-relacionamento. O resto do jogo será decidido em torno disso.

## Lógica básica

Uma *fala* é uma unidade de um diálogo. Uma fala tem um texto, e um conjunto de elementos visuais e sonoros.
Duas falas não acontecem ao mesmo tempo. Uma fala pode ser seguida por outra fala, ou por outros elementos de cena.
O texto aparece aos poucos em uma caixa na parte inferior da tela. A velocidade do texto é o quão rápidas as letras surgem e é variável.
A cor das letras pode variar ao longo do texto, por exemplo, para enfatizar a importância de um termo ou sinalizar a possibilidade de uma ação do jogador sobre uma palavra.
Dentre os elementos visuais, podem ser citados:

- O retrato do personagem falante;
- Outros retratos de personagens;
- Filtros e efeitos de distoção de imagem;
- Figuras sobrepostas ao resto (ex. objetos que servem de evidência em danganronpa);

Dentre os elementos sonoros, estão:

- Música de fundo;
- Som das letras conforme vão aparecendo, que pode variar, por exemplo, de acordo com o falante ou seu humor;
- Efeitos sonoros;

Como decisão, visando a simplicidade, os elementos de uma fala não se alteram durante a fala. Assim, por exemplo, o retrato do falante e o som das letras é o mesmo do início ao fim da fala. Há elementos audiovisuais específicos para a transição de uma fala para a seguinte.

O estado audiovisual de uma fala pode ser afetado pelas falas anteriores.

## Interação do jogador

Uma fala pode ser acelerada, avançada para o seu fim (o texto é todo exposto de uma vez) ou pulada. Quando o texto todo está exposto, o jogador pode encerrar a fala e avançar para o elemento de cena seguinte.
O estado de uma fala é volátil. Carregar um jogo salvo durante uma fala tem o efeito de retornar ao início da fala.

## Design

Tem muitas boas ideias de aparência das falas no pinterest. Deve haver flexibilidade no fornecimento dos dados exatos dos elementos visuais, para permitir múltiplos e variados testes. Isso significa criar um sistema de armazenamento dessas informações visuais, ou encontrar um já existente. SVG?
