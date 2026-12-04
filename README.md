<img width="3600" height="1692" alt="capa (3)" src="https://github.com/user-attachments/assets/f23fc168-af71-4bbb-9ae4-2758d90e872a" />
<img width="3200" height="1796" alt="oscar-em-numeros" src="https://github.com/user-attachments/assets/729a6482-518a-40d9-ad22-a59bfa74dcd3" />

```markdown
# Oscar — Exercícios de MongoDB

Resolução de 84 exercícios de MongoDB sobre a base histórica do Oscar: mais de 11 mil indicações, de 1928 a 2026, guardadas na coleção `registros`. Cada exercício traz o comando usado no `mongosh` e a resposta encontrada.

![Capa](./docs/capa.png)

## 🎬 A base

Cada documento é uma indicação:

    {
      ano_filmagem: 2010,
      ano_cerimonia: 2011,
      cerimonia: 83,
      categoria: "ACTRESS IN A LEADING ROLE",
      nome_do_indicado: "Natalie Portman",
      nome_do_filme: "Black Swan",
      vencedor: 1
    }

## 📚 Conteúdo

| Bloco | Tema | Recursos usados |
|-------|------|-----------------|
| 1–2 | Explorando a base e as categorias | `find`, `sort`, `skip`, `limit`, `distinct`, `$group` |
| 3 | Artistas (Natalie Portman, Denzel Washington…) | `countDocuments`, projeção, regex |
| 4–6 | Vencedores, rankings e consultas pontuais | `$match`, `$group`, `$sort`, `$addToSet` |
| 7 | Limpeza de dados | `$out`, `updateMany`, `$rename`, `insertMany`, `$trim`, `$replaceAll`, `deleteMany` |
| 8 | Análise por década | `$floor`, `$divide`, `$multiply` |
| 9 | Representatividade na história do Oscar | `$in`, `$unwind`, `$replaceRoot` |
| 10–11 | Filmes recordistas e competitividade das categorias | rankings, proporções, `$cond` |
| 12 | Análises históricas | agrupamentos por cerimônia e por período |
| 13 | Regex, empates e sorteio | `distinct` com regex, `$sample`, `$split` |
| 14 | Relatório final | `$facet` com 8 métricas numa única consulta |

![O Oscar em números](./docs/oscar-em-numeros.png)

## ▶️ Como usar

Com a base importada na coleção `registros`, abra o `mongosh` e rode os comandos do arquivo `Exercicíos Oscar.txt`. Os exercícios do bloco 7 trabalham numa cópia (`registros_v7`, criada com `$out`), então a base original não é alterada.
```

---

**Oscar — Análise de dados com MongoDB**

Resolvi 84 exercícios de MongoDB sobre a base completa de indicações ao Oscar (11.134 registros, de 1928 a 2026). O trabalho vai de consultas simples, como quantas vezes um artista foi indicado, até análises com o Aggregation Pipeline: indicações por década, filmes com mais estatuetas, competitividade de cada categoria, empates históricos e um relatório final com `$facet` que reúne oito métricas numa consulta só. Também fiz limpeza de dados numa cópia da coleção: corrigi um campo com nome errado (`"ven cedor"`), removi espaços duplicados dos títulos e apaguei registros sem filme.

**Stack:** MongoDB · mongosh · Aggregation Pipeline · Regex

---

Já pensou em descobrir qual filme ganhou mais Oscars usando só consultas no banco de dados? 🎬🏆

Resolvi 84 exercícios de MongoDB em cima da base histórica do Oscar, com mais de 11 mil indicações de 1928 a 2026. Alguns resultados:

🏆 Ben-Hur, Titanic e O Senhor dos Anéis: O Retorno do Rei empatam com 11 Oscars
⭐ Meryl Streep é a pessoa mais indicada nas categorias de atuação e direção, com 21 indicações
📈 Os anos 1940 foram a década com mais indicações (1.501)

