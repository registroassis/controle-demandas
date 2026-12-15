# Controle de Demandas — Registro de Assis

Sistema de distribuição e acompanhamento de demandas da equipe, **sem tela de login**. Ao abrir o site, a pessoa escolhe o próprio nome uma vez e o computador guarda a escolha. Para trocar, basta clicar no nome no canto inferior esquerdo.

O sistema completo é o arquivo `index.html`. Ele funciona de duas formas:

- **Modo demonstração**: é como ele vem. Os dados ficam guardados só no navegador em que você abriu.
- **Modo real (Firebase)**: os dados ficam na nuvem, compartilhados por toda a equipe e atualizados em tempo real. É a mesma estrutura dos sites de Caixas e da lista da festa.

## Passo a passo para colocar no ar

### 1. Criar o projeto no Firebase
1. Acesse console.firebase.google.com e clique em **Adicionar projeto**. Sugestão de nome: `demandas-registro-assis`.
2. Em **Build > Authentication > Primeiros passos > Método de login**, ative o provedor **Anônimo**. Ninguém digita senha: ele só serve para as regras liberarem o acesso apenas pelo site.
3. Em **Build > Firestore Database > Criar banco de dados**, escolha o modo de produção e a região `southamerica-east1 (São Paulo)`.
4. Na aba **Regras** do Firestore, apague o que estiver lá, cole todo o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.
5. Em **Configurações do projeto** (ícone de engrenagem) > **Seus apps**, clique no ícone **</>** (Web). Registre o app com o apelido "Demandas - RI Assis" e copie o bloco `firebaseConfig`.

### 2. Colar a configuração no sistema
Abra o `index.html` num editor de texto (Bloco de Notas, por exemplo) e procure esta linha:

```js
const FIREBASE_CONFIG = null;
```

Troque essa linha pelo bloco copiado do Firebase, por exemplo:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "demandas-registro-assis.firebaseapp.com",
  projectId: "demandas-registro-assis",
  storageBucket: "demandas-registro-assis.appspot.com",
  messagingSenderId: "...",
  appId: "..."
};
```

### 3. Publicar no GitHub Pages
1. Na conta do GitHub do cartório, crie um repositório novo (sugestão: `controle-demandas`).
2. Envie o `index.html` (em **Adicionar arquivo > Carregar arquivos**).
3. Em **Configurações > Pages**, escolha a branch `main` e a pasta `/ (root)`, e clique em Salvar.
4. Em 1 a 2 minutos o endereço fica disponível, no formato `https://SEU-USUARIO.github.io/controle-demandas/`.
5. Volte ao Firebase em **Authentication > Configurações > Domínios autorizados** e adicione `SEU-USUARIO.github.io`.

### 4. Primeiro acesso
1. Abra o endereço do site. Ele vai direto para **Colaboradores**. Clique em **Cadastrar a equipe inicial** e os seis nomes (João Vitor, Ana Luiza, Beatriz, Gilberto, João Pedro e Viviane) são cadastrados de uma vez.
2. Escolha o seu nome na janela "Quem está usando?".
3. Passe o endereço para a equipe. Cada pessoa escolhe o próprio nome no primeiro acesso.

## Como funciona

| Item | Como foi feito |
|---|---|
| Cadastro da demanda | Só dois campos são obrigatórios: **quem criou a tarefa** e **para quem é** (pode marcar mais de uma pessoa). Nome, descrição, categoria (Cartório ou Vinicius), urgência, início, prazo e observações são opcionais. O botão VER TAREFAS fica embaixo do formulário. |
| Distribuição | Em **Distribuir demandas**, arraste o cartão da fila "A distribuir" até o colaborador. Na aba **Responsável** do quadro, arraste de uma coluna para outra para passar a demanda. Para colocar mais pessoas, use "Incluir também…" no cartão ou o botão **Responsáveis** nos detalhes. |
| Quadro | Abas A distribuir, Status, Prioridade, Categorias, Calendário, Responsável e Lista, no estilo do Notion. O filtro "Só as minhas" mostra apenas as demandas da pessoa escolhida. |
| Atraso | É calculado automaticamente pelo prazo (demandas sem prazo nunca ficam atrasadas). A demanda atrasada continua mostrando se estava "Não iniciada" ou "Em andamento". |
| Alertas | Avisos de nova demanda, transferência, 24 horas antes, 2 horas antes e prazo vencido. Quando há mais de um responsável, cada um recebe o seu aviso. O sino mostra só os avisos da pessoa escolhida. Em **Acompanhamento** aparecem todos. |
| Histórico | Cada demanda tem uma linha do tempo que não pode ser alterada nem apagada (as regras do servidor impedem). |

### Sem login, todo mundo pode tudo
Como não há senha, qualquer pessoa com o endereço do site consegue ver e mexer em todas as demandas. O nome escolhido serve para identificar quem fez cada ação no histórico e para mostrar os avisos certos, mas não impede que alguém escolha o nome de outra pessoa. Por isso, não divulgue o endereço fora da equipe.

### Observação sobre os alertas automáticos
O sistema confere os prazos a cada 30 segundos enquanto alguém está com ele aberto, em qualquer computador. Se ninguém estiver com o sistema aberto, o aviso é gerado assim que alguém abrir. Os avisos aparecem no sino. Quem clicar em **Avisos > Ativar avisos do navegador** também recebe o pop-up do Windows, mesmo com o sistema em outra aba.
