# Análise técnica do projeto

Este relatório descreve o que o projeto é, como funciona e em que estado está.
Foi produzido por **análise estática, somente leitura**, do código versionado: a
aplicação não foi usada nem testada em execução. As afirmações técnicas apontam
para o código no formato `arquivo:linha`. O que dependeria de execução para ser
comprovado está rotulado como **hipótese**.

## 1. Resumo executivo

O projeto é uma aplicação web que aproxima dois públicos:

- **Empresários** (fundadores de startups), que cadastram a empresa, dizem quanto
  querem captar e que fatia da empresa (*equity*) oferecem em troca.
- **Investidores**, que recebem sugestões de empresas conforme o perfil, fazem
  uma proposta (valor e percentual desejado) e assinam enviando RG e selfie.

Ao final, o empresário aceita ou recusa cada proposta recebida. Não há dois tipos
de conta: o mesmo usuário pode atuar como empresário e como investidor.

Segundo o `README.md`, o código nasceu das aulas **Pythonando PSW11**, com
alterações próprias.

**Estado atual:** o fluxo principal está implementado em nível de protótipo de
estudo. O projeto **não está pronto para produção**. Os motivos principais são:

1. qualquer usuário logado pode aceitar ou recusar propostas de empresas alheias
   (achado A01), inserir métricas nelas (A02) e assinar propostas de outros
   investidores (A03);
2. a chave criptográfica do Django está escrita no código versionado (A09) e o
   modo de depuração está fixo como ligado (A17);
3. documentos pessoais (RG e selfie) são gravados em uma área de mídia sem
   controle de acesso (A14);
4. não há testes automatizados (A19).

Há também partes visivelmente inacabadas: o texto do contrato é *Lorem Ipsum*, a
barra de progresso da listagem é fixa e não existe rota de logout (A20).

## 2. Stack e estrutura

| Item | O que o repositório mostra |
|---|---|
| Linguagem | Python (versão não confirmada) |
| Framework | Django; o cabeçalho de `core/settings.py:4` cita 5.1 (versão em uso não confirmada) |
| Interface | Templates Django renderizados no servidor, com `django.contrib.humanize` |
| Estilo | Bootstrap 5.3.3 via CDN (`templates/base.html:11`, `templates/base.html:17`) e CSS próprio |
| Banco de dados | SQLite (`core/settings.py:86`) |
| Autenticação | `User` e sessões nativas do Django |
| Idioma e fuso | `pt-br` (`core/settings.py:114`), `America/Sao_Paulo` (`core/settings.py:116`) |
| Uploads | Sistema de arquivos local, em `media/` (`core/settings.py:129`), pasta ignorada pelo git |
| Dependências | Sem `requirements.txt`, `pyproject.toml` ou `Pipfile` |

Estrutura de pastas:

```text
.
├── manage.py          ponto de entrada dos comandos do Django
├── core/              settings, rotas raiz, WSGI e ASGI
├── usuarios/          cadastro e login
├── empresarios/       empresas, documentos, métricas, gestão de propostas
├── investidores/      sugestões, propostas de investimento, assinatura
└── templates/         layout base, partials e arquivos estáticos (CSS etc.)
```

Responsabilidade de cada app:

- **`core`**: configuração do projeto e roteamento raiz. Não tem regra de negócio.
- **`usuarios`**: telas de cadastro e de login sobre o `User` do Django. Não
  define models próprios.
- **`empresarios`**: lado de quem capta. Define `Empresas`, `Documento` e
  `Metricas`; permite cadastrar e listar empresas, anexar e excluir documentos,
  adicionar métricas e aceitar ou recusar propostas.
- **`investidores`**: lado de quem investe. Define `PropostaInvestimento`;
  oferece a busca por perfil, a página pública (para logados) da empresa, o envio
  da proposta e a assinatura.

Os quatro models de negócio estão registrados no admin (`empresarios/admin.py:6`
a `:8` e `investidores/admin.py:4`).

## 3. Modelo de dados

### Diagrama

```text
                    +--------------------------+
                    |   User (django.auth)     |
                    +--------------------------+
                       | 1                  | 1
                  user |                    | investidor
                       | N                  | N
         +--------------------+   +------------------------+
         |      Empresas      | 1 |  PropostaInvestimento  |
         |--------------------|---|------------------------|
         | nome, cnpj, site   | N | valor, percentual      |
         | percentual_equity  |   | status (AS/PE/PA/PR)   |
         | valor, area, ...   |   | rg, selfie             |
         | > status           |   | > valuation            |
         | > valuation        |   +------------------------+
         +--------------------+       empresa -> Empresas
             | 1           | 1
     empresa |             | empresa
             | N           | N
     +-------------+   +-------------+
     |  Documento  |   |  Metricas   |
     |-------------|   |-------------|
     | titulo      |   | titulo      |
     | arquivo     |   | valor       |
     +-------------+   +-------------+

     > = propriedade calculada (não é coluna no banco)
```

