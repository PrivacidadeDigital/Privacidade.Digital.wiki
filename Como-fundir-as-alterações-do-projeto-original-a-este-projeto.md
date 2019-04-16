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
7. Agora, você pode ir pra _branch_ `privacytools.io` e fundir as modificações de `upstream/master` com ela, por exemplo. No fim das contas, `privacytools.io` estará atualizado com a _branch master_ do repositório original e então você poderá usá-lo para fundir a `master` do projeto Português com as modificações em Inglês. Alternativamente, você pode fazer esse _merge_ direto com `upstream/master`. Por exemplo:
    ```
    git checkout privacytools.io (comando pra ir pra _branch_)
    git merge upstream/master (comando pra atualizar esta _branch_ com as últimas modificações em inglês)
    git checkout master (ir pra _branch_ com as traduções principais em Português)
    git merge privacytools.io  (isso tentará fundir as últimas modificações do projeto original; muito provavelmente vários conflitos serão gerados e terão que ser consertados manualmente)
    ```