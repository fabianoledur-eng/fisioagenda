# FisioAgenda

Agenda e gestão para fisioterapeutas: agenda semanal, lista de espera, compromissos, financeiro, lembretes por WhatsApp, resultados dos pacientes e laudo fisioterapêutico para imprimir.

**Acesse:** https://fabianoledur-eng.github.io/fisioagenda/

Funciona no notebook e no celular, com login por e-mail e senha. Os dados ficam salvos na nuvem (Supabase) e são os mesmos em todos os aparelhos.

## Como liberar um cliente (só o administrador)

1. Entre no app com o e-mail de administrador.
2. Vá em **Configurações › Acesso dos clientes**, digite o nome e o e-mail do cliente e clique em **Liberar acesso**.
3. O app gera um **código de liberação** só daquele cliente (ex.: `K7P2-9XMA`) e uma mensagem pronta. Toque em **Enviar pelo WhatsApp**.
4. O cliente abre o link, toca em **Primeiro acesso**, digita o e-mail, o código e cria a senha. Pronto, já entra.

- Cada código funciona **uma única vez** e só para aquele e-mail. Depois de 8 tentativas erradas, o código é bloqueado.
- **Esqueceu a senha?** O cliente pede pelo WhatsApp; você clica em **Novo código** na lista, envia, e ele usa em **Esqueci a senha**.
- Para tirar o acesso de alguém, clique em **Remover**.
- Não depende de e-mail: nada é enviado pelo Supabase.

Cada cliente vê só os próprios dados. A tela **Configurações** aparece só para o administrador.

## Instalar no celular

- **iPhone:** abra o link no Safari › botão Compartilhar › **Adicionar à Tela de Início**.
- **Android:** abra o link no Chrome › menu ⋮ › **Instalar app** (ou "Adicionar à tela inicial").

## Suporte

Fabiano Souza · WhatsApp (35) 97400-9617 · fabianoledur@gmail.com

## Parte técnica

- Página única: `index.html` (HTML, CSS e JavaScript puros), publicada pelo GitHub Pages.
- Login e banco: Supabase (`fisio_acesso` = clientes liberados, códigos guardados só como resumo SHA-256; `fisio_dados` = dados de cada usuário), protegidos por regras de segurança (RLS): cada usuário só lê e grava o próprio registro, e só se tiver usado um código válido.
- Função `fisio-acesso` (Edge Function): confere o código e cria a conta (já confirmada) ou troca a senha.
- A chave do Supabase no código é a chave pública (publishable). Ela é feita para ficar no navegador; quem protege os dados são as regras de segurança do banco.
- Ícones e `manifest.webmanifest` permitem instalar como app no celular.

Desenvolvido por Fabiano Souza.
