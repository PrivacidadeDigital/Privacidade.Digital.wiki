## Requisitos Mínimos

* Ambiente de desenvolvimento funcional.
* vscode ou vscodium com a extensão GitLens.
* Direitos de escrita no repositório (write access). Isso significa que somente membros do [time de colaboradores frequentes](https://github.com/orgs/PrivacidadeDigital/people) poderão completar este guia.

## Procedimento

1. Abra o terminal no diretório onde o repositório do site foi clonado. 
2. Vá para a branch `master` com o seguinte comando: 
    ```
    git checkout master
    ```
3. Certifique-se de que a branch `master` esteja atualizada com o seguinte comando: 
    ```
    git pull origin master
    ```
4. Adicione o repositório remoto do PrivacyTools ao seu repositório local com o seguinte comando:
    ```
    git remote add upstream https://github.com/privacytoolsIO/privacytools.io.git
    ```
5. Traga as branches do repositório PrivacyTools para sua máquina local com o seguinte comando: 
    ```
    git fetch upstream
    ```
6. Certifique-se de que a branch `conflitos-pendentes` esteja atualizada com o seguinte comando: 
    ```
    git pull origin conflitos-pendentes
    ```
7. Vá para a branch `conflitos-pendentes` com o seguinte comadno: 
    ```
    git checkout conflitos-pendentes
    ```
8. Faça o merge com a branch master do projeto PrivacyTools com o seguinte comando: 
    ```
    git merge upstream/master
    ```
9. Abra o diretório do repositório com o vscode/vscodium e abra a view de SCM conforme imagem abaixo (View > SCM)
10. Vá para branch `conflitos-pendentes` através das ferramentas git do vscode/vscodium conforme imagem abaixo
11. Você verá os conflitos gerados pelo merge anterior. Selecine "Stage all changes". Caso ocorra perguntas sobre arquivos deletados, sempre selecione "Keep Their Version" ou "Keep Our Version".
12. Faça um commit com o seguinte comando: 
    ```
    git commit -m "Traz conflitos do PrivacyTools"
    ```
13. Faça upload do seu commit para o repositório remoto com o seguinte comando:
    ```
    git push origin conflitos-pendentes
    ```

Pronto, agora a branch `conflitos-pendentes` está atualizada com as últimas atualizações do PrivacyTools. Agora é preciso resolver os conflitos da branch, e atualizar o site para que depois levar essas mudanças para a branch `master` e atualizar o site.


