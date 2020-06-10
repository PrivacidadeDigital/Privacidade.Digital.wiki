## Requisitos Mínimos

* Visual Studio Code (VSCode) ou VSCodium com extensão GitLens.

## No [ciclo básico de desenvolvimento](https://github.com/PrivacidadeDigital/privacidade.digital/wiki/Ciclo-b%C3%A1sico-de-desenvolvimento)

Após os passos 1-2 do ciclo, a branch `conflitos-pendentes` estará cheia de conflitos e textos em Inglês. Você deve visitar os arquivos um por um para verificar se existe textos em Inglês. Caso você mesmo tenha realizado os passos 1-2, talvez você saiba exatamente quais arquivos você deve modificar e não precisará visitá-los um por um.

### Exemplo 1

Você irá encontrar conflitos, como na imagem abaixo (linhas 32-36 do código).

[![Screenshot-from-2020-06-10-19-06-09.png](https://i.postimg.cc/TYShPYLV/Screenshot-from-2020-06-10-19-06-09.png)](https://postimg.cc/rK1qnT9s)

A primeira parte do conflito representa o código com nossas modificações, e a segunda parte representa o código vindo do repositório PrivacyTools que gerou o conflito. Precisamos decidir se o código novo trás novidades, modificar nossa parte, e acabar com o conflito.

Nesse caso, iremos manter nossas modificações, porque o título "Team Members" não trás nenhuma mudança necessária nesse caso. Então iremos clicar em Accept Current Change.

[![Screenshot-from-2020-06-10-19-24-24.png](https://i.postimg.cc/13jdT2d5/Screenshot-from-2020-06-10-19-24-24.png)](https://postimg.cc/PC1Kv3hB)

O código será atualizado e a modificação do PrivacyTools foi desconsiderada, sem nem precisarmos modificar nenhum conteúdo.
