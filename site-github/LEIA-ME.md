# Falares Caiçaras: como colocar no ar

## O que já está pronto no Firebase (projeto "Espaco Caicara")
- **Banco de dados:** criei o **Cloud Firestore** no local São Paulo, em modo de produção. O Realtime Database do "Escolha sua palavra" continua como estava, sem nenhuma alteração.
- **Login:**
  - O provedor **E-mail/senha** já estava ativado.
  - Ativei o provedor **Anônimo**, com limpeza automática depois de 30 dias. É ele que permite à comunidade contribuir sem senha. Mesmo assim, nada é anônimo: o app e as regras exigem nome, comunidade e cidade, a pergunta "se identifica como caiçara?" e a autorização de publicação.
- **Professor:** só **douglass@prof.educacao.sp.gov.br** aprova, edita e exclui. Essa trava está nas regras do Firestore e no `index.html`.
- **Regras do Firestore:** já estão publicadas.
- **Configuração:** a do Firebase já está dentro do `index.html`.

## Publicar no GitHub Pages
1. Crie um repositório novo, por exemplo `falares-caicaras`.
2. Clique em **Add file → Upload files** e arraste **todo o conteúdo da pasta**: `index.html`, `verbetes.json`, `manifest.webmanifest`, `sw.js` e as pastas `fotos/` e `icones/`. Depois clique em **Commit changes**.
3. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`, e salve.
4. Em 1 ou 2 minutos o app fica em `https://SEU-USUARIO.github.io/falares-caicaras/`.

Depois de publicar, me mande o endereço. Eu ajusto a imagem de prévia do WhatsApp (`og:image`), gero os QR codes e encaixo o QR no PDF das evidências.

## Endereços úteis
- **Para a comunidade gravar e contribuir:** `…/falares-caicaras/#contribuir`. Vale fazer um QR code desse link e espalhar pelo evento.
- **Para você aprovar:** `…/falares-caicaras/#professor`.
- **Para cada palavra:** `…/falares-caicaras/#rengo`, `…/#manjuba` etc. É o link que o botão "Compartilhar" envia e o que pode ir no QR code de cada violinha.

## No dia do Espaço Caiçara
- **Antes do evento,** abra o app uma vez em cada celular que vai ser usado. Pelo menu do navegador, escolha **"Adicionar à tela inicial"** para ele virar um ícone de app.
- **Celular compartilhado:** o celular lembra os últimos dados preenchidos para agilizar. Quando for outra pessoa, toque em **"Outra pessoa vai gravar"** e os campos de nome e da pergunta sobre ser caiçara ficam em branco. Quando o aluno pesquisador grava moradores, esses campos se limpam sozinhos depois de cada envio. O nome do aluno e a turma continuam guardados.
- **Sinal fraco:** o envio fica na fila do celular e é concluído quando a conexão voltar, desde que o app continue aberto ou seja aberto de novo.
- **Duração:** cada gravação tem até 1 minuto. Funciona melhor uma frase curta com a palavra.
- **Fila de aprovação:** você ouve cada voz e vê nome, comunidade, se a pessoa se identifica como caiçara e quem gravou. Para cada envio dá para aprovar, corrigir e aprovar (palavras novas) ou recusar.
- **Aba Publicados:** permite excluir a qualquer momento uma voz ou palavra já aprovada.
- **Categoria:** tudo o que for aprovado, venha de aluno ou da comunidade, entra como **Pesquisa dos alunos**.