### Relacionamentos

| Origem | Campo | Destino | Cardinalidade | `on_delete` | Evidência |
|---|---|---|---|---|---|
| `Empresas` | `user` | `User` | N empresas para 1 usuário | `DO_NOTHING` | `empresarios/models.py:30` |
| `Documento` | `empresa` | `Empresas` | N documentos para 1 empresa | `DO_NOTHING` | `empresarios/models.py:60` |
| `Metricas` | `empresa` | `Empresas` | N métricas para 1 empresa | `DO_NOTHING` | `empresarios/models.py:68` |
| `PropostaInvestimento` | `empresa` | `Empresas` | N propostas para 1 empresa | `DO_NOTHING` | `investidores/models.py:15` |
| `PropostaInvestimento` | `investidor` | `User` | N propostas para 1 usuário | `DO_NOTHING` | `investidores/models.py:16` |

### `Empresas` (`empresarios/models.py:8`)

| Campo | Tipo | Observação |
|---|---|---|
| `user` | FK para `User` | dono da empresa |
| `nome` | `CharField(50)` | |
| `cnpj` | `CharField(30)` | sem validação de formato |
| `site` | `URLField` | |
| `tempo_existencia` | `CharField(2)`, choices | `-6` menos de 6 meses, `+6` mais de 6 meses, `+1` mais de 1 ano, `+5` mais de 5 anos; padrão `-6` |
| `descricao` | `TextField` | |
| `data_final_captacao` | `DateField` | prazo da captação |
| `percentual_equity` | `IntegerField` | percentual da empresa oferecido |
| `estagio` | `CharField(4)`, choices | `I` ideia, `MVP`, `MVPP` MVP com clientes pagantes, `E` pronta para escalar; padrão `I` |
| `area` | `CharField(3)`, choices | `ED` Ed-tech, `FT` Fintech, `AT` Agrotech |
| `publico_alvo` | `CharField(3)` | o formulário oferece `B2C` e `B2B` |
| `valor` | `DecimalField(9, 2)` | valor que se deseja captar |
| `pitch` | `FileField` | gravado em `media/pitchs/` |
| `logo` | `FileField` | gravado em `media/logo/` |

Propriedades calculadas:

- **`Empresas.status`** (`empresarios/models.py:49`): devolve o selo HTML
  "Captação finalizada" se a data de hoje for posterior a `data_final_captacao`;
  caso contrário, "Em captação". Não tem relação com o status das propostas.
- **`Empresas.valuation`** (`empresarios/models.py:56`):
  `100 * valor / percentual_equity`, arredondado para duas casas e devolvido
  como `float`. É o valor total da empresa implícito na oferta.

### `Documento` (`empresarios/models.py:59`)

| Campo | Tipo | Observação |
|---|---|---|
| `empresa` | FK para `Empresas` | empresa à qual o documento pertence |
| `titulo` | `CharField(30)` | |
| `arquivo` | `FileField` | gravado em `media/documentos/` |

Não tem propriedades calculadas. A posse é indireta: `documento.empresa.user`.

### `Metricas` (`empresarios/models.py:67`)

| Campo | Tipo | Observação |
|---|---|---|
| `empresa` | FK para `Empresas` | empresa à qual a métrica pertence |
| `titulo` | `CharField(30)` | |
| `valor` | `FloatField` | exibido com o prefixo `R$` na página da empresa |

Não tem propriedades calculadas. A posse é indireta: `metrica.empresa.user`.

### `PropostaInvestimento` (`investidores/models.py:6`)

| Campo | Tipo | Observação |
|---|---|---|
| `valor` | `DecimalField(9, 2)` | quanto o investidor oferece |
| `percentual` | `FloatField` | fatia da empresa pedida em troca |
| `empresa` | FK para `Empresas` | empresa alvo |
| `investidor` | FK para `User` | autor da proposta |
| `status` | `CharField(2)`, choices | `AS` aguardando assinatura, `PE` proposta enviada, `PA` proposta aceita, `PR` proposta recusada; padrão `AS` |
| `selfie` | `FileField`, opcional | gravado em `media/selfie/` |
| `rg` | `FileField`, opcional | gravado em `media/rg/` |

Propriedade calculada:

- **`PropostaInvestimento.valuation`** (`investidores/models.py:25`):
  `100 * valor / percentual`. É o valor total da empresa implícito na proposta.
  Não trata `percentual` igual a zero.

## 4. Rotas

