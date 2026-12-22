# Painel de mensagens

Página para enviar mensagens de WhatsApp a uma lista de contatos, uma conversa por vez, com o texto já pronto.

## O que faz

- Lê planilhas `.xlsx` e `.csv`, ou uma lista colada
- Permite desmarcar quem não vai receber
- Troca `{nome}` pelo primeiro nome e `{nome completo}` pelo nome inteiro
- Aponta números inválidos e repetidos
- Guarda o andamento no navegador

O envio não é automático: a página abre a conversa e a pessoa aperta enviar. Fotos são copiadas e coladas em cada conversa. Vídeos são anexados no próprio WhatsApp.

## Como publicar no GitHub Pages

1. Envie o `index.html` para a raiz do repositório.
2. Abra **Settings > Pages**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`, e salve.

## Privacidade

A planilha é lida no próprio navegador e não é enviada a nenhum servidor desta página. Ao abrir uma conversa, o número e o texto vão para o WhatsApp.

**Nunca envie a planilha de contatos para o repositório.**
