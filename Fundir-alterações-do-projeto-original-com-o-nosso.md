Alterações importantes podem rolar no projeto original, como a inclusão de novos guias, provedores, serviços, imagens, etc. Os mantenedores da tradução em Português são responsáveis por fundir o código fonte em Inglês a este repositório e fazer as devidas modificações para que tudo permaneça atualizado e traduzido. Todas as etapas descritas abaixo foram testadas no _Linux_. No futuro, talvez seja necessário separar esta página em várias versões de acordo com diferentes SO.

1. Clone o projeto Português:
    ```
    git clone git@github.com:PrivacidadeDigital/privacidade.digital.git
    ```
2. Construe o projeto conforme instruído em [README.md](https://github.com/PrivacidadeDigital/privacidade.digital/blob/master/README.md). No fim desta etapa você terá todas as _branches_ do projeto Português clonadas em seu repositório local e, dependendo do sucesso ao construí-lo, um projeto com um site funcional.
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
6. Você poderá então utilizar o comando `git fetch upstream` e todas as _branches_ do repositório Inglês irão ser clonadas pro seu repositório local. Confira o resultado de exemplo:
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
7. Agora você pode ir pra _branch_ utilitária para fundir modificações do projeto Inglês (ou pular pra etapa 9, substituindo o segundo comando por `git merge upstream/master`, mas isso não é tão seguro):
    ```
    git checkout privacytools.io
    ```
8. Agora você pode fundir as modificações do projeto Inglês com o repositório privacytools.io (se tudo estiver normal, isso nunca gerará conflitos, mas é importante averiguar):
    ```
    git merge upstream/master
    ```
9. Aplique as modificações que foram feitas do repositório Inglês para nosso repositório Português:
    ```
    git checkout master
    git merge privacytools.io
    ```
10. O comando anterior provavelmente gerará conflitos que deverão ser resolvidos manualmente. Esses conflitos provavelmente conterão mais textos em Inglês que precisão ser traduzidos e atualizados pro projeto Português. Também é possível que partes do código específico ao servidor do site https://privacytools.io/ sejam conflituosos com nosso código, por estarem em outro servidor e noutro domínio, e neste caso também precisaremos resolver o conflito.