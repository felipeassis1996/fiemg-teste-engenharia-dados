# Teste Técnico — Engenheiro de Dados

Resolução dos 4 desafios SQL propostos no teste técnico da FIEMG.

---

## Como rodar

As dependências são mínimas. Você vai precisar de Python com `pandas` e `pandasql`. Se não tiver o `pandasql` instalado, a primeira célula do notebook já cuida disso.

```bash
pip install pandasql
```

Abra o notebook `dados/modelo_teste.ipynb` no Jupyter e execute as células em ordem. Os arquivos CSV precisam estar na mesma pasta do notebook — já estão por padrão.

---

## Estrutura

```
Teste Engenheiro de Dados/
├── Teste/
│   └── Desafio Técnico - Engenharia de Dados.pdf
├── dados/
│   ├── modelo_teste.ipynb
│   ├── buyers.csv
│   ├── orders.csv
│   ├── order_items.csv
│   ├── payments.csv
│   ├── products.csv
│   └── sellers.csv
└── README.md
```

---

## Qualidade dos dados

Antes de partir para os desafios, rodei uma verificação básica nos CSVs. Encontrei alguns problemas que valem registrar:

- **IDs duplicados** em `buyers` (id 173, nomes ligeiramente diferentes) e em `orders` (ids 79990 e 79991, datas/valores diferentes). Volume pequeno (2 de 80.000), mas em produção seria tratado com deduplicação no pipeline.
- **NULLs em `payments.paid_at`**: 11.950 registros (15%). Todos são pagamentos `failed`, `pending` ou `refunded` — faz sentido não terem data de pagamento. Não é erro, mas precisa ser considerado se for cruzar com data de pagamento.
- **`payments.status` tem 4 valores** (`paid`, `refunded`, `failed`, `pending`), não só `paid` — nem todo pedido foi efetivamente pago.

Essa seção está detalhada no início do notebook.

---

## Sobre as soluções

O raciocínio completo está documentado célula por célula no notebook. Aqui registro as decisões mais relevantes.

**Desafio 1 — Faturamento mensal**

Apresentei duas versões da query. A diferença parece pequena mas muda o resultado: `date(MAX, '-12 months')` subtrai da data exata e pode retornar 13 meses calendário. A versão que recomendo normaliza para o primeiro dia do mês antes de subtrair, garantindo exatamente 12 meses. Deixei as duas no notebook para tornar a escolha explícita.

**Desafio 2 — Crescimento de GMV**

Duas observações importantes aqui. Primeiro, o enunciado não especifica quais status compõem o GMV. Optei por `completed` e `delivered` — receita confirmada, consistente com o financeiro. Documentei as outras interpretações possíveis no notebook.

Segundo: os dados vão até novembro de 2024, então o Q4 (trimestre atual) tem só 2 meses de dados contra 3 do Q3. Isso faz com que todos os sellers do ranking apareçam com crescimento negativo — não porque declinaram, mas porque estamos comparando meses diferentes. Mantive a query conforme pedido, mas registrei a ressalva.

**Desafio 3 — Descontos abusivos**

Um ponto que merecia atenção: `orders.total_value` já é o valor líquido (após descontos), não o bruto. Usei `SUM(qty * unit_price)` de `order_items` como base do cálculo — verifiquei isso cruzando os valores do pedido 1. Também mantive pedidos `refunded` na análise intencionalmente: desconto abusivo que resultou em estorno é exatamente o padrão de fraude que se quer detectar.

**Desafio 4 — Produto com alto volume, nunca o mais caro**

A query está correta, mas retorna zero resultados — e investigar por quê foi a parte mais interessante.

O dataset foi gerado com `unit_price` aleatório por item de pedido, desvinculado do produto. O mesmo item aparece com preços entre R$ 5 e R$ 500 em pedidos diferentes (amplitude média de R$ 491, CV de 57%). Com 80.000 pedidos e preços aleatórios, qualquer produto acaba sendo o mais caro em algum pedido por coincidência.

Testei três abordagens: sem filtro de status, apenas `completed/delivered`, e segmentado por tipo de comprador (`buyers`) cruzando com pagamento confirmado (`payments`). Nenhuma encontrou resultados. A anomalia descrita pressupõe preços estáveis por produto — o que faz sentido em produção mas não neste dataset sintético.

---

## Dependências

- Python 3.x
- pandas
- pandasql
