# Motor de texto de orientação — como foi feito

Guia para reimplementar em outro projeto. Código original: `core/textos.py`, `core/desvios.py`,
`core/regras.py`, `scripts/schema.sql` (tabelas `ori_desvios`, `ori_textos`).

## 1. Ideia

Cada **ocorrência** (aqui chamada de *desvio*) tem um texto padrão. O motor gera a mensagem ao destinatário
conforme **quantas** ocorrências foram marcadas:

| Situação | Resultado |
|---|---|
| 1 ocorrência | Texto padrão **inteiro, sem alteração** |
| 2+ ocorrências | Mensagem **curta e unificada**: saudação única + abertura listando os problemas + 1 orientação curta por item + fechamento único |

Tudo que é texto é **dado no banco, editável por tela de administração**. O código só tem os valores *padrão*
(sementes) e a lógica de montagem.

Além da mensagem, o mesmo cadastro alimenta um **relato para formulário** (texto corrido, uma linha) e uma
**regra de ação** por número da orientação (1ª, 2ª, 3ª...).

## 2. Modelo de dados

```sql
CREATE TABLE ori_desvios (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  nome TEXT NOT NULL UNIQUE,            -- chave: "FALTA DATA DO ATENDIMENTO"
  texto_padrao TEXT NOT NULL DEFAULT '',-- usado quando é a única ocorrência
  ativo INTEGER NOT NULL DEFAULT 1,
  resumo TEXT,             -- frase da abertura: "falta da data do atendimento"
  titulo TEXT,             -- 1ª linha do texto padrao (reserva)
  corpo TEXT,              -- resto do texto padrao (reserva)
  fechamento_tipo TEXT,    -- 'padrao' | 'imagens' | NULL
  orientacao_forms TEXT,   -- frase p/ o relato do formulário
  orientacao_curta TEXT,   -- item da lista na mensagem curta
  grupo_curto TEXT,        -- itens do mesmo grupo viram UM item
  complemento_curto TEXT,  -- frase extra, aparece 1x por item
  trecho_grupo TEXT        -- pedaço usado quando o grupo tem 2+ membros
);
CREATE TABLE ori_textos (chave TEXT PRIMARY KEY, valor TEXT NOT NULL);  -- textos gerais
```

Textos gerais (`ori_textos`), com valores padrão em `GERAIS_PADRAO`:

- `saudacao` → `Caro(a) prestador(a),`
- `abertura_multi` → `Identificamos pendências referentes a {desvios}. Orientamos:` (o `{desvios}` é substituído)
- `fechamento_multi` e `fechamento_multi_imagens` → parágrafo final; a variante "imagens" é usada se **qualquer**
  ocorrência escolhida tiver `fechamento_tipo = 'imagens'`.

## 3. Sementes (valores padrão no código)

Dicionários indexados pelo nome **sem acento e em maiúsculas** (`_sem_acento`), para casar com o banco mesmo que
o nome tenha sido digitado diferente:

```python
CURTAS_PADRAO[nome]  = (frase, grupo, complemento, trecho)
RESUMOS_PADRAO[nome] = "frase para a abertura"
ORIENTACOES_FORMS_PADRAO[nome] = "frase para o relato do formulário"
```

Exemplo de `CURTAS_PADRAO`:

```python
"RASURA NA DATA DE ATENDIMENTO": (
    "Não rasurar a data de atendimento.",                 # frase (item sozinho no grupo)
    "Preenchimento da guia física",                       # grupo
    "Executar o procedimento no sistema antes de ...",    # complemento
    "não rasurar a data de atendimento"),                 # trecho (p/ emendar no grupo)
```

### `preencher_estrutura(db)` — idempotente

Roda no início do app e ao adicionar ocorrência nova. Preenche **só o que está NULL** (nunca sobrescreve edição
feita na tela de administração):

1. `titulo/corpo/fechamento_tipo` derivados de `texto_padrao` via `estruturar()`.
2. `resumo`, `orientacao_forms`, `orientacao_curta/grupo/complemento/trecho_grupo` a partir das sementes.
3. Textos gerais faltantes em `ori_textos` (`INSERT OR IGNORE`).

Ocorrência nova sem semente fica com `orientacao_curta = NULL` e a mensagem cai no `titulo` (ou no `nome`).
Todas as escritas vão num único `db.batch(...)` — cada ida ao banco custa, então a leitura também é uma query só.

### `estruturar(texto)`

Quebra um texto padrão legado (colado de Word/planilha) em partes:

- limpa marcadores (`•`, `o\t`);
- se o texto está >90% em maiúsculas, converte para caixa de frase;
- remove a saudação ("Caro...") e o parágrafo final ("Recomendamos fortemente..." / "Com essa ferramenta...") —
  que viram partes **únicas** da mensagem;
- devolve `{titulo, corpo, fechamento_tipo}`.

## 4. Montagem da mensagem

```python
def montar_mensagem(desvios, gerais):
    if len(desvios) == 1:
        return desvios[0]["texto_padrao"].strip()
    resumos = list(dict.fromkeys(d.get("resumo") or d["nome"].lower() for d in desvios))  # sem repetir
    itens = _itens_da_lista(desvios)
    lista = itens[0] if len(itens) == 1 else "\n".join(f"{n}. {t}" for n, t in enumerate(itens, 1))
    abertura = gerais["abertura_multi"].replace("{desvios}", _lista(resumos))
    imagens = any(d.get("fechamento_tipo") == "imagens" for d in desvios)
    fechamento = gerais["fechamento_multi_imagens" if imagens else "fechamento_multi"]
    return f"{gerais['saudacao']}\n\n{abertura}\n{lista}\n\n{fechamento}"
```

