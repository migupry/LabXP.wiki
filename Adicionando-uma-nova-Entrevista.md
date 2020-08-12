Partindo da página do projeto do LabXP no Prose, você deve entrar na pasta "Entrevistas":

![entrevistas-1](https://github.com/migupry/LabXP/raw/master/wiki/entrevistas-1.png)
______
Estando na pasta "Entrevistas" no Prose você deve clicar em "NOVO ARQUIVO"

![entrevistas-novo-arquivo](https://github.com/migupry/LabXP/raw/master/wiki/entrevistas-novo-arquivo.png)
______
A primeira a coisa a se fazer é editar o nome do arquivo:

![entrevistas-nome](https://github.com/migupry/LabXP/raw/master/wiki/entrevistas-nome.png)

Clicando no nome do arquivo (assinalado em vermelho), deve se editar o nome mantendo o padrão: `_entrevistas/2020-08-11-Titulo-da-Entrevista.md`, onde a data deve ser a data da postagem, utilizando o padrão ANO-MÊS-DIA (**prestar atenção, pois o mês vem antes do dia**).
______
O próximo passo é adicionar os metadados da entrevista. **Esse passo é muito importante**. Você copiar o texto abaixo e colar no início do texto.

`---`

`title: Título da Entrevista`

`author: Bruno Barros`

`fotos: Álvaro Bernardi / LabXP`

`date: 2020-08-11T00:00:00-00:00`

`capa: 2020-08-11-imagem-de-capa.png`

`published: false`

`---`
______
A tela ficará assim:

![entrevista-metadados](https://github.com/migupry/LabXP/raw/master/wiki/entrevistas-metadata.png)
______
A estrutura geral não deve ser alterada. Deve se manter a estrutura "title: xxx", "author: xxx", etc.

O campo "fotos" é opcional, e só deve ser preenchido caso existam créditos de fotografia. Caso não existam créditos de foto, pode se excluir a linha "fotos: xxx".

O campo "date" tem a mesma estrutura do título do arquivo, ano-mês-dia. Após vem o horário, que não há necessidade de ser preenchido, pode ser mantido em "T00:00:00-00:00".

No campo "capa", se deve preencher o nome do arquivo de capa. **Esse arquivo vai ser subido para o site no final deste tutorial**, mas é interessante já se colocar o nome correto do arquivo de capa. Aqui é sugerido o padrão "ano-mes-dia-titulo-da-foto", que não é necessário, mas se evita utilizar nomes duplicados para imagens no futuro utilizando a data. A imagem de capa não tem nenhum requisito de tamanho, apenas não devendo ser muito pequena. A imagem aparecerá nas telas da seção de entrevistas, e dentro da entrevista, e será cortada automaticamente e centralizada para encaixar nas proporções desta seção. 

O campo "published" deve ser mantido com o valor "false", pois isso nos garante que **a entrevista não irá para o ar automaticamente**.
______
Embaixo da seção de metadados, onde está "**## Um Novo Post**" na imagem acima, se estrutura a entrevista. Uma das grandes razões de se utilizar o Prose, é fazer uso dos botões auxiliares para inserir conteúdo no texto

![edicao-botoes](https://github.com/migupry/LabXP/raw/master/wiki/edicao-botoes.png)

Recomenda-se utilizar "##" (que é o título de tamanho 2, ou h2) para títulos internos na entrevista. O próprio título da entrevista já é adicionado automaticamente, não precisando ser adicionado pelo editor.

O h3 (###) é utilizado para as perguntas da entrevista, e na página tem o efeito de adicionar o marcador em formato de quadrado automaticamente, então se sugere limitar para as perguntas.

Clicando no "ponto de interrogação" é possível ver orientações de como formatar textos.