"Login" indica o decorador `@login_required`, que redireciona visitantes para
`/usuarios/logar` (`core/settings.py:27`). "Posse" indica se a view confere que o
recurso pertence a quem fez a requisição. Nenhuma view de negócio restringe o
método HTTP com um decorador.

### Raiz (`core/urls.py`)

| Rota | View | Finalidade | Autenticação |
|---|---|---|---|
| `admin/` (`core/urls.py:23`) | `admin.site.urls` | Painel administrativo do Django | Login de usuário *staff*, com as permissões do admin |

Além disso, `core/urls.py:27` acrescenta `static(settings.MEDIA_URL, ...)`, que
serve os arquivos enviados em `/media/`. **Não exige autenticação.** Esse helper
do Django só atua com `DEBUG = True`.

### `usuarios` (`usuarios/urls.py`)

| Rota | View | Finalidade | Autenticação |
|---|---|---|---|
| `usuarios/cadastro/` (`usuarios/urls.py:5`) | `cadastro` | GET mostra o formulário; POST cria o usuário | Pública; logado é redirecionado |
| `usuarios/logar/` (`usuarios/urls.py:6`) | `logar` | GET mostra o formulário; POST autentica | Pública; logado é redirecionado |

### `empresarios` (`empresarios/urls.py`)

| Rota | View | Finalidade | Autenticação |
|---|---|---|---|
| `empresarios/cadastrar_empresa/` (`empresarios/urls.py:7`) | `cadastrar_empresa` | Formulário e criação de empresa | Login |
| `empresarios/listar_empresas/` (`empresarios/urls.py:8`) | `listar_empresas` | Lista as empresas do usuário, com filtro por nome | Login; consulta já filtrada por dono |
| `empresarios/empresa/<int:id>` (`empresarios/urls.py:9`) | `empresa` | Painel da empresa: captação, documentos, propostas `PE` | Login + posse |
| `empresarios/add_doc/<int:id>` (`empresarios/urls.py:10`) | `add_doc` | Anexa um documento à empresa | Login + posse (ver A04) |
| `empresarios/excluir_doc/<int:id>` (`empresarios/urls.py:11`) | `excluir_doc` | Exclui um documento (`id` é do documento) | Login + posse |
| `empresarios/add_metrica/<int:id>` (`empresarios/urls.py:12`) | `add_metrica` | Adiciona uma métrica à empresa | Login, **sem checagem de posse** (A02) |
| `empresarios/gerenciar_proposta/<int:id>` (`empresarios/urls.py:13`) | `gerenciar_proposta` | Aceita ou recusa uma proposta via `?acao=` | Login, **sem checagem de posse** (A01) |

### `investidores` (`investidores/urls.py`)

| Rota | View | Finalidade | Autenticação |
|---|---|---|---|
| `investidores/sugestao/` (`investidores/urls.py:5`) | `sugestao` | Busca de empresas por perfil, áreas e valor | Login |
| `investidores/ver_empresa/<int:id>` (`investidores/urls.py:6`) | `ver_empresa` | Página da empresa para o investidor | Login; visível a qualquer logado |
| `investidores/realizar_proposta/<int:id>` (`investidores/urls.py:7`) | `realizar_proposta` | Cria uma proposta em `AS` | Login |
| `investidores/assinar_contrato/<int:id>` (`investidores/urls.py:8`) | `assinar_contrato` | Recebe RG e selfie e muda a proposta para `PE` | Login, **sem checagem de posse** (A03) |

## 5. Fluxos principais

### 5.1. Cadastro e login

1. O visitante abre `/usuarios/cadastro/` e informa username, senha e confirmação.
2. A view confere se as senhas coincidem, se a senha tem ao menos 6 caracteres e
   se o username está livre (`usuarios/views.py:20` a `:32`).
3. O usuário é criado com `create_user`, que grava a senha com hash
   (`usuarios/views.py:34`), e é levado ao login.
4. Após autenticar (`usuarios/views.py:51` a `:55`), cai na tela de cadastro de
   empresa. Não há rota de logout.

### 5.2. Cadastro de empresa

1. O empresário preenche `/empresarios/cadastrar_empresa/`, incluindo pitch e logo.
2. A view monta o objeto `Empresas` com os dados do POST e o salva com o usuário
   logado como dono (`empresarios/views.py:37` a `:54`). Não há `Form` nem
   `full_clean()`; qualquer exceção vira "Erro interno do sistema".
3. A empresa aparece em `/empresarios/listar_empresas/`; o botão "Abrir" leva ao
   painel, onde se anexam documentos e métricas.

### 5.3. Sugestão ao investidor

1. Em `/investidores/sugestao/`, o investidor escolhe o perfil (`C`, `D` ou `M`),
   uma ou mais áreas e o valor máximo que deseja investir.
2. A view filtra por perfil (`investidores/views.py:22` a `:27`), depois por área
   (`investidores/views.py:29`).
3. Só ficam as empresas em que o valor informado compra ao menos 1% pelo
   valuation esperado (`investidores/views.py:33` e `:34`).
4. Cada resultado leva a `/investidores/ver_empresa/<id>`.

### 5.4. Proposta

1. Na página da empresa, o investidor informa valor e percentual desejado.
2. `realizar_proposta` soma o percentual das propostas já aceitas e barra o pedido
   que ultrapassaria `percentual_equity` (`investidores/views.py:66` a `:74`).
3. Calcula o valuation implícito e barra o que ficar abaixo da metade do valuation
   esperado (`investidores/views.py:76` a `:80`).
4. Passando, cria a proposta com status `AS` e redireciona para a assinatura
   (`investidores/views.py:82` a `:91`).

### 5.5. Assinatura

1. `assinar_contrato` só atende propostas em `AS`; fora disso responde 404
   (`investidores/views.py:97` e `:98`).
2. O GET mostra o contrato (hoje, texto *Lorem Ipsum*) e os campos de RG e selfie.
3. O POST grava os arquivos recebidos e muda o status para `PE`
   (`investidores/views.py:103` a `:109`). O código não exige que os arquivos
   tenham sido enviados (ver A04).

### 5.6. Aceite ou recusa

1. O painel da empresa lista as propostas em `PE` (`empresarios/views.py:92`),
   cada uma com os links "Aceitar" e "Negar"
   (`empresarios/templates/empresa.html:174` e `:176`).
2. Os links fazem um **GET** em `gerenciar_proposta` com `?acao=aceitar` ou
   `?acao=recusar`, que grava `PA` ou `PR` (`empresarios/views.py:158` a `:165`).

### 5.7. Status da proposta e transições

| Status | Significado | Como se chega |
|---|---|---|
| `AS` | Aguardando assinatura | Criação da proposta (padrão em `investidores/models.py:17`) |
| `PE` | Proposta enviada | Assinatura, a partir de `AS` (`investidores/views.py:108`) |
| `PA` | Proposta aceita | Aceite pelo empresário (`empresarios/views.py:160`) |
| `PR` | Proposta recusada | Recusa pelo empresário (`empresarios/views.py:163`) |

**Fluxo pretendido**, o que a interface conduz:

```text
  criação          assinatura           aceite
 ---------> [ AS ] ------------> [ PE ] --------> [ PA ]
                                    |
                                    |   recusa
                                    +-----------> [ PR ]
```

**O que o código realmente permite:** `AS` para `PE` é protegido pela checagem de
status. Já `gerenciar_proposta` **não confere o status atual nem o dono**
(`empresarios/views.py:154` a `:165`). Assim, qualquer usuário logado pode levar
qualquer proposta a `PA` ou `PR`, inclusive:

- `AS` para `PA`, aceitando uma proposta que nunca foi assinada;
- `AS` para `PR`, recusando antes da assinatura;
- `PA` para `PR` e `PR` para `PA`, revertendo uma decisão já tomada.

## 6. Regras de negócio

| Regra | Definição | Evidência |
|---|---|---|
| Valuation esperado | `100 * valor / percentual_equity` | `empresarios/models.py:57` |
| Valuation da proposta | `100 * valor / percentual` | `investidores/models.py:26`, `investidores/views.py:76` |
| Valuation atual | `100 * total aceito / percentual aceito`; 0 se nada foi aceito | `empresarios/views.py:91` |
| Limite de equity | percentual já aceito (`PA`) + percentual pedido não pode passar de `percentual_equity`; conferido só na criação da proposta | `investidores/views.py:66` a `:74` |
| Valuation mínimo | o valuation da proposta deve ser ao menos a metade (truncada para inteiro) do valuation esperado | `investidores/views.py:78` |
| Limiar de 80% | a captação é dita "concretizada" quando o percentual aceito é maior ou igual a 80% de `percentual_equity`; hoje isso só altera a mensagem exibida | `investidores/views.py:50` e `:51`, `investidores/templates/ver_empresa.html:43` a `:49` |
| Sugestão mínima | o valor do investidor deve comprar ao menos 1% da empresa | `investidores/views.py:33` e `:34` |

Filtros por perfil de investidor:

- **`C` (Conservador):** empresas com mais de 5 anos (`+5`) **e** em estágio "pronta
  para escalar" (`E`) (`investidores/views.py:23`).
- **`D` (Despojado):** empresas com `-6`, `+6` ou `+1` de existência, **exceto** as
  em estágio `E` (`investidores/views.py:25`).
