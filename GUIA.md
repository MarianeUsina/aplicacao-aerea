# Guia de configuração — Aplicação Aérea

O sistema tem três partes:

| Parte | Para quê | Onde |
|---|---|---|
| **Páginas** (`index.html`, `acompanhamento.html`, `plano-voo.html`, `registro-diario.html`) | O que as pessoas abrem no navegador | GitHub (hospedagem grátis pelo GitHub Pages) |
| **Login e banco de dados** | Contas, aprovação, dados compartilhados e histórico de alterações | Firebase (Google, plano grátis) |
| **Histórico do código** | Cada mudança nas páginas fica guardada | GitHub (commits) |

Tudo o que alguém altera no acompanhamento, no plano de voo ou no registro diário é salvo na nuvem com o nome de quem alterou.
A aba **Alterações** mostra esse histórico, e um administrador pode voltar a qualquer versão anterior.

---

## 1. Criar o projeto no Firebase (uma vez só, ~10 min)

1. Entre em <https://console.firebase.google.com> com uma conta Google da empresa e clique em **Criar um projeto**.
   Dê um nome (ex.: `aplicacao-aerea-usl`). O Google Analytics pode ficar desligado.
2. **Login por e-mail:** no menu da esquerda, abra **Criação › Authentication › Vamos começar**.
   Na aba **Método de login**, ative **E-mail/senha** e salve.
3. **Banco de dados:** abra **Criação › Firestore Database › Criar banco de dados**.
   - Local: `southamerica-east1 (São Paulo)`.
   - Comece no **modo de produção**.
4. **Regras de segurança:** dentro do Firestore, abra a aba **Regras**, apague o que estiver lá,
   cole o conteúdo inteiro do arquivo [`firestore.rules`](firestore.rules) e clique em **Publicar**.
5. **Configuração do app:** clique na engrenagem ⚙ › **Configurações do projeto** › em “Seus apps”, clique no ícone **`</>`** (Web).
   Dê um apelido (ex.: `site`), **não** marque o Firebase Hosting e clique em **Registrar app**.
   Vai aparecer um bloco `const firebaseConfig = { ... }`. Copie os valores para o bloco **CONFIGURAÇÃO DO FIREBASE**, perto do começo do
   [`index.html`](index.html), no lugar dos valores de exemplo.

## 2. Publicar no GitHub

1. Crie uma conta em <https://github.com> (se ainda não tiver) e crie um repositório **novo e vazio**,
   público, por exemplo `aplicacao-aerea`. Não marque “Add a README”.
2. Envie os arquivos desta pasta para o repositório (o Claude faz isso com o endereço do repositório):
   ```powershell
   git remote add origin https://github.com/SEU-USUARIO/aplicacao-aerea.git
   git push -u origin main
   ```
3. No GitHub, abra o repositório › **Settings › Pages**. Em *Build and deployment*, escolha
   **Deploy from a branch**, branch **main**, pasta **/ (root)** e salve.
   Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/aplicacao-aerea/`.
4. **Autorizar o endereço no Firebase:** em **Authentication › Configurações › Domínios autorizados**,
   clique em **Adicionar domínio** e coloque `SEU-USUARIO.github.io`.

## 3. Virar o primeiro administrador

1. Abra o site, clique em **Criar conta** e cadastre-se. Vai aparecer “Aguardando aprovação”.
2. No Firebase, abra **Firestore Database › Dados › usuarios** e clique no documento com o seu nome.
3. Mude o campo `status` para `aprovado` e o campo `admin` para `true` (tipo booleano). Salve.
4. A página do site abre sozinha. A partir daí, você aprova as outras pessoas pela aba **Usuários**,
   sem precisar voltar ao Firebase.

## 4. Trazer os dados que já existem

Os HTML antigos guardavam tudo só no navegador do computador onde foram usados.

1. Neste mesmo computador, abra o arquivo `exportar-dados-para-o-sistema.html`
   (fica na pasta `APLICAÇÃO AÉREA`, fora do repositório) **no mesmo navegador** em que você usava
   o plano de voo e o registro diário.
2. Confira o que ele encontrou e clique em **Baixar arquivo**.
3. No site, entre como administrador › aba **Usuários** › **Importar dados** › escolha o arquivo baixado.

As listas padrão de OS, fazendas e receita também vêm nesse arquivo. Elas ficam só no banco de dados,
protegidas pelo login, e não aparecem no código do GitHub.

## 5. Do acompanhamento ao plano de voo e ao registro

1. **Acompanhamento:** lance as OS de cada envio. Dá para carregar a planilha de acompanhamento (.xlsx),
   colar linhas do Excel, anexar os PDFs das OS ou digitar uma por uma. O PDF traz também a coordenada,
   que o plano de voo precisa. O aplicado de cada OS é calculado sozinho: o que já tinha sido aplicado
   antes do sistema mais o que foi lançado no Registro diário.
2. Marque as OS e clique em **Mandar para o Plano de voo** (entram com a área que falta) ou
   **Mandar para o Registro diário** (entram no cadastro de OS, com tratamento e produtos).
3. **Registro diário:** escolha a data no topo. Um dia já salvo abre para editar. Ao escolher a OS,
   a área já vem preenchida com o que falta.
4. **Plano de voo:** depois de lançar o dia, clique em **Tirar do plano o que já foi aplicado**.
   A OS concluída sai e a OS começada fica só com o que falta. Depois baixe a imagem nova.
5. **Tratamentos no plano:** cada receita (mesmos produtos e mesmas doses) é um tratamento e tem uma cor
   no mapa, na lista e na imagem. Os voos de tratamentos diferentes nunca se misturam: a sobra de uma carga
   só abre a próxima OS do mesmo tratamento. Se uma OS tiver um produto ou uma dose diferente, já é outro
   tratamento. A receita vem do Acompanhamento (ou do PDF da OS, se ela não estiver lá).

## 6. Dia a dia

- **Novas pessoas:** criam a conta no site; você recebe um aviso e aprova em **Usuários**.
- **Tirar acesso:** em **Usuários**, clique em **Bloquear**. O acesso sai na hora.
- **Errou algo?** Em **Alterações**, ache a versão boa e clique em **Voltar a esta versão**.
- **Duas pessoas ao mesmo tempo:** no registro diário, dias diferentes salvos ao mesmo tempo são juntados
  automaticamente. No plano de voo vale a última gravação; quem estiver com a tela aberta recebe um aviso
  “Fulano alterou o Plano de voo — Atualizar”.
- **Sem internet:** o que for alterado fica guardado no aparelho e sobe quando a conexão voltar.
  O indicador no topo mostra “Salvo às …” ou “aguardando conexão”.
- **Cópia de segurança:** em **Alterações › Baixar cópia de tudo (.json)**.

## 7. Mudanças no código

Ao alterar alguma página, grave a mudança no GitHub:

```powershell
git add -A
git commit -m "Descreva a mudança"
git push
```

O site atualiza sozinho em 1–2 minutos. Todo o histórico fica no GitHub, em **Commits**.

> Esta pasta fica num drive de rede. Se o git reclamar de *dubious ownership*, ele mostra na própria
> mensagem um comando `git config --global --add safe.directory ...` para liberar esta pasta. Rode esse comando uma vez.
