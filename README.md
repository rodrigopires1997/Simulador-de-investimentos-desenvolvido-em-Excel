# Pires Invest — Simulador de Investimentos

Planilha em Excel para simular a evolução de aportes mensais, estimar dividendos e distribuir o aporte entre categorias de Fundos de Investimento Imobiliário (FIIs) de acordo com um perfil selecionado.

> **Aviso:** esta planilha é uma ferramenta educativa de simulação. As taxas e percentuais são parâmetros cadastrados no arquivo, não garantias de rentabilidade nem recomendações individualizadas de investimento.

## Arquivos

- `Simulador_Investimento.xlsx`: planilha principal.
- `README.md`: documentação das funcionalidades, fórmulas e parâmetros.

## Quais perguntas a ferramenta responde?

As respostas ficam na aba **APP**:

| Pergunta / informação | Onde aparece |
|---|---|
| Qual salário foi considerado? | `APP!D14` — seção **Configurações** |
| Qual rendimento mensal da carteira foi configurado para estimar dividendos? | `APP!D15` — seção **Configurações** |
| Qual seria a sugestão de investimento equivalente a 30% do salário? | `APP!D16` — seção **Configurações** |
| Quanto investir por mês? | Entrada em `APP!D19` |
| Por quantos anos investir? | Entrada em `APP!D20` |
| Qual taxa de rendimento mensal usar na projeção? | Entrada em `APP!D21` |
| Qual patrimônio acumulado seria estimado ao fim do período? | Resultado em `APP!D22` |
| Quanto esse patrimônio poderia gerar em dividendos mensais, usando o rendimento configurado? | Resultado em `APP!D23` |
| Quanto poderia acumular em 2, 5, 10, 20 e 30 anos? | Cenários em `APP!C26:C30` |
| Quais dividendos mensais estimados corresponderiam a esses cenários? | `APP!D26:D30` |
| Qual é a distribuição sugerida por tipo de FII para o perfil escolhido? | `APP!C36:C41` |
| Quanto do aporte mensal vai para cada tipo de FII? | `APP!D36:D41` |
| Qual é o total distribuído entre as categorias? | `APP!D42` |

O perfil é selecionado em `APP!C32` (Conservador, Moderado ou Agressivo). O valor do aporte usado na distribuição aparece em `APP!C33`.

## Como VF (FV) e PROCV entram nos cálculos?

### VF / FV — valor futuro

A função financeira **VF** (chamada `FV` no arquivo, nome em inglês da função) estima o valor futuro de uma sequência de aportes periódicos, considerando uma taxa constante.

Na célula `APP!D22`, a fórmula é:

```excel
=FV(taxa_mensal,qtd_anos*12,aporte*-1)
```

- `taxa_mensal`: taxa de rendimento mensal, definida em `APP!D21`;
- `qtd_anos*12`: quantidade de períodos mensais;
- `aporte*-1`: aporte mensal com sinal negativo, convenção usada pela função para representar uma saída de dinheiro.

A mesma lógica é aplicada aos cenários em `APP!C26:C30`, usando os prazos indicados na coluna A e o aporte mensal de `APP!D19`.

**Observação:** a fórmula não inclui um valor inicial investido nem considera variação de taxa, impostos, inflação, taxas de administração ou oscilações reais dos ativos.

### PROCV / VLOOKUP — busca da distribuição por perfil

A função `PROCV` (armazenada como `VLOOKUP` no arquivo) procura na aba **Planilha2** a combinação entre o perfil escolhido e o tipo de FII.

Exemplo em `APP!C36`:

```excel
=VLOOKUP($C$32&"-"&B36,Planilha2!$A:$D,4,FALSE)
```

A fórmula:
1. Junta o perfil selecionado (`APP!C32`) ao tipo de FII da linha (`APP!B36`), formando uma chave como `Agressivo-PAPEL`;
2. Procura essa chave na primeira coluna da tabela da aba `Planilha2`;
3. Retorna o percentual da quarta coluna (`%`);
4. Usa `FALSE` para exigir correspondência exata.