No caminho, pratiquei Aggregation Pipeline, regex, limpeza de dados e até um relatório completo com $facet numa única consulta.

Código no GitHub: github.com/ruansantosdev04/Oscar

#MongoDB #NoSQL #BancoDeDados #DataAnalysis #Oscar

---

84 exercícios de MongoDB sobre a base histórica do Oscar (1928–2026): consultas, Aggregation Pipeline, limpeza de dados e relatórios com $facet.

---

Esse foi um dos exercícios de MongoDB mais divertidos que fiz, porque a base era a história inteira do Oscar. São mais de 11 mil indicações, desde a primeira cerimônia, em 1928, até a de 2026, e cada documento diz o ano, a categoria, quem foi indicado, por qual filme e se ganhou ou não.

As perguntas começam simples: quantas vezes a Natalie Portman foi indicada, se o Denzel Washington já ganhou, qual categoria tem mais indicações. Depois ficam bem mais interessantes: qual década teve mais indicações, quais filmes levaram mais estatuetas, quem foi indicado várias vezes e nunca ganhou, quantos filmes ganharam Melhor Filme e Melhor Direção no mesmo ano, quais categorias são mais disputadas e quando aconteceram empates de verdade. No final, juntei tudo num relatório só, com o total de indicações, cerimônias, vencedores, o filme mais premiado, a pessoa mais indicada e a década com mais prêmios.

O que mais me ensinou foi perceber que a base não é perfeita. Achei um documento com o campo escrito errado (`"ven cedor"`, com espaço), títulos com espaço duplo, registros com o filme `"NULL"` e categorias que mudaram de nome ao longo dos anos, como Melhor Filme, que já se chamou "Outstanding Picture" e "Outstanding Production". Muitas respostas só ficaram certas depois que levei isso em conta.

### Tecnologias que usei

- **MongoDB:** o banco de dados da atividade. Tudo fica numa única coleção, `registros`, em que cada documento é uma indicação, com os campos `ano_filmagem`, `ano_cerimonia`, `cerimonia`, `categoria`, `nome_do_indicado`, `nome_do_filme` e `vencedor` (0 ou 1).

- **mongosh:** o shell onde rodei os comandos. Usei `find` com projeção, `sort`, `skip` e `limit` para buscar e ordenar, `countDocuments` para contar, `distinct` para listar valores únicos e, na parte de manipulação, `insertMany`, `updateMany` e `deleteMany`.

- **Aggregation Pipeline:** a maior parte dos exercícios. Usei `$match` para filtrar, `$group` com `$sum`, `$push` e `$addToSet` para agrupar e contar, `$sort` e `$limit` para os rankings e `$project` para montar o resultado. Para dividir por década, calculei `$floor($divide(ano, 10))` × 10. Para medir quanto cada categoria é disputada, dividi o número de indicados pelo de cerimônias com `$divide` e `$round`. Também usei `$cond`, `$unwind`, `$replaceRoot` e `$size` em análises mais complexas.

- **$facet:** no relatório final, usei `$facet` para calcular 8 métricas diferentes ao mesmo tempo, cada uma com seu próprio pipeline, e depois juntei tudo num único documento com `$project` e `$first`.

- **Expressões regulares (regex):** para buscas por padrão, como todas as categorias de atuação (`/^ACT(OR|RESS)/`), filmes que começam com "The", nomes de atores com hífen e para ignorar prêmios honorários com `$not`.

- **Limpeza de dados:** antes de mexer na base, criei uma cópia com `$out` (`registros_v7`). Nela, renomeei o campo errado com `$rename`, corrigi os títulos com `$trim` e `$replaceAll` dentro de um update com pipeline e apaguei os 319 registros sem filme. Também usei `$type` e `$exists` para filtrar documentos com campos fora do padrão.

- **Outros operadores:** `$in`, `$ne`, `$gte` e `$and` nos filtros, `$sample` para sortear filmes vencedores e `$split` para contar quantas palavras tem cada título.
