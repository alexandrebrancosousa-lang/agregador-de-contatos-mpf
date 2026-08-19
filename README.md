# Agregador de Contatos MPF

Página estática (HTML/CSS/JS, sem dependências) que filtra os contatos das assessorias de comunicação
do MPF: PGR, as 27 Procuradorias da República e as 6 Procuradorias Regionais da República.

## Uso

Abra `index.html` no navegador ou publique o arquivo em qualquer servidor estático / gerenciador de conteúdo.

Na busca é possível digitar:

- UF ou nome do estado: `SP`, `sao paulo`, `São Paulo`
- unidade: `PR/SP`, `PRR3`, `3ª região`, `PGR`
- telefone em qualquer formatação: `11 3269-5469`, `1132695469`, `3269`
- e-mail ou parte dele: `prsp-ascom@mpf.mp.br`, `ascom`

A busca ignora acentos e caixa, prioriza correspondências exatas (UF, telefone, e-mail) e lista todas
as unidades correspondentes, cada uma com seu cabeçalho.

## Manutenção dos dados

Os contatos ficam no array `bancoDadosAscom`, no `<script>` de `index.html`. Cada item tem:

- `uf`: sigla usada como identificador
- `nome`: título exibido quando há mais de um resultado
- `chavesBusca`: termos que levam à unidade (UF, nome do estado com e sem acento, sigla da unidade, telefones, e-mail)
- `dados`: linhas exibidas na tabela (`canal` + `valorHtml`)
