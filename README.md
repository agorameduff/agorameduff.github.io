# Site do Ágora – A Voz da Medicina UFF

Site estático (um `index.html` + arquivos de conteúdo em `conteudo/`), sem programação no servidor.
As matérias das 10 edições foram extraídas dos PDFs e podem ser lidas no próprio site.

## Estrutura

| Arquivo | O que tem |
|---|---|
| `index.html` | Página inteira: visual, capa, edições, matérias, colunas, textos avulsos, Ágora FM, vídeos, história, Instagram |
| `conteudo/config.json` | Links das redes, canal do YouTube, podcast, IDs dos PDFs no Drive, expediente |
| `conteudo/edicoes.json` | Matérias das edições (gerado pelo script, não edite à mão) |
| `conteudo/colunas.json` | Colunas fixas: nome, descrição, colunista e quais textos entram nelas |
| `conteudo/avulsos.json` | Textos avulsos (publicados só no site) |
| `conteudo/historia.json` | Linha do tempo da página "Nossa História" |
| `img/` | Logo, máquina de escrever e capas das edições |
| `ferramentas/` | Scripts que extraem o texto dos PDFs (`extrair.py`, `blocos.py`, `montar.py`) e os mapas de cada edição |

## Publicar um texto avulso

Acrescente um objeto em `conteudo/avulsos.json`:

```json
[
  {
    "slug": "minha-opiniao-sobre-x",
    "titulo": "Minha opinião sobre X",
    "autor": "Nome da Pessoa",
    "data": "30 de novembro de 2026",
    "secao": "Opinião",
    "linhaFina": "Uma frase que resume o texto (opcional)",
    "paragrafos": [
      "Primeiro parágrafo.",
      "## Um intertítulo (opcional)",
      "Segundo parágrafo."
    ]
  }
]
```

O `slug` vira o endereço: `site/#texto-minha-opiniao-sobre-x`. Use só letras minúsculas, números e hífens.

## Colunas

Cada coluna em `conteudo/colunas.json` junta automaticamente os textos das edições pelo `filtro`
(`secoes`: seções exatas; `titulos`: começo do título; `autores`: opcional). Para publicar um texto
**exclusivo** de uma coluna, coloque-o em `textos` da própria coluna, no mesmo formato dos avulsos.
Para criar uma coluna nova (ex.: uma coluna assinada), copie um bloco, troque `slug`, `nome`,
`descricao`, `colunista` e o filtro.

## Nova edição

1. Salve o PDF como `_fontes/NN.pdf` (ex.: `11.pdf`).
2. Rode `.venv\Scripts\python.exe -I ferramentas\extrair.py` e `... ferramentas\blocos.py`
   (gera a capa em `img/capas/` e os blocos de texto em `_fontes/blocos/NN.txt`).
3. Crie `ferramentas/mapas/NN.json` dizendo quais blocos formam cada matéria (veja os outros mapas).
4. Rode `... ferramentas\montar.py` e acrescente o ID do PDF no Drive em `config.json > pdfs`.

Se preferir, peça ao Claude para fazer os passos 2–4.

## Instagram, YouTube e Spotify

- **YouTube**: a capa mostra automaticamente a lista de envios do canal. Para fixar um vídeo, coloque o ID dele em `youtube.videos`.
- **Spotify**: player do Ágora FM (`spotify.show`).
- **Instagram**: o Instagram não permite mostrar o feed sem login de desenvolvedor. Para exibir posts, cole os links em `instagram.posts` (ex.: `"https://www.instagram.com/p/XXXX/"`).

## Ver no computador

```powershell
.venv\Scripts\python.exe -m http.server 8765
```

e abra `http://localhost:8765`. Abrir o `index.html` com dois cliques não funciona (o navegador bloqueia a leitura dos arquivos de conteúdo).

## Publicar no GitHub Pages (grátis)

1. Crie um repositório no GitHub (ex.: `agora-meduff`).
2. Envie esta pasta **sem** `_fontes/` e `.venv/` (já estão no `.gitignore`).
3. Em *Settings → Pages*, escolha a branch `main` e a pasta raiz. O site fica em `https://<usuario>.github.io/agora-meduff/`.
4. Para um domínio próprio, configure-o na mesma tela.

## Pendências

- Página "Nossa História": completar fundadores (1970) e a fase dos anos 1990 (marcados como `[completar]`).
- Conferir grafias: o expediente traz "Felipe Fonti", as matérias assinam "Felipe Forti" (usei Forti); "Ana Júllia/Júlia Araújo" (usei Júllia).
- Textos sem assinatura no PDF ficaram como "Redação Ágora" (Sífilis congênita, Para descontrair, Grandes Nomes, Dose de Curiosidade, Fala aluno da Karime).
