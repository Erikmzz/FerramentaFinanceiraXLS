
# XLS INVEST

Uma ferramenta simples para ajudar no planejamento de investimentos mensais e na simulação de patrimônio ao longo do tempo.

O **XLS INVEST** permite estimar como aportes recorrentes podem crescer com o passar dos anos e oferece uma sugestão de distribuição do investimento entre diferentes categorias de Fundos de Investimento Imobiliário (FIIs), de acordo com o perfil selecionado.

## 💡 Planejamento do investimento

A ferramenta começa com algumas informações básicas, como salário, valor que se pretende investir por mês, prazo do investimento e taxas de rendimento utilizadas na simulação.

Com base no salário informado, é apresentada uma sugestão de investimento correspondente a 30% da renda. Esse valor funciona como uma referência para o planejamento: o usuário continua livre para definir o aporte mensal que deseja utilizar nos cálculos.

A partir do aporte, do prazo e da taxa mensal, a planilha estima o patrimônio que poderá ser acumulado. Também apresenta cenários de longo prazo, considerando períodos de 2, 5, 10, 20 e 30 anos, para facilitar a comparação entre diferentes horizontes de investimento.

Além do patrimônio projetado, a ferramenta calcula uma estimativa de rendimento mensal. Esse cálculo considera o percentual de rendimento da carteira informado pelo usuário e o aplica sobre o patrimônio estimado.

## 📈 Como os cálculos funcionam

Para projetar o crescimento dos investimentos, a planilha utiliza a função **VF (Valor Futuro)**. Ela considera o valor dos aportes periódicos, a taxa de rendimento por período e a quantidade de períodos.

Como os aportes são mensais, o prazo informado em anos é convertido em meses. O aporte aparece com sinal negativo na fórmula por representar uma saída de dinheiro; assim, o patrimônio futuro é apresentado como um valor positivo.

A função VF é utilizada tanto na simulação principal quanto nos cenários de diferentes prazos. Dessa forma, é possível visualizar como o tempo e a regularidade dos aportes influenciam o patrimônio projetado.

Para distribuir o investimento entre as categorias de FIIs, a planilha utiliza a função **PROCV**. Primeiro, combina o perfil selecionado com a categoria do fundo para formar uma chave de consulta. Em seguida, procura essa combinação na tabela de referência e retorna o percentual correspondente.

Com o percentual encontrado, a ferramenta calcula quanto do aporte mensal será destinado a cada categoria. Assim, a distribuição é atualizada automaticamente quando o usuário altera o perfil ou o valor do investimento mensal.

## 🧭 Perfis de investimento

A ferramenta contempla três perfis: **Agressivo, Moderado e Conservador**. Cada um possui uma distribuição própria entre seis categorias de FIIs: Papel, Tijolo, Híbridos, FOFs, Desenvolvimento e Hotelarias.

Os percentuais foram cadastrados na tabela de referência da própria planilha e representam os parâmetros utilizados pelo simulador:

| Categoria de FII | Agressivo | Moderado | Conservador |
|---|---:|---:|---:|
| Papel | 50% | 30% | 30% |
| Tijolo | 10% | 40% | 50% |
| Híbridos | 5% | 5% | 10% |
| FOFs | 5% | 5% | 10% |
| Desenvolvimento | 20% | 10% | 0% |
| Hotelarias | 10% | 10% | 0% |
| **Total** | **100%** | **100%** | **100%** |

Essas proporções são os valores definidos na própria ferramenta. A planilha não informa uma fonte externa ou metodologia específica que justifique a escolha dos percentuais; portanto, eles devem ser entendidos como parâmetros de simulação, e não como recomendações financeiras independentes.

## ⚙️ Organização e recursos da planilha

Para facilitar a manutenção e a leitura das fórmulas, foram criados intervalos nomeados para representar informações importantes, como aporte, patrimônio, prazo, taxa mensal e rendimento da carteira.

Os nomes utilizados são:

- `Aporte`: valor investido mensalmente;
- `Patrimonio`: patrimônio acumulado na simulação principal;
- `Qtd_Anos`: prazo do investimento em anos;
- `Rendimento_Carteira`: rendimento mensal estimado da carteira;
- `Soma`: rendimento mensal estimado sobre o patrimônio;
- `Taxa_Mensal`: taxa utilizada nas projeções de valor futuro.

Essa organização torna as fórmulas mais fáceis de compreender e ajuda a identificar a finalidade de cada informação sem depender apenas de referências de células.

## ✨ Funcionalidades presentes nesta versão

A versão atual reúne em uma única ferramenta:

- sugestão de aporte mensal com base no salário;
- simulação do patrimônio a partir de investimentos recorrentes;
- comparação de cenários em diferentes prazos;
- estimativa de rendimento mensal;
- seleção entre três perfis de investimento;
- distribuição automática do aporte entre categorias de FIIs;
- fórmulas organizadas com funções financeiras, função de busca e intervalos nomeados.

## ⚠️ Considerações

Os resultados apresentados são estimativas matemáticas baseadas nos valores e nas taxas informados. Rentabilidade real pode variar, e os cálculos não representam garantia de retorno.

A sugestão de investimento baseada no salário é apenas uma referência. O valor efetivamente utilizado nas simulações e na distribuição entre as categorias é o aporte mensal definido pelo usuário.

---

**XLS INVEST** — uma planilha para explorar cenários, visualizar possibilidades e apoiar o planejamento dos investimentos.