Saída (2+ ocorrências):

```
Caro(a) prestador(a),

Identificamos pendências referentes a A, B e C. Orientamos:
1. <item 1>
2. <item 2>

<fechamento>
```

`_lista(["a","b","c"])` → `"a, b e c"` (`"a"`, `"a e b"` para 1 e 2 itens).

### Agrupamento (`_itens_da_lista`) — a parte mais importante

Sem isso, 3+ ocorrências geram um texto longo e repetitivo. Regras:

1. Para cada ocorrência: `frase = orientacao_curta or titulo or nome`.
2. Ocorrências com o mesmo `grupo_curto` viram **um item só**.
3. Grupo com **1 membro** → usa a `frase` dele.
4. Grupo com **2+ membros** → `"{grupo}: {trechos emendados}."`, onde os `trecho_grupo` são unidos por
   `_lista` (vírgulas + "e"). Membro sem `trecho` entra com a frase inteira, ao lado.
5. `complemento_curto` aparece **uma vez por item** (deduplicado com `dict.fromkeys`).
6. Frases repetidas são deduplicadas.

### Fusão de trechos (`_fundir_trechos`)

Se dois trechos vizinhos **terminam com as mesmas 3+ palavras**, funde:

```
"não rasurar a data de atendimento" + "preencher a data de atendimento"
→ "não rasurar e preencher a data de atendimento"
```

Implementação: compara palavras do fim para o começo; se `n >= 3` e ambos têm palavras sobrando antes do trecho
comum, junta `anterior[:-n] + " e " + atual`.

Resultado típico com 3 ocorrências (2 do grupo "guia física" + 1 de "malote"):

```
1. Preenchimento da guia física: não rasurar e preencher a data de atendimento. Executar o procedimento no sistema antes de imprimir a guia...
2. Prazo do malote: postar a produção física até o dia 05 de cada mês (...).
```

## 5. Relato do formulário (`relato_forms`)

Texto **corrido, sem quebra de linha** (o campo do formulário não aceita tópicos). Entrada: nome, documento e
lista de `{desvio, numero, data, orientacao}`.

- Cabeçalho: `Prestador NOME (CPF|CNPJ 000...)` — tipo decidido pelo tamanho do documento (11 = CPF).
- Se todas as ocorrências têm a **mesma data**: `recebeu, em DD/MM/AAAA, a 3ª orientação pelo desvio "X" e ...`;
  senão a data vem ao lado de cada uma.
- Fecha com `Orientar o prestador a ...`: 1 frase única → direta; várias → numeradas `(1) ...; (2) ...`
  (frases iguais não se repetem).

## 6. Regra de ação por número da orientação (`regras.py`)

Função pura, fácil de testar:

```python
ACAO_A_CADA = 3; LIMITE_CONTATO_DIRETO = 12; LIMITE_RELATAR_GESTAO = 13

def acao_para(numero):
    if numero >= 13: return "RELATAR PARA GESTÃO"
    if numero == 12: return "CONTATO DIRETO"
    return "FORMS" if numero > 0 and numero % 3 == 0 else None
```

`numero` = quantas orientações aquele prestador já recebeu **para aquela ocorrência** (contado em
`ori_orientacoes`, ignorando excluídas — `excluido_em IS NULL`). Ajuste as constantes ao seu negócio.

## 7. Como portar para outro projeto

1. Crie as tabelas `desvios` e `textos` (seção 2) — adapte os nomes.
2. Copie `textos.py` e troque só os **dicionários de sementes** pelo seu domínio (textos, grupos, resumos).
3. Chame `preencher_estrutura(db)` na inicialização.
4. Faça uma **tela de administração** que edite `texto_padrao`, `resumo`, `orientacao_curta`, `grupo_curto`,
   `complemento_curto`, `trecho_grupo`, `fechamento_tipo` e os textos gerais (`salvar_gerais`).
5. Na tela de registro, passe os desvios escolhidos (dicts do banco) para `montar_mensagem(escolhidos, carregar_gerais(db))`
   e mostre o resultado antes de salvar.
6. A interface do banco usada: `db.query(sql, params)`, `db.execute(sql, params)`, `db.batch([(sql, params), ...])`
   — troque pela sua.

### Dicas de design que deram certo

- **Texto é dado, não código.** O usuário muda a redação sem deploy.
- **Sementes nunca sobrescrevem edição** (só preenchem NULL).
- **Agrupar por tema** mantém a mensagem curta mesmo com 10 ocorrências.
- **Teste exaustivo:** `tests/test_combinacoes.py` gera **todas as 1013 combinações** de 2 a 10 ocorrências
  (`itertools.combinations`) e confere estrutura e tamanho (limite ≈ `470 + 155 × quantidade` caracteres).
  Com poucas ocorrências, vale testar todas as combinações.
- Chave de casamento sem acento/caixa (`_sem_acento`) evita sementes que não pegam por diferença de digitação.