- **`M` (Intermediário):** pelo código, empresas cujo tempo de existência não é
  `+5` **nem** `-6`, `+6` ou `+1`, exceto estágio `E`. Como esses são todos os
  valores possíveis, o filtro tende a não retornar nada (`investidores/views.py:27`,
  achado A10).

### Exemplo numérico (fictício)

A empresa fictícia "Horta Digital" quer captar **R$ 100.000** oferecendo **10%**.

- Valuation esperado: `100 * 100.000 / 10` = **R$ 1.000.000**.
- Valuation mínimo aceito em uma proposta: metade, ou seja, **R$ 500.000**.
- Proposta de R$ 30.000 por 5%: valuation de R$ 600.000. **Passa.**
- Proposta de R$ 20.000 por 5%: valuation de R$ 400.000. **É barrada**, e a
  mensagem exibida diz que o mínimo é R$ 1.000.000, o que está errado (A06).
- Com 6% já aceitos, um pedido de mais 5% daria 11%, acima dos 10% ofertados.
  **É barrado** pelo limite de equity.
- Limiar de 80%: `80% de 10%` = **8%**. Com 6% aceitos a captação não está
  concretizada; com 8% está.
- Sugestão: quem informa R$ 10.000 compraria 1% e **vê** a empresa; quem informa
  R$ 5.000 compraria 0,5% e **não vê**.

## 7. Achados

Critério de severidade: **Crítica** permite que terceiros alterem dados ou
decisões de negócio alheias, ou compromete a aplicação; **Alta** expõe dados,
quebra uma função importante ou uma regra de negócio; **Média** causa erro ou
comportamento incorreto em casos específicos; **Baixa** é dívida técnica ou
acabamento.

Os oito pontos levantados na spec correspondem a A01 a A08, na mesma ordem.
**Todos os oito foram confirmados; nenhum foi descartado.** A09 em diante são
achados adicionais.

### A01. Aceite ou recusa de propostas de qualquer empresa, via GET

- **Status:** confirmado (ponto 1)
- **Severidade:** Crítica
- **Evidência:** `empresarios/views.py:156` (busca só por `id`),
  `empresarios/views.py:165` (grava sem checagens),
  `empresarios/templates/empresa.html:174` e `empresarios/templates/empresa.html:176`
  (links GET)
- **Impacto:** qualquer usuário logado aceita ou recusa propostas alheias trocando
  o `id` na URL, inclusive propostas não assinadas ou já decididas. Por ser GET,
  a ação não passa pela proteção CSRF e pode ser disparada por um link em outra
  página aberta pelo empresário.
- **Recomendação:** exigir POST com token CSRF, buscar com
  `get_object_or_404(..., empresa__user=request.user, status='PE')` e rejeitar
  valores de `acao` fora de `aceitar`/`recusar`.

### A02. Métricas podem ser inseridas em empresas alheias

- **Status:** confirmado (ponto 2)
- **Severidade:** Crítica
- **Evidência:** `empresarios/views.py:139` (busca só por `id`),
  `empresarios/views.py:148` (grava sem comparar `empresa.user`)
- **Impacto:** um usuário logado publica indicadores falsos na página de qualquer
  empresa, que é o material usado por investidores para decidir. Além disso,
  `valor` não é validado antes de ir para um `FloatField`.
- **Recomendação:** filtrar a empresa por `user=request.user`, exigir POST e
  validar os campos com um `ModelForm`.

### A03. Assinatura de propostas de outros investidores

- **Status:** confirmado (ponto 3)
- **Severidade:** Crítica
- **Evidência:** `investidores/views.py:95` (busca só por `id`); entre
  `investidores/views.py:97` e `investidores/views.py:109` não há comparação de
  `pi.investidor` com `request.user`
- **Impacto:** qualquer usuário logado vê a tela de assinatura de uma proposta
  alheia em `AS` e pode assiná-la com arquivos próprios (ou nenhum), levando-a a
  `PE` sem o consentimento do autor.
- **Recomendação:** buscar com `get_object_or_404(..., investidor=request.user)`.

### A04. Validação de upload frágil ou inexistente

- **Status:** confirmado (ponto 4)
- **Severidade:** Alta
- **Evidência:** `empresarios/views.py:100` (`split('.')[1]`, antes do teste de nulo
  em `empresarios/views.py:111` e antes da checagem de posse em
  `empresarios/views.py:102`); `empresarios/views.py:33` e `empresarios/views.py:34`
  (pitch e logo); `investidores/views.py:103` e `investidores/views.py:104` (RG e
  selfie)