O valor em reais de cada categoria é calculado em `APP!D36:D41`, multiplicando o percentual encontrado pelo aporte mensal (`APP!C33`). O total é somado em `APP!D42`.

## Intervalos nomeados

O arquivo contém os seguintes nomes definidos:

| Nome | Referência | Uso |
|---|---|---|
| `aporte` | `APP!$D$19` | Valor investido mensalmente |
| `patrimonio` | `APP!$D$22` | Patrimônio acumulado calculado |
| `qtd_anos` | `APP!$D$20` | Prazo do investimento em anos |
| `rendimento_carteira` | `APP!$D$15` | Rendimento mensal usado na estimativa de dividendos |
| `salario` | `APP!$D$14` | Salário informado |
| `sugestao_investimento` | `APP!$D$16` | Sugestão calculada como 30% do salário |
| `taxa_mensal` | `APP!$D$21` | Taxa mensal usada na projeção de valor futuro |

Esses nomes permitem que as fórmulas usem identificadores mais claros em vez de depender apenas dos endereços das células.

## Percentuais de cada perfil

Os percentuais estão cadastrados na aba **Planilha2**, coluna D, e são recuperados pela função PROCV na aba **APP**.

| Tipo de FII | Conservador | Moderado | Agressivo |
|---|---:|---:|---:|
| Papel | 30% | 32% | 50% |
| Tijolo | 50% | 40% | 10% |
| Híbridos | 10% | 8% | 5% |
| FOFs | 10% | 10% | 5% |
| Desenvolvimento | 0% | 5% | 20% |
| Hotelarias | 0% | 5% | 10% |
| **Total** | **100%** | **100%** | **100%** |

### De onde vieram os percentuais?

Os percentuais acima foram lidos diretamente da tabela de parâmetros existente na aba `Planilha2` (`D5:D10`, `D12:D17` e `D19:D24`). O arquivo não contém fonte bibliográfica, metodologia, estudo ou referência externa que explique a origem desses percentuais. Portanto, a documentação registra que são parâmetros cadastrados na planilha, sem atribuir a eles uma fonte que não está comprovada no material.

## O que foi mudado em relação à ferramenta do Expert?

O arquivo disponibilizado para esta documentação contém apenas a versão atual do simulador. Ele não inclui a ferramenta original do Expert, uma cópia anterior, histórico de alterações ou uma lista das modificações realizadas.

Por isso, **não é possível afirmar com segurança quais mudanças foram feitas em comparação com a ferramenta do Expert**. O que é possível identificar na versão atual é:

- uma aba `APP` com configurações, projeções, cenários e distribuição por perfil;
- uma aba `Planilha2` que centraliza os percentuais dos três perfis;
- seleção de perfil por lista suspensa;
- cálculo automático do patrimônio, dos dividendos estimados e dos valores por categoria;
- um gráfico de pizza na aba `APP`.

Para completar uma comparação fiel, é necessário consultar a planilha ou ferramenta original do Expert (ou receber uma lista/prints das alterações feitas). Não foram inventadas diferenças.

## Como usar

1. Abra `Simulador_Investimento.xlsx` no Microsoft Excel ou em um editor compatível.
2. Na aba `APP`, informe salário, rendimento da carteira, aporte mensal, prazo e taxa mensal.
3. Escolha o perfil de investimento na célula `C32`.
4. Consulte os cenários e a distribuição sugerida por categoria.
5. Confira os percentuais cadastrados na aba `Planilha2` se desejar alterar os parâmetros.

## Limitações

- As projeções são matemáticas e dependem das taxas e aportes informados.
- Os dividendos são estimados multiplicando o patrimônio projetado pelo rendimento mensal cadastrado.
- Os percentuais dos perfis são parâmetros internos do arquivo e não têm fonte documentada nele.
- A simulação não substitui análise financeira profissional nem considera todos os riscos e custos de investimentos.

---
Projeto **Pires Invest**.
