## Requisitos Mínimos

* Ambiente de desenvolvimento funcional.
* Visual Studio Code ou VSCodium com a extensão GitLens.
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
7. Vá para a branch `conflitos-pendentes` com o seguinte comando: 
    ```
    git checkout conflitos-pendentes
    ```
8. Faça o merge com a branch `master` do nosso projeto e atualize o repositório remoto com os seguintes comandos (esses comandos não devem gerar conflitos, mas se gerar entre em contato com outro membro do time caso não consiga resolver):
    ```
    git merge master
    git push origin conflitos-pendentes
    ```
8. Faça o merge com a branch master do projeto PrivacyTools com o seguinte comando (deve gerar muitos conflitos): 
    ```
    git merge upstream/master
    ```
9. Abra o diretório do repositório com o vscode/vscodium e abra a view de SCM (View > SCM).
    [![Screenshot-from-2020-05-26-20-59-50.png](https://i.postimg.cc/wxf2nFsH/Screenshot-from-2020-05-26-20-59-50.png)](https://postimg.cc/jCfy7HXk)
10. Vá para branch `conflitos-pendentes` através das ferramentas git do vscode/vscodium (More Actions > Checkout to > conflitos-pendentes.
    
    [![Screenshot-from-2020-05-26-21-01-09.png](https://i.postimg.cc/m2KwgDw5/Screenshot-from-2020-05-26-21-01-09.png)](https://postimg.cc/CzHDvw9G)
    [![Screenshot-from-2020-05-26-21-01-24.png](https://i.postimg.cc/GpCxv56P/Screenshot-from-2020-05-26-21-01-24.png)](https://postimg.cc/JspXLPrt)
11. Você verá os conflitos gerados pelo merge anterior. Selecine "Stage all changes". Caso ocorra perguntas sobre arquivos deletados, sempre selecione "Keep Their Version" ou "Keep Our Version".
12. Faça um commit com o seguinte comando: 
    ```
    git commit -m "Traz mudanças do PrivacyTools (conflitos)"
    ```
13. Faça upload do seu commit para o repositório remoto com o seguinte comando:
    ```
    git push origin conflitos-pendentes
    ```

Pronto, agora a branch `conflitos-pendentes` está atualizada com as últimas mudanças do PrivacyTools. Mas essas mudanças ainda não foram devidamente adaptadas para o nosso próprio projeto, então agora é preciso resolver os conflitos da branch, traduzir textos e revisar arquivos, para só depois levar o resultado para a branch `master`.