- **Impacto:** POST sem arquivo, ou com nome sem ponto, gera erro 500. `split('.')[1]`
  pega o segundo trecho do nome, não a extensão: `relatorio.2026.pdf` é recusado e
  `arquivo.pdf.html` é aceito. Pitch, logo, RG e selfie não têm checagem de tipo
  nem de tamanho, e a assinatura chega a `PE` mesmo sem RG e selfie. **Hipótese:**
  um HTML ou SVG enviado por esses campos e servido em `/media/` pode executar
  script na origem da aplicação (XSS armazenado); não foi testado.
- **Recomendação:** testar a presença do arquivo primeiro, validar a extensão final
  (`FileExtensionValidator`), o conteúdo e o tamanho, e tornar RG e selfie
  obrigatórios na assinatura.

### A05. `sugestao` quebra com perfil inesperado ou valor inválido

- **Status:** confirmado (ponto 5)
- **Severidade:** Média
- **Evidência:** `investidores/views.py:22` a `investidores/views.py:27` (cadeia
  `if/elif` sem `else`), uso de `empresas` em `investidores/views.py:29`,
  `float(valor)` sem validação em `investidores/views.py:33`
- **Impacto:** um `tipo` diferente de `C`, `D` ou `M` gera `UnboundLocalError` (500).
  Valor vazio ou não numérico gera exceção assim que houver uma empresa candidata,
  e uma empresa com valuation zero causa divisão por zero na mesma linha.
- **Recomendação:** validar a entrada com um `Form` (`ChoiceField` para o perfil,
  `DecimalField` positivo para o valor) e ignorar empresas com valuation zero.

### A06. Valuation mínimo: mensagem errada, tipos misturados e divisão por zero

- **Status:** confirmado (ponto 6)
- **Severidade:** Alta
- **Evidência:** `investidores/views.py:78` (compara com `valuation / 2`),
  `investidores/views.py:79` (mensagem mostra `empresa.valuation` integral),
  `investidores/views.py:72` (`float(percentual)`), `investidores/views.py:76`
  (`int(valor)` e `int(percentual)`)
- **Impacto:** o investidor é informado de um mínimo que é o dobro do real. Um
  percentual fracionário como `2.5` passa por `float` e quebra em `int` (500),
  embora o model aceite `FloatField`; o mesmo ocorre com valor com centavos.
  Percentual `0` causa `ZeroDivisionError`.
- **Recomendação:** converter uma única vez para `Decimal`, exigir percentual maior
  que zero, calcular o mínimo em uma variável e usá-la na comparação e na mensagem.

### A07. `excluir_doc` redireciona com o id errado no acesso negado

- **Status:** confirmado (ponto 7)
- **Severidade:** Baixa
- **Evidência:** `empresarios/views.py:131` (usa `id`, que é o do documento), em
  contraste com `empresarios/views.py:135` (usa `documento.empresa.id`)
- **Impacto:** quem tem o acesso negado é enviado ao painel de uma empresa qualquer
  cujo id coincide com o do documento, ou a um erro 500 se ela não existir.
- **Recomendação:** redirecionar para `listar_empresas` ou responder 404.

### A08. `objects.get` sem tratamento e `except` genérico

- **Status:** confirmado (ponto 8)
- **Severidade:** Média
- **Evidência:** `objects.get` sem tratamento em `empresarios/views.py:74`,
  `empresarios/views.py:97`, `empresarios/views.py:128`, `empresarios/views.py:139`,
  `empresarios/views.py:156`, `investidores/views.py:42`, `investidores/views.py:64`
  e `investidores/views.py:95`; `except:` sem tipo em `empresarios/views.py:55`
- **Impacto:** um id inexistente produz `DoesNotExist` e erro 500 em vez de 404. O
  `except` sem tipo esconde a causa real de falhas no cadastro, não registra log
  e captura até `KeyboardInterrupt` e `SystemExit`.
- **Recomendação:** usar `get_object_or_404`, validar com `ModelForm` e capturar
  apenas exceções esperadas, registrando-as em log.

### A09. `SECRET_KEY` versionada no código

- **Status:** confirmado
- **Severidade:** Crítica
- **Evidência:** variável `SECRET_KEY`, definida como literal em `core/settings.py:25`
  (valor omitido de propósito)
- **Impacto:** quem tem acesso ao repositório conhece a chave usada pelo Django para
  assinaturas criptográficas. Se a mesma chave for usada em um ambiente exposto,
  dados assinados podem ser forjados. Removê-la do código não a apaga do histórico
  do git.
- **Recomendação:** gerar uma chave nova, lê-la de variável de ambiente e considerar
  a atual comprometida.

### A10. O perfil Intermediário (`M`) tende a não retornar empresas

- **Status:** confirmado por leitura
- **Severidade:** Alta
- **Evidência:** `investidores/views.py:27`, comparado aos choices em
  `empresarios/models.py:10` a `empresarios/models.py:13`
