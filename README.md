# Controle de pedidos de lanches

Desafio 02 de Ciência de Dados  
Aluno: Leonardo Rayan Costa de Sousa · Trabalho individual

Analisei os pedidos de lanches do local onde trabalho. A base tem 334 dias, de janeiro a novembro de 2026. Cada data é o dia para o qual os lanches foram pedidos. A encomenda para segunda, por exemplo, é feita na sexta. Como pode sobrar lanche de um dia para outro, a quantidade pedida pode ser menor que a quantidade usada.

## Perguntas e principais conclusões

1. Qual tipo de lanche individual foi mais pedido? O Kit 1 somou 30.290 dos 36.332 lanches individuais (83,4%). O Kit 2 somou 4.850 e os zero lactose, 1.192.
2. Em qual mês o total foi maior? E sem os bolos? Julho liderou na contagem do controle, com 4.537. Nesse total, os 37 bolos valeram 851 lanches. Contando só lanches individuais, agosto ficou em primeiro, com 3.746.
3. Nas segundas com pedido, a quantidade média de lanches individuais mudou entre os meses com e sem aniversários? De janeiro a agosto foram 218,3 lanches individuais por segunda com pedido (32 segundas). De setembro a novembro foram 153,9 (9 segundas). O teste t de Welch deu valor-p de 0,0404. Os períodos tiveram médias diferentes pelo critério de 5%. A agenda e o estoque diário também podem influenciar o tamanho dos pedidos.