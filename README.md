# Relacionamentos no Reddit
Projeto de análise exploratória de dados da disciplina **Introdução à Ciência de Dados** (Ciência de Dados e Inteligência Artificial, UFPB).

#### Explicação do conjunto de dados
Os dados por nós obtidos foram retirados de 2366 posts e 177024 comentários, os quais pertencem a quatro subreddits distintos: r/relationships, r/relationship_advice ('all time' e 'past year'), r/gayrelationships e r/actuallesbians. Além disso, é válido pontuar que adicionamos as extrações em csv's, os quais estão organizados em 205 colunas ('AutorPost', 'Título', 'Estado/Flair', 'Link', 'Conteúdo', 'AutorCom 1',..., 'AutorCom 100', 'Comentário 1',..., 'Comentário 100'). O notebook acrescenta a coluna 'fonte' (arquivo de origem do post), por isso aparecem 206 colunas ao carregar os dados. Quanto à distribuição de cada dataset individualmente, nota-se:
| Subreddit | Período | Posts | Comentários |
|---|---|---|---|
| r/relationships | Todos os tempos | 491 | 46947 |
| r/relationship_advice | Todos os tempos | 487 | 48347 |
| r/relationship_advice | Último ano | 462 | 45372 |
| r/gayrelationships | Último ano | 472 | 7414 |
| r/actuallesbians | Último ano | 454 | 28944 |