- **Impacto:** as duas condições excluem `+5`, `-6`, `+6` e `+1`, isto é, todos os
  choices. Com dados válidos, uma das três opções da busca fica sempre vazia. Só
  apareceriam empresas gravadas com valor fora dos choices.
- **Recomendação:** definir a regra de negócio do perfil intermediário e cobri-la
  com teste (há um `TODO` na linha 26).

### A11. O aceite não revalida o limite de equity

- **Status:** confirmado
- **Severidade:** Alta
- **Evidência:** o limite só é conferido na criação, em `investidores/views.py:72`,
  e considera apenas propostas `PA` (`investidores/views.py:66`); o aceite em
  `empresarios/views.py:160` não repete a conta
- **Impacto:** com 10% ofertados, duas propostas de 8% podem ser criadas enquanto
  nenhuma foi aceita e depois aceitas as duas, vendendo 16%.
- **Recomendação:** revalidar a soma no aceite, dentro de `transaction.atomic()`.

### A12. Valor e percentual negativos não são barrados

- **Status:** confirmado
- **Severidade:** Alta
- **Evidência:** `investidores/views.py:72` a `investidores/views.py:78` (nenhuma
  checagem de sinal)
- **Impacto:** valor e percentual ambos negativos produzem um valuation positivo e
  passam nas duas regras. Se aceita, a proposta reduz o total captado e o
  percentual vendido, liberando equity além do limite.
- **Recomendação:** exigir `valor > 0` e `0 < percentual <= 100` na validação e, de
  preferência, com `CheckConstraint` no model.

### A13. `Empresas.valuation` pode dividir por zero

- **Status:** confirmado
- **Severidade:** Média
- **Evidência:** `empresarios/models.py:57`; `percentual_equity` é um `IntegerField`
  sem validador (`empresarios/models.py:37`) e vem direto do POST
  (`empresarios/views.py:28`)
- **Impacto:** uma empresa cadastrada com 0% de equity faz falhar as páginas que
  calculam ou exibem o valuation, incluindo a sugestão para outros usuários.
- **Recomendação:** validar `1 <= percentual_equity <= 100` no model e no formulário.

### A14. RG e selfie sem controle de acesso

- **Status:** confirmado no código; a exposição em produção é **hipótese**
- **Severidade:** Alta
- **Evidência:** `investidores/models.py:18` e `investidores/models.py:19` (gravados
  sob `MEDIA_ROOT`); `core/urls.py:27` (serve `MEDIA_URL` sem autenticação)
- **Impacto:** com `DEBUG` ligado, quem souber ou adivinhar o caminho do arquivo baixa
  o documento pessoal, mesmo sem login. Com `DEBUG` desligado, `static()` não atua
  e a exposição passa a depender de como o servidor web publicar `media/`.
- **Recomendação:** guardar documentos pessoais fora da mídia pública e servi-los
  por uma view que confira login e posse; definir política de retenção (LGPD).

### A15. `on_delete=DO_NOTHING` em todas as chaves estrangeiras

- **Status:** confirmado
- **Severidade:** Média
- **Evidência:** `empresarios/models.py:30`, `empresarios/models.py:60`,
  `empresarios/models.py:68`, `investidores/models.py:15`, `investidores/models.py:16`
- **Impacto:** o Django não faz nada com os registros dependentes ao excluir uma
  empresa ou um usuário. **Hipótese:** a exclusão (por exemplo, pelo admin) falha
  com `IntegrityError` quando o banco aplica a chave estrangeira, ou deixa
  registros órfãos quando não aplica.
- **Recomendação:** escolher por relação entre `PROTECT` (propostas) e `CASCADE`
  (documentos e métricas).

### A16. Política de senha limitada ao tamanho

- **Status:** confirmado
- **Severidade:** Média
- **Evidência:** `usuarios/views.py:24`; `AUTH_PASSWORD_VALIDATORS` está definido em
  `core/settings.py:95`, mas a view não chama `validate_password`
- **Impacto:** senhas comuns, numéricas ou iguais ao username são aceitas desde que
  tenham 6 caracteres. Se o campo não vier no POST, `len` recebe `None` e gera 500.
- **Recomendação:** chamar `django.contrib.auth.password_validation.validate_password`
  ou usar `UserCreationForm`.

### A17. `DEBUG` fixo como ligado

- **Status:** confirmado
- **Severidade:** Alta
- **Evidência:** `core/settings.py:30`; `ALLOWED_HOSTS` vazio em `core/settings.py:32`
- **Impacto:** publicada assim, a aplicação mostraria páginas de erro com traceback
  e detalhes internos, o que se agrava pelos vários caminhos que geram 500.
- **Recomendação:** ler `DEBUG` e `ALLOWED_HOSTS` do ambiente, com `DEBUG` desligado
  por padrão.

