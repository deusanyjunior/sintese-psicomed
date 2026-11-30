# Trabalho de Campo: Concepções e Práticas de Saúde entre Distintas Pessoas

Visualização desenvolvida para a disciplina **Psicologia Médica, Saúde e Sociedade**, da **Escola Paulista de Medicina — Universidade Federal de São Paulo (EPM/UNIFESP)**.

## Sobre o trabalho

O projeto apresenta uma síntese visual das concepções e práticas de saúde identificadas em oito tipos de pessoas. A proposta é observar como aspectos sociais, culturais, econômicos, religiosos, profissionais e geracionais podem atravessar diferentes entendimentos sobre saúde e cuidado.

A página transforma a matriz de respostas do trabalho de campo em um fluxo vertical interativo. O movimento permite acompanhar simultaneamente cada tipo e perceber os momentos de aproximação e divergência entre suas respostas.

## Como interpretar a visualização

- Cada um dos oito tipos possui uma **cor própria**, mantida ao longo de todo o percurso.
- As linhas representam os tipos e se movimentam conforme a rolagem da página.
- Cada característica avaliada sobe pela tela junto com o fluxo.
- Quando uma característica alcança o centro da tela, as linhas se organizam integralmente nos grupos **Sim**, **Não** e, quando aplicável, **Parcial**.
- Depois do agrupamento, as linhas voltam às posições de origem antes de seguir para a próxima característica.
- A quantidade de tipos em cada resposta é indicada junto aos respectivos grupos.

A visualização não pretende estabelecer relações causais ou generalizações populacionais. Ela organiza graficamente os dados produzidos no trabalho de campo e favorece a comparação entre as respostas observadas.

## Os oito tipos

1. Mulher idosa, de classe popular, branca.
2. Pessoa travesti ou transexual.
3. Homem de meia-idade, seguidor de religião não cristã.
4. Mulher adolescente, pobre, negra.
5. Mulher de classe média alta, de meia-idade, trabalhando.
6. Homem jovem, trabalhador braçal.
7. Médica com dez anos de atuação na área.
8. Homem imigrante ou descendente direto de imigrantes, trabalhando.

## Características avaliadas

1. Considera-se saudável apenas se consegue trabalhar.
2. Sua saúde depende da saúde das pessoas com quem mora.
3. Cuida de si de forma autônoma.
4. Apresenta um conceito pessoal sobre saúde.
5. Confia na ciência.
6. Utiliza soluções além da alopatia.
7. Confia na espiritualidade.
8. Valoriza diretamente a saúde mental.
9. Valoriza a atividade física.
10. Relaciona saúde com dinheiro.

## Dados e respostas

Os dados foram estruturados a partir da planilha local `Síntese dos grupos - Psicomed - Página1.csv`. Por decisão do projeto, esse arquivo-fonte não é incluído no repositório. Para a visualização, as variações de escrita das respostas foram normalizadas em três categorias:

- **Sim**
- **Não**
- **Parcial**

Essa normalização preserva o sentido geral registrado na matriz e permite representar as respostas de maneira consistente no diagrama.

## Equipe

### Orientadores

- Denise Martin
- Fabio Augusto do Prado Marmirolli

### Alunos

- Adriana Nathalia da Silva
- Ana Clara Anunciacao Pimentel
- Antonio Deusany de Carvalho Junior
- Beatriz Maia Casselli
- Brendo Nonato dos Santos
- Clara Cardoso Reis
- Edison dos Reis
- Enzo Moraes Fantini
- Gabriel Clem Albuquerque Sasdelli
- Gabriella Silva Araujo
- Henrique Dias de Oliveira
- Isabela Harumy Ito
- Joao Pedro Pessin Bueno
- Julia Barboza Alves de Carvalho
- Julio Cesar Dias Silva
- Laura Pinheiro Dourado Batista
- Lorena Martins de Brito
- Lucas Araujo Macadura
- Lucas Ungaro Almeida
- Marcone Alves Ferreira Junior
- Mariana Moreira dos Reis
- Paola Martinelli Barreto de Oliveira
- Raiane Rodrigues Quaresma Bahia
- Simone Bispo dos Santos
- Thiago Henrique de Souza

## Estrutura do projeto

- `index.html`: página acadêmica e visualização interativa em SVG e JavaScript.
- Fonte de dados local, não versionada: `Síntese dos grupos - Psicomed - Página1.csv`.
- `unifesp.png`: identidade visual da Universidade Federal de São Paulo.
- `epm.png`: identidade visual da Escola Paulista de Medicina.

## Recursos técnicos

A visualização foi construída com **HTML, CSS, SVG e JavaScript**, sem biblioteca gráfica externa. O movimento das linhas, o agrupamento das respostas e a posição das características são calculados continuamente de acordo com a rolagem da página.
