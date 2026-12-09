# Jenius Imagens

Logos e imagens **públicas** usadas nos aplicativos Jenius (Appsmith, relatórios, e-mails).
Cada arquivo fica acessível por uma URL fixa, sem login.

> ⚠️ Repositório **público**: só imagens que podem ser vistas por qualquer pessoa.
> Nunca colocar fotos de acolhidos, documentos, dados pessoais ou qualquer arquivo interno.

## Estrutura

```
acolhe/          marca Jenius Acolhe v1.0 (LEIA-ME.txt tem as cores)
  logos/         horizontal | horizontal-linha | vertical (claro, escuro, mono-branco, mono-preto)
  02_Simbolo/    símbolo isolado
  03_Icones_App/ favicon, PWA, iOS, Android
  04_Fontes/     Space Grotesk, IBM Plex Sans (SIL OFL)
  05_Guia/       guia de uso da marca
cs/              identidade visual da CS Tecnologia (logos, símbolo, selo, fontes, papelaria, manual)
erp/             marca Jenius ERP v2.0 "Árvore modular" (LEIA-ME.txt tem as cores)
  logos/         horizontal (com slogan) | horizontal-sem-slogan | vertical (claro, escuro, mono-branco, mono-preto)
  02_Simbolo/    símbolo isolado
  03_Icones_App/ favicon, PWA, iOS, Android
  04_Fontes/     Space Grotesk, IBM Plex Sans (SIL OFL)
  05_Guia/       guia de uso da marca
comum/icones/    ícones e imagens usados por mais de um app
```

Nomes de arquivo em minúsculas, sem acento e sem espaço (`logo-acolhe-branco.svg`).
Preferir SVG; PNG/WebP quando for foto ou imagem com muitos detalhes.

## Como usar nos apps

URL fixa por versão (recomendada; cache de CDN, não muda depois de publicada):

```
https://cdn.jsdelivr.net/gh/cs-tecnologia/jenius-imagens@<tag>/acolhe/logos/<arquivo>
```

URL da versão mais recente (muda quando o arquivo é substituído; o CDN pode levar até 12 h para atualizar):

```
https://cdn.jsdelivr.net/gh/cs-tecnologia/jenius-imagens@main/acolhe/logos/<arquivo>
https://raw.githubusercontent.com/cs-tecnologia/jenius-imagens/main/acolhe/logos/<arquivo>
```

Para trocar um logo sem quebrar quem já usa: commitar o arquivo novo, criar a tag (`v1.1.0`) e atualizar a URL no app.

> O PRD do Acolhe roda na intranet do cliente: confirmar que as máquinas acessam `cdn.jsdelivr.net`.
> Se não acessarem, a imagem precisa ir embutida no app (SVG/base64), como os ícones do menu.