### A18. Exclusão de documento via GET

- **Status:** confirmado
- **Severidade:** Média
- **Evidência:** link em `empresarios/templates/empresa.html:101`; exclusão em
  `empresarios/views.py:133`, sem checagem de método
- **Impacto:** embora a posse seja conferida, um link malicioso aberto pelo dono
  logado apaga o documento dele (CSRF), sem confirmação.
- **Recomendação:** trocar por formulário POST com `{% csrf_token %}` e usar
  `@require_POST`.

### A19. Ausência de testes automatizados

- **Status:** confirmado
- **Severidade:** Média
- **Evidência:** `usuarios/tests.py:3`, `empresarios/tests.py:3` e
  `investidores/tests.py:3` contêm só o comentário gerado pelo Django
- **Impacto:** nenhuma regra de negócio ou permissão está protegida contra regressão,
  inclusive as correções sugeridas aqui.
- **Recomendação:** começar por testes de posse (A01 a A03) e das regras de
  valuation e equity (A06, A10 a A13).

### A20. Partes inacabadas da interface

- **Status:** confirmado
- **Severidade:** Baixa
- **Evidência:** barra de progresso fixa em 25%
  (`empresarios/templates/listar_empresas.html:47`); "XYZ Investidores" fixo
  (`empresarios/templates/empresa.html:39`); contrato em *Lorem Ipsum*
  (`investidores/templates/assinar_contrato.html:41`); link "Marketplace" sem destino
  (`templates/partials/barra_navegacao.html:6`); estágio em *checkboxes* para um campo
  de valor único (`empresarios/templates/cadastrar_empresa.html:78`, lido com
  `request.POST.get` em `empresarios/views.py:29`); nenhuma rota de logout
  (`usuarios/urls.py:4` a `usuarios/urls.py:7`)
- **Impacto:** a interface mostra dados que não são reais, permite marcar vários
  estágios quando só um é gravado e não oferece como sair da conta.
- **Recomendação:** ligar os valores aos dados reais, usar *radio buttons* no estágio,
  criar o logout e substituir o texto do contrato antes de qualquer uso real.

## 8. Como rodar localmente

O repositório não fixa versões. **Versão do Python: não confirmada. Versão do
Django: não confirmada** (o projeto foi gerado com a 5.1, conforme
`core/settings.py:4`). Os passos abaixo foram derivados da estrutura do projeto e
não foram executados nesta análise.

No Windows (PowerShell):

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install "Django>=5.1,<5.2"
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

No Linux ou macOS:

```bash
python3 -m venv venv
source venv/bin/activate
pip install "Django>=5.1,<5.2"
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Observações:

- A faixa `>=5.1,<5.2` é uma sugestão a partir do cabeçalho do settings, **não
  confirmada** pelo repositório.
- Nenhum outro pacote de terceiros foi identificado nos arquivos da aplicação
  lidos, mas, sem manifest, a lista completa é **não confirmada**.
- O Bootstrap vem de CDN, então a interface precisa de internet para aparecer
  estilizada.
- `createsuperuser` só é necessário para usar o `/admin/`.
- Não há rota na raiz `/`. Depois do `runserver`, comece por
  `http://127.0.0.1:8000/usuarios/cadastro/`.

## 9. Próximos passos priorizados

**P0: antes de expor a aplicação a qualquer pessoa**

1. Adicionar checagem de posse e de status em `gerenciar_proposta`, `add_metrica` e
   `assinar_contrato` (A01, A02, A03).
2. Trocar a `SECRET_KEY` e movê-la para o ambiente; desligar `DEBUG` por padrão
   (A09, A17).
3. Tirar RG e selfie da mídia pública e validar todos os uploads (A14, A04).

**P1: integridade das regras de negócio**

4. Validar valor e percentual, incluindo sinal, zero e casas decimais (A06, A12, A13).
5. Revalidar o limite de equity no aceite, em transação (A11).
6. Definir e corrigir o filtro do perfil Intermediário (A10).
7. Converter ações que alteram estado para POST com CSRF (A01, A18).
8. Escrever testes para os itens 1 a 7 (A19).

**P2: robustez**

9. Adotar `Form`/`ModelForm` e `get_object_or_404`; remover o `except` sem tipo
   (A05, A07, A08).
10. Aplicar os validadores de senha do Django (A16).
11. Revisar os `on_delete` (A15).
12. Criar um manifest de dependências com versões fixadas, para tornar o ambiente
    reproduzível.

**P3: produto**

13. Finalizar a interface: logout, dados reais nas telas e contrato de verdade (A20).
14. Decidir o que acontece de fato quando a captação atinge 80% ou o prazo termina;
    hoje o limiar só muda uma mensagem.
