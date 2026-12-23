# DIST. ROLE

App de consulta de preços da Role Distribuidora e Conveniência.

## O que o app faz
- Cadastro de produtos com preço unitário e preço por caixa
- Abas por categoria (Cervejas, Gin, Whisky, etc.)
- Busca rápida por nome
- Catálogo compartilhado em tempo real entre os dois celulares (via Firebase)

## Configuração necessária (antes de publicar)
Este app usa o **Firebase Firestore** como banco de dados compartilhado. Antes de publicar,
é preciso colar a configuração do seu projeto Firebase no arquivo `index.html`.

1. Acesse https://console.firebase.google.com e crie um projeto
2. Vá em **Firestore Database → Criar banco de dados → modo de teste**
3. Vá em **Configurações do projeto → Seus apps → Adicionar app Web (`</>`)**
4. Copie o bloco `firebaseConfig` gerado
5. Abra o `index.html`, procure por:
   ```js
   const firebaseConfig = {
     apiKey: "COLE_AQUI",
     ...
   };
   ```
   e substitua pelos valores copiados

## Publicando com GitHub + Vercel

1. Crie um repositório novo no GitHub (ex: `dist-role`)
2. Suba estes arquivos para o repositório: `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png` e `README.md`
3. Acesse https://vercel.com, faça login com sua conta GitHub
4. Clique em **Add New → Project**, selecione o repositório `dist-role`
5. Deixe as configurações padrão (é um site estático, sem build necessário) e clique em **Deploy**
6. O Vercel vai gerar um link público, algo como `dist-role.vercel.app`

## Atualizando o app no futuro
Sempre que quiser mudar algo (nova cor, novo campo, etc.):
1. Suba os arquivos alterados no GitHub (substituindo os antigos, ou via commit) — normalmente só o `index.html` muda
2. O Vercel detecta o novo commit e republica automaticamente — nenhum passo extra necessário

## Acesso administrador (novo)
Agora o app funciona em dois modos:
- **Modo público (padrão):** qualquer pessoa que abrir o link só consulta e busca produtos — sem botão de adicionar, editar ou excluir. Ideal para compartilhar com clientes.
- **Modo administrador:** toque no ícone de cadeado 🔒 no canto do cabeçalho. Na primeira vez, o app pede para **criar uma senha de administrador** (mínimo 4 caracteres) — essa senha fica salva de forma protegida (hash) no Firebase. Da segunda vez em diante, é só digitar a senha para entrar.

Enquanto estiver no modo administrador (badge amarelo "ADMIN" visível), aparecem os botões de adicionar produto, editar, excluir e gerenciar abas. Para trocar a senha, abra **Gerenciar abas** e use o campo "Senha de administrador" no final. Para sair do modo admin, toque no badge "ADMIN" novamente.

O login fica salvo no navegador do celular (não precisa digitar a senha toda vez no mesmo aparelho), mas pode ser desfeito a qualquer momento tocando em "Sair".

## Fotos dos produtos: upload direto (sem Firebase Storage)
Antes, a foto era um link colado manualmente. Agora dá pra **enviar a foto direto do celular** (galeria ou câmera).

Isso foi feito **sem usar o Firebase Storage de propósito**: desde fevereiro de 2026, o Firebase passou a exigir que o projeto esteja no plano pago (Blaze, com cartão de crédito cadastrado) para usar o Storage — mesmo que o uso real fique dentro da cota gratuita. Pra evitar que vocês precisem cadastrar cartão só pra isso, a foto é comprimida no próprio celular (reduzida de tamanho e qualidade) e salva diretamente no Firestore, que continua 100% gratuito no plano Spark.

Por causa disso, cada produto agora é salvo como um **documento individual** no Firestore (antes, o catálogo inteiro ficava em um único documento). Isso é mais robusto e evita o limite de 1MB por documento quando várias fotos se acumulam.

**Atenção:** se vocês já tinham cadastrado produtos de teste antes desta atualização, eles ficaram no formato antigo e não vão aparecer automaticamente após subir esta versão. Se isso acontecer, é só recadastrar — ou usar a importação em massa (mais rápido para vários produtos de uma vez).

## Novidades desta versão

**Para os clientes (modo público)**
- Foto do produto (upload direto do celular, sem precisar de link)
- Selo "OFERTA" com preço promocional (de/por) quando configurado
- Botão do WhatsApp em cada produto — o cliente já manda uma mensagem pronta perguntando sobre aquele item
- Botão flutuante "Falar com a Role" no WhatsApp, sempre visível
- Link para o Instagram (@role_distribuidora) no cabeçalho
- App instalável na tela inicial do celular (ícone próprio, abre em tela cheia)
- Aviso de "sem internet" quando a conexão cair, e o catálogo abre offline (última versão salva) graças ao cache persistente do Firestore e ao Service Worker (`sw.js`)
- Foto dos produtos carregada só quando aparece na tela (mais leve no celular)
- Zoom liberado (pinça com dois dedos) e botão de compartilhar o catálogo
- Busca sempre à mão numa barra inferior no celular
- Botão 🌙/☀️ no cabeçalho para alternar o modo escuro (começa seguindo o aparelho e lembra a escolha)
- No computador, os produtos aparecem em grade de várias colunas

**Novidades para administradores (extra)**
- Marcar produto como **esgotado** (o selo "ESGOTADO" aparece no catálogo e o item vai para o fim da lista)
- Lista do catálogo ordenada pelos produtos **mais recentes** primeiro
- Atalhos de teclado no computador: `/` foca a busca, `Esc` fecha as janelas

**Para os administradores**
- Importação de produtos em massa (colar uma lista e cadastrar tudo de uma vez)
- Reajuste de preços em lote por aba (ex: +5% em toda a aba Cervejas)
- Histórico de alterações (quem cadastrou, editou, excluiu ou reajustou o quê e quando) — fica na subcoleção `role-catalog/config/history`, mantendo as 100 últimas entradas
- Abas privadas: uma aba marcada como privada (🔒 em "Gerenciar abas") só aparece no modo administrador
- Sessão de administrador expira automaticamente após 7 dias por segurança

### Formato para importação em massa
Uma linha por produto, campos separados por `;`:
```
Nome;PreçoUnitário;PreçoCaixa;Aba
Skol lata 350ml;5.00;58.00;Cervejas
Gin Rocks;35.00;;Gin
```
- Preço da caixa é opcional (pode deixar vazio)
- Se a aba não existir ainda, ela é criada automaticamente

## Segurança do Firestore

O modo de teste do Firestore libera leitura/escrita por 30 dias. Depois disso, ajuste as regras
em **Firestore Database → Regras** para algo como:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /role-catalog/{doc} {
      allow read, write: if true;
    }
    match /role-catalog-items/{doc} {
      allow read, write: if true;
    }
  }
}
```
Isso mantém o catálogo aberto apenas para quem tiver o link do app — suficiente para um uso interno
de dois usuários, mas não indicado se o link for compartilhado publicamente.
