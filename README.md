# FisioAgenda

Agenda e gestão para fisioterapeutas: agenda semanal, lista de espera, compromissos, financeiro, lembretes por WhatsApp, resultados dos pacientes e laudo fisioterapêutico para imprimir.

**Acesse:** https://fabianoledur-eng.github.io/fisioagenda/

Funciona no notebook e no celular, com login por e-mail e senha. Os dados ficam salvos na nuvem (Supabase) e são os mesmos em todos os aparelhos.

## Como liberar um cliente (só o administrador)

1. Entre no app com o e-mail de administrador.
2. Vá em **Configurações › Acesso dos clientes**, digite o nome e o e-mail do cliente e clique em **Liberar acesso**.
3. Mande o link do app para o cliente e peça para ele tocar em **Primeiro acesso** e criar a senha.
4. Se o Supabase pedir confirmação de e-mail, o cliente recebe um link, toca nele e depois entra com a senha.

Cada cliente vê só os próprios dados. A tela **Configurações** aparece só para o administrador.

## Instalar no celular

- **iPhone:** abra o link no Safari › botão Compartilhar › **Adicionar à Tela de Início**.
- **Android:** abra o link no Chrome › menu ⋮ › **Instalar app** (ou "Adicionar à tela inicial").

## Suporte

Fabiano Souza · WhatsApp (35) 97400-9617 · fabianoledur@gmail.com

## Parte técnica

- Página única: `index.html` (HTML, CSS e JavaScript puros), publicada pelo GitHub Pages.
- Login e banco: Supabase (`fisio_acesso` = e-mails liberados e administrador; `fisio_dados` = dados de cada usuário), protegidos por regras de segurança (RLS): cada usuário só lê e grava o próprio registro, e só se o e-mail estiver liberado.
- A chave do Supabase no código é a chave pública (publishable). Ela é feita para ficar no navegador; quem protege os dados são as regras de segurança do banco.
- Ícones e `manifest.webmanifest` permitem instalar como app no celular.

Desenvolvido por Fabiano Souza.
