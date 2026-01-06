# Elementos 3D

## Motivação

Uma das diretivas desse projeto é que devem aparecer retratos tridimensionais dos personagens falantes. Deve ficar bem claro que são modelos 3D, inclusive sendo afetados pela iluminação.

## Definição

A exibição de modelos 3D será bastante simples, e deverá consistir apenas na renderização de triângulos texturizados, com influência de iluminação de luzes pontuais e uso de algum modelo de sombreamento de livro-texto padrão. A princípio, a transparência consistirá apenas em texels que aparecem ou não, sem alpha.

A princípio não haverá animação fluida. A animação dos modelos será tratada como a animação das figuras, por sequência de quadros.

Será escolhido algum formato 3D estático, e provavelmente será obj, para armazenar os modelos pelo menos em tempo de desenvolvimento.

## Gerência

Assim como no caso das figuras, será preciso um sistema para gerenciar metadados dos modelos 3D.
  