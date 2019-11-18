# Especificação de cenário - Consultar estoque
## Regras de Negócio Casos de Uso
` <table style="width:100%">
  <tr>
    <th>Número</th>
    <th>Regra de Negócio</th>
  </tr>
  <tr>
    <td>RN1</td>
    <td>Cliente deve adicionar os produtos em seu devido local.</td>
  </tr>
  <tr>
    <td>RN2</td>
    <td>As imagens/lista será disponibilizado assim que o cliente adicionar os produtos.</td>
  </tr>
  <tr>
    <td>RN3</td>
    <td>Será disponibilizado a imagem, quantidade e a data de validade de cada produto.</td>
  </tr>
</table> `

## Casos de Consulta de estoque
` <table style="width:100%">
  <tr>
    <th>Nome</th>
    <th>Consulta de estoque</th>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Consumidor</td>
  </tr>
</table>
<table style="width:100%">
  <tr>
    <th>Sumário</th>
    <th>Disponibilizar no sistema de controles os produtos, a quantidade e data de validade.</th>
  </tr>
  <tr>
    <td>Complexidade</td>
    <td>Alta.</td>
  </tr>
  <tr>
    <td>Regra de Negócio</td>
    <td>RN1, RN2 e RN3.</td>
  </tr>
  <tr>
    <td>Pré-condição</td>
    <td>Consumidor adicionar os produtos em seu devido lugar.</td>
  </tr>
  <tr>
    <td>Pontos de inclusão</td>
    <td>Não há</td>
  </tr>
</table>  `

## Fluxo Principal
` <table style="width:100%">
  <tr>
    <th>Ação ator</th>
    <th>Ação sistema</th>
  </tr>
  <tr>
    <td>1. Consumidor adiciona os produtos em seu devido lugar (geladeira ; despensa ; outros)</td>
    <td>2. Sistema identifica a quantidade, a validade e o produto</td>
  </tr>
  <tr>
    <td></td>
    <td>3. Sistema lista os produtos, a quantidade e validade dos produtos</td>
  </tr>
  <tr>
    <td>4. Consumidor visualiza o produto em lista ou em fotos, a quantidade, a validade e o produto, em seu devido lugar (Geladeira ; estoque ; outros).</td>
    <td></td>
  </tr>
</table> `

## Fluxo Alternativo - Outros
` <table style="width:100%">
  <tr>
    <th>Ação ator</th>
    <th>Ação sistema</th>
  </tr>
  <tr>
    <td>1. Consumidor adiciona todos os produtos em outros</td>
    <td>2. Sistema identifica a quantidade, a validade e o produto</td>
  </tr>
  <tr>
    <td></td>
    <td>3. Sistema lista os produtos, a quantidade e validade dos produtos</td>
  </tr>
  <tr>
    <td>4. Consumidor visualiza todos os produto em lista ou em fotos, a quantidade, a validade e o produto.</td>
    <td></td>
  </tr>
</table> `


## Fluxo Alternativo - Produto Não Encontrado
` <table style="width:100%">
  <tr>
    <th>Ação ator</th>
    <th>Ação sistema</th>
  </tr>
  <tr>
    <td>1. Consumidor adiciona produto manualmente</td>
    <td></td>
  </tr>
  <tr>
    <td>2. Consumidor insere a quantidade, a validade e o nome do produto</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>3. Sistema identifica a quantidade, a validade e o produto</td>
  </tr>
 <tr>
    <td>4. Consumidor adiciona os produtos em seu devido lugar (geladeira ; despensa ; outros)</td>
    <td>5. Sistema lista os produtos, a quantidade e validade dos produtos</td>
  </tr>
  <tr>
    <td>6. Consumidor visualiza todos os produto em lista ou em fotos, a quantidade, a validade e o produto.</td>
    <td></td>
  </tr>
</table> `

# Diagrama de sequência do fluxo principal
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20sequencia%201.jpg)
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20sequencia%201(1).jpg)
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20sequencia%201(2).jpg)

# Diagrama de sequência dos fluxos alternativos
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20sequencia%204.jpg)
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20sequencia%206.jpg)