Inicialmente, o projeto também contava com um conjunto referente ao r/interracialdating. Entretanto, ao conferir os links dos posts, verificou-se que os 464 posts do arquivo pertenciam, na verdade, ao r/relationship_advice, sendo 462 deles idênticos aos do conjunto 'past year' desse subreddit, haja vista que a coleta foi realizada com a URL incorreta. Além disso, uma nova coleta não foi possível, uma vez que o Reddit passou a bloquear o acesso automatizado ao 'old.reddit.com' (erro 403). Assim, optamos por retirar o arquivo do projeto, a fim de evitar a duplicação de posts e a distorção das comparações entre as comunidades.
#### Explicação do processo de coleta de dados
Em suma, a coleta foi realizada a partir do web scraping aplicado ao 'old.reddit.com'. A justificativa para tal escolha se dá devido à simplicidade com que o site foi construído, haja vista que, por não depender de JavaScript, a extração de dados tradicional se torna possível ([Bernard, 2026](https://roundproxies.com/blog/reddit/)). Assim, para tal, fizemos uso de um script ('raspagem.py'), o qual percorre a listagem "top" do período escolhido, página por página, até o limite de 40 páginas (uma vez que o Reddit restringe a listagem a aproximadamente 1000 publicações). Além disso, urge pontuar que a navegação entre as páginas é realizada a partir do botão de próxima página, configurado na interface do site. 

No tocante à funcionalidade do script, vê-se que esse extrai o autor, título, flair e o endereço, para, em seguida, acessar a página do post para obter o texto e os comentários. Além disso, foram descartados os comentários do usuário 'AutoModerator' e aqueles marcados como '[deleted]' ou '[removed]'. Quanto às quebras de linhas, estas foram substituídas por '|', enquanto os valores ausentes foram preenchidos com 'Desconhecido', 'Sem Estado/Flair' e 'Post sem texto (Link ou Imagem)'. 

#### Descrição de cada coluna
| Coluna | Descrição | Exemplo |
|---|---|---|
| `AutorPost` | Usuário que publicou o post | `usuario_exemplo` |
| `Título` | Título do post | `Peguei meu marido no flagra...` |
| `Estado/Flair` | Etiqueta do post | `Sem Estado/Flair` |
| `Link` | URL do post | `https://old.reddit.com/r/.../comments/...` |
| `Conteúdo` | Texto do post | `Meus pais se divorciaram quando eu estava na pré-escola...` |
| `AutorCom N` | Autor do N-ésimo comentário (N de 1 a 100) | `outro_usuario` |
| `Comentário N` | Texto do N-ésimo comentário (N de 1 a 100) | `Pergunte à sua mãe se ela pode mudar sua genética...` |
#### Limitações dos dados
- Amostra: apenas posts da listagem "top", que não representam a comunidade inteira.
- Coleta: máximo de 100 comentários por post, sem data de publicação nem pontuação; os comentários do próprio autor do post, que não conseguimos separar, também entram na contagem.
- Comunidades: o r/interracialdating foi retirado por erro na coleta e bloqueio do Reddit.
- Idade e gênero: extraídos só dos títulos no padrão adotado ("M" e "F"), o que abrange 69,3% dos posts de conselho; os autores que não informam esses dados podem ter um perfil distinto.
- Temas e conselhos: identificados por palavras-chave em inglês, sem considerar o contexto; uma expressão como "leave him" pode aparecer em frases que não são conselhos. Os resultados dos conselhos são sensíveis às expressões escolhidas (seção 4.3.3 do relatório), e não houve validação manual de uma amostra.
- r/actuallesbians: mais de 60% dos posts sem texto e textos curtos, o que dificulta a comparação.
- Limite de comentários: o teto de 100 comentários por post faz mais da metade dos posts com texto chegar a esse valor, o que comprime as médias e dificulta comparar as faixas de tamanho e de sentimento.
- Agrupamento: a silhouette média da solução k=3 foi baixa (0,137), indicando grupos pouco separados; os resultados dependem do número de grupos e das variáveis escolhidas e, como dez das treze variáveis são temas binários, a presença de certos temas pode influenciar a formação dos grupos. Por isso, tratamos os agrupamentos como perfis exploratórios desta amostra, não como tipos definitivos de post.

#### Estrutura do repositório
```
reddit-relationships/
├── data/                      
│   ├── relationships_top_alltime.csv
│   ├── relationship_advice.csv
│   ├── relationship_advice_pastyear.csv
│   ├── gayrelationship_pastyear.csv
│   └── actuallesbians_pastyear.csv
├── data_limpo/                
│   ├── posts.csv
│   └── comentarios.csv
├── docs/                      
├── figures/                   
├── notebooks/
│   ├── leitura.ipynb
│   ├── limpeza.ipynb
│   └── relatorio-final.ipynb
├── src/
│   └── raspagem.py
├── .env                       
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

| Item | Descrição |
|---|---|
| `src/raspagem.py` | Script de coleta (web scraping do old.reddit.com) |
| `notebooks/leitura.ipynb` | Carregamento e verificação da qualidade dos dados |
| `notebooks/limpeza.ipynb` | Limpeza e pré-processamento dos dados |
| `notebooks/relatorio-final.ipynb` | Relatório final de análise |
| `data/` | CSVs coletados (ver link do Google Drive) |
| `data_limpo/` | Tabelas limpas e anonimizadas |
| `docs/` | Documentos do projeto |
| `figures/` | Gráficos do relatório exportados em PNG, para os slides |
| `requirements.txt` | Bibliotecas necessárias |
| `.env` | Cookie de acesso e *salt* da anonimização (cada pessoa cria o seu arquivo) |

#### Como reproduzir
1. Crie e ative um ambiente virtual e instale as [bibliotecas](requirements.txt):
```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
```
2. Crie um arquivo `.env` na raiz com o cookie da sua sessão do Reddit e o *salt* usado na anonimização (o mesmo para todo o grupo):
```
REDDIT_COOKIE='cole_aqui_o_cookie'
HASH_SALT=cole_aqui_o_salt
```
3. Baixe os CSVs pelo link do Google Drive e coloque-os na pasta `data/`.
4. Execute o `notebooks/relatorio-final.ipynb` (*Run All*).

Para refazer a coleta, edite em `src/raspagem.py` a URL do subreddit (`url_atual`) e o nome do arquivo de saída (`NOME_ARQUIVO_SAIDA`), rode o comando abaixo na raiz do projeto e mova o CSV gerado para `data/`:
```bash
python src/raspagem.py
```
A coleta de cada subreddit leva dezenas de minutos por causa das pausas entre as requisições. Atualmente, o Reddit tem bloqueado esse tipo de acesso (erro 403).

#### Link do Google Drive
 [Dados do projeto](https://drive.google.com/drive/u/4/folders/1jatpj7-MGdezqWZKNTkjlBcMaB7bKh6o?hl=pt-br)

### Aspectos éticos e legais

Os dados foram coletados de posts e comentários públicos do Reddit, apenas para fins acadêmicos. Eles incluem nomes de usuário e podem tratar de temas sensíveis, como orientação sexual e origem étnico-racial ([Lei Geral de Proteção de Dados, Lei 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)). Por isso, os resultados são apresentados de forma agregada, sem expor usuários, e os CSVs não são redistribuídos fora do contexto da disciplina. A coleta foi feita com pausas entre as requisições, e o uso dos dados respeita diretamente os Termos de Uso do Reddit.


###  Integrantes

| | Nome | GitHub |
|---|---|---|
| <img src="https://github.com/cec1l14.png" width="40"> | Cecília Candeia | [@cec1l14](https://github.com/cec1l14) |
| <img src="https://github.com/italoosilva.png" width="40"> | Ítalo Silva | [@italoosilva](https://github.com/italoosilva) |
| <img src="https://github.com/techteus.png" width="40"> | Matheus Fernandes | [@techteus](https://github.com/techteus) |