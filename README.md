# lunyx-auth

Página estática para onde levam os links dos e-mails de conta do Lunyx: confirmação de
cadastro, troca de e-mail e troca de senha. Está publicada pelo GitHub Pages em
https://ronaldpaiva-dev.github.io/lunyx-auth/ e configurada como Site URL no Supabase.

A página lê o fragmento que o Supabase Auth coloca no endereço (`type`, `error`,
`access_token`) e mostra uma de três telas:

- conta confirmada ou e-mail trocado;
- troca de senha: um botão copia o link para o usuário colar no app, que termina a troca;
- link expirado ou já usado.

Depois de ler o fragmento, a página o apaga da barra de endereço com `history.replaceState`,
para o token não ficar no histórico. Não carrega nenhum script externo e manda
`no-referrer`, então o token não sai da página por outro caminho.

`404.html` é uma cópia de `index.html`, para qualquer caminho do site cair na mesma página. 
