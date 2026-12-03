# Laminil · Plano de Corte e Entregas

Casca instalável (GitHub Pages) do app de controle de plano de corte e entregas da LAMINIL.

- O app roda no Google Apps Script, ligado à planilha "PLANO DE CORTE E ENTREGAS - BASE".
- Esta página só abre o app em tela cheia e permite instalar no celular ("Adicionar à tela inicial").
- A pasta `apps-script/` guarda uma cópia do código do Apps Script (Code.gs, Index.html, appsscript.json).
  Ao mudar o código no editor do Apps Script, publique em Implantar > Gerenciar implantações > editar > Nova versão
  (assim o link continua o mesmo) e atualize a cópia aqui.

Atenção: o Apps Script apaga o que vem depois de `//` nos scripts da página. Em Index.html, escreva endereços como
`'https:\/\/...'` dentro do `<script>`.
