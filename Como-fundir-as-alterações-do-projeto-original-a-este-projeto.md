Alterações importantes podem rolar no projeto original, como a inclusão de novos guias, provedores, serviços, imagens, etc. Os mantenedores da tradução em Português são responsáveis por fundir o código fonte em Inglês a este repositório e fazer as devidas modificações para que tudo permaneça atualizado e traduzido. Todas as etapas descritas abaixo foram testadas no _Linux_.

1. Clone o projeto Português:
    ```
    git clone https://github.com/PrivacidadeDigital/privacidade.digital.git
    ```
2. Construe o projeto conforme instruído em [README.md](https://github.com/PrivacidadeDigital/privacidade.digital/blob/master/README.md). No fim desta etapa você terá todas as _branches_ do projeto Português clonadas em seu repositório local.
3. Verifique os servidores remotos atrelados ao seu repositório com `git remote -v`. O resultado deverá ser algo assim:
    ```
    origin  git@github.com:PrivacidadeDigital/privacidade.digital.git (fetch)
    origin  git@github.com:PrivacidadeDigital/privacidade.digital.git (push)
    ```
4. Agora, adicione o repositório remoto do projeto original como _upstream_:
    ```
    git remote add upstream https://github.com/privacytoolsIO/privacytools.io.git
    ```
5. O resultado de `git remote -v` agora deverá ser:
    ```
    origin  git@github.com:PrivacidadeDigital/privacidade.digital.git (fetch)
    origin  git@github.com:PrivacidadeDigital/privacidade.digital.git (push)
    upstream        https://github.com/privacytoolsIO/privacytools.io.git (fetch)
    upstream        https://github.com/privacytoolsIO/privacytools.io.git (push)
    ```
6. Você poderá então utilizar o comando `git fetch upstream` e todas as _branches_ do repositório do projeto em Inglês irão ser clonadas pro seu repositório inicial. Confira o resultado de exemplo:
    ```
    remote: Enumerating objects: 25, done.
    remote: Counting objects: 100% (24/24), done.
    remote: Compressing objects: 100% (6/6), done.
    remote: Total 11 (delta 9), reused 6 (delta 5), pack-reused 0
    Unpacking objects: 100% (11/11), done.
    From https://github.com/privacytoolsIO/privacytools.io
     * [new branch]      footer     -> upstream/footer
     * [new branch]      master     -> upstream/master
     * [new branch]      orbot      -> upstream/orbot
     * [new branch]      startpage  -> upstream/startpage
    ```
7. Ir pra _branch_ utilitária para fundir modificações de projeto em Inglês:
    ```
    git checkout privacytools.io (comando pra ir pra _branch_)
    ```
8. Fundir as modificações do projeto em Inglês com o repositório privacytools.io (se tudo estiver normal, isso nunca gerará conflitos):
    ```
    git merge upstream/master
    ```
9. Aplicar as modificações que foram feitas do repositório em Inglês para as nossas modificações:
    ```
    git checkout master
    git merge privacytools.io
    ```
10. Esse último comando provavelmente gerará conflitos que deverão ser resolvidos manualmente. Esses conflitos provavelmente conterão mais textos em Inglês que precisão ser traduzidos e atualizados no projeto em Português. Também é possível que partes do código específico ao servidor do site https://privacytools.io/ sejam conflituosos com nosso código, e neste caso também precisaremos resolver o conflito.