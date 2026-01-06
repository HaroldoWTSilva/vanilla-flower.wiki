# Sobre dados de bitmap

## Requisitos

Esse projeto, como quase todo jogo eletrônico, precisará ler e exibir imagens na tela. Isso implica em decisões sobre o formato de imagem adotado, e o software necessário para lê-lo.

Em nome da simplicidade prática, será adotado como requisito do formato de imagem apenas que seja uma matriz de pixels coloridos, sem alpha. Uma cor será escolhida para ser a transparência completa. 

Não há planos para lidar com transformação linear ou afim das figuras.

## Gerência

As figuras serão armazenadas como arquivos e pode ou não haver mais de uma figura num mesmo arquivo. 
É preciso haver um sistema para gerenciar as figuras e seus metadados. No mínimo, os metadados devem incluir
o arquivo fonte, o retângulo da figura no arquivo, e o centro da figura.

## Animações

Uma animação é uma sequência de figuras, que se alternam ao longo de um certo tempo, e possivelmente distorcidas por algum filtro.