# Data Intelligence Studio

**Marcos Feitosa** · Análise de dados e automação · Estudo de caso com dados fictícios

[Explorar a RotaSul online · 5.4](https://rotasul-marcos-feitosa-53.swoonyclock35.chatgpt.site) &nbsp; | &nbsp; [Guia da 5.6 beta](docs/Guia-Studio56.md) &nbsp; | &nbsp; [Segurança e limites](docs/Seguranca.md)

## Quanto da receita ainda depende de entregas?

A RotaSul Brasil é uma transportadora fictícia com operações nas cinco regiões brasileiras. Desenvolvi o Data Intelligence Studio com apoio do Codex, agente de IA da OpenAI, para acompanhar o caminho dos dados desde a conferência da planilha até a análise de cada operação.

![RotaSul Brasil com filtros de período, filial e região na versão 5.6 beta](painel.jpg)

*Captura da versão 5.6 beta. O link interativo abre a versão 5.4.*

| Cenário da 5.6 com todas as filiais e todo o período | Valor |
|---|---:|
| Entregas concluídas | R$ 27.851.154,28 |
| Entregas pendentes, em projeção | R$ 279.579,93 |
| Receita líquida combinada | R$ 28.130.734,21 |
| Custos considerados | R$ 22.554.797,71 |
| Lucro com as projeções | R$ 5.575.936,50 |
| Margem sobre a receita combinada | 19,82% |

Para avaliar apenas o que foi entregue, selecione **Só entregues**. A confirmação de pagamento exige dados de recebimento.

## Onde investigar primeiro?

1. Selecione **Tudo** e **Entregues + pendentes**. Investigue as operações com prejuízo. A perda de R$ 71.896,23 já entra no resultado geral.
2. Filtre a região **Sul**. Ela concentra R$ 45.208,50 em perdas, cerca de 63% do total. Vale investigar as rotas e os custos antes de atribuir uma causa.
3. Limpe os filtros e compare outras regiões. Use a margem em conjunto com o volume de pedidos.

## Evolução do produto

- **5.4** · Auditoria de planilhas, autorização de correções e investigação de prejuízos.
- **5.5** · Análise de recompra e inatividade por identificador de cliente na aplicação local.
- **5.6 beta** · Detalhes por indicador e explicações que acompanham os filtros. A análise de crescimento identifica segmentos para explorar. A recuperação de margem estima o efeito de reduzir custos com receita constante.

A demonstração pública usa dados fictícios. A aplicação administrativa e as bases de clientes ficam fora deste repositório.

[Conversar com Marcos no LinkedIn](https://www.linkedin.com/in/marcosfeitosa-analista/)