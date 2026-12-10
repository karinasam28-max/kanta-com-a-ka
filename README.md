# Kanta com a Ka

App de karaokê para festas em um único arquivo (`index.html`), com três telas:

- `#convidado` (padrão): o convidado entra com nome, cor, papel e selfie, escolhe músicas, entra na fila, vota e reage.
- `#tv`: palco com o vídeo do YouTube, "Prepare-se!", votação, resultado e ranking. Abra com a conta de host.
- `#host`: painel para controlar a fila, o evento, o catálogo, as playlists, os cantores e exportar o CSV.

Site: https://karinasam28-max.github.io/kanta-com-a-ka/

## Configurar o Firebase (convidados sem login)

1. Em https://console.firebase.google.com crie um projeto e adicione um **app Web**.
2. Copie `apiKey`, `authDomain`, `projectId` e `appId` para `const FIREBASE` no topo do script em `index.html` (essa config não é secreta).
3. Em **Authentication > Sign-in method**, ative **Anônimo** e **E-mail/senha**. Em **Users**, crie o seu usuário de host.
4. Em **Authentication > Settings > Authorized domains**, adicione `karinasam28-max.github.io`.
5. Em **Firestore Database**, crie o banco e cole as regras de `firestore.rules`, trocando `SEU_EMAIL_DE_HOST@exemplo.com` pelo e-mail do host.
6. Para começar uma festa nova com tudo zerado, troque `FESTA_ID` no topo do script.

Sem Firebase configurado, o app funciona em modo local (só sincroniza abas do mesmo navegador), bom para testar.

## No dia da festa

1. Abra `#host`, entre como host, carregue o catálogo de exemplo e cole os links dos vídeos de karaokê na aba Músicas.
2. Em Evento, cole o link do site para o QR code funcionar.
3. Abra `#tv` na TV, entre como host e toque em "Ativar som e tela cheia".

Regras do projeto: nenhuma letra de música no código (a letra vem do vídeo de karaokê), vídeos só pelo player oficial do YouTube, sem fotos ou marcas reais de artistas.
