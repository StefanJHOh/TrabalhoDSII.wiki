# Especificação de cenário - Lista de compras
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

## Casos de Consulta lista de produtos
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
    <td>1. Consumidor deseja visualizar os produtos em seu estoque (geladeira ; despensa ; outros)</td>
    <td>2. Sistema identifica a quantidade, a validade e o produto</td>
  </tr>
  <tr>
    <td></td>
    <td>3. Sistema lista os produtos, a quantidade e validade dos produtos</td>
  </tr>
  <tr>
    <td>4. Consumidor visualiza o produto em lista ou em fotos, a quantidade, a validade e o produto, em seu devido lugar (Geladeira ; despensa ; outros).</td>
    <td></td>
  </tr>
</table> `

# Diagrama de sequência do fluxo principal
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20sequencia%201.1.jpg)
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20sequencia%202.jpg)
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20sequencia%203.jpg)

# Protótipo da tela
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Prototipo.jpeg)

# Diagrama de domínio do caso de uso
![](https://github.com/StefanJHOh/TrabalhoDSII/blob/master/Diagrama%20de%20dom%C3%ADnio%20do%20caso%20de%20uso.jpg)