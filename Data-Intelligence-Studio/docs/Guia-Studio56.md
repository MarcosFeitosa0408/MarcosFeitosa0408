# Guia de análise · Studio 5.6 beta

[Voltar ao projeto](../README.md) · [Segurança](Seguranca.md)

Resultados da simulação RotaSul na versão beta. A demonstração online anterior tem controles diferentes.

## Explore a RotaSul

Selecione Tudo, todas as filiais e Entregues + pendentes. Os seis cartões e quatro alertas respondem ao clique, ao toque e às teclas Enter e Espaço. Feche os detalhes com Esc ou Fechar. Cada janela usa os filtros vigentes no momento da abertura.

- Receita líquida mostra a soma das linhas e a participação por categoria. Se a receita bruta existe em todas as linhas, a diferença para o líquido pode combinar descontos e outras deduções.
- Composição distingue R$ 27.851.154,28 em entregas e R$ 279.579,93 em projeções. Total de R$ 28.130.734,21. Entregar não comprova recebimento. Sem status, todas as linhas entram sem classificação.
- Lucro e margem mostra lucro de R$ 5.575.936,50 e custo deduzido de R$ 22.554.797,71. A margem de 19,82% divide lucro total por receita líquida. Se a receita for zero, a divisão é indefinida. Os componentes de custo só aparecem se houver informação completa para o grupo. Confira divergências na origem.
- Pedidos conta IDs distintos por filial. Cada linha vale um registro quando o ID de pedido está ausente. Ticket médio divide receita pelos pedidos ou registros. Lucro médio aplica o mesmo divisor ao lucro. Esses detalhes exibem até 50 exemplos e calculam os totais sobre a seleção inteira. Um pedido pode contribuir com itens para várias categorias.
- Dias com vendas conta datas distintas. Com metas aplicáveis, o cartão mostra receita dividida pela meta. Com avaliações, a média das notas válidas substitui o lucro por pedido.
- Ver prejuízos considera apenas linhas negativas. Em pedidos com vários itens, perda por linha e resultado líquido do pedido podem diferir. A busca restringe a lista, mantendo o total da seleção. Na visão geral há 391 linhas negativas e perda de R$ 71.896,23. Na região Sul há 177 e R$ 45.208,50.

## Compare as recomendações

Crescimento responde à pergunta “Onde vale investigar expansão?”. Compara categorias, canais, regiões e segmentos nessa ordem. Escolhe a maior margem elegível da primeira dimensão que atende aos critérios. Exige receita positiva, 5 ou mais pedidos ou registros, margem acima da seleção e participação menor que 1 dividido pelo número de grupos. A divisão igual é uma referência exploratória. Demanda, logística e capacidade precisam de validação.

Recuperação de margem responde à pergunta “Quanto o lucro poderia aumentar com a mesma receita?”. Ordena produtos com pelo menos 5 pedidos ou registros, 2% da receita ou mais e margem abaixo da seleção. Ganho = receita do produto × (margem da seleção − margem do produto). Usa valores antes do arredondamento visual. O cenário supõe redução de custos e não garante economia. Evite somá-lo às perdas, pois os conjuntos podem se sobrepor.

Na visão geral, confira categoria Industrial e simulação de R$ 21.062,89 para Soja. Filtre Sul e observe a mudança para canal Contrato e produto Carne congelada. Com menos de cinco pedidos ou registros, a seleção é insuficiente. Grupos sem identificação não são recomendados.

## Clientes na aplicação local

No teste fictício, 8 pedidos pertencem a 5 clientes. Dois fizeram mais de um pedido, resultando em 2 ÷ 5 = 40% de recompra. Salve IDs como texto, com o mesmo padrão entre filiais. Novos dependem do histórico carregado e dos filtros de filial e status. Inativos são clientes presentes na seleção cuja última compra observada está há pelo menos 90 dias do fim do período. Clientes totalmente ausentes da seleção não aparecem. Sem a coluna de identificação o botão fica oculto.

