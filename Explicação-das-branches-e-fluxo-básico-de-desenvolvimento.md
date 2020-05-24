## Branch `master` ([link](https://github.com/PrivacidadeDigital/privacidade.digital/tree/master))

É a branch principal do site. Todas as modificações feitas nela refletem no site após a realização do processo de deployment.

## Branch `conflitos-pendentes` ([link](https://github.com/PrivacidadeDigital/privacidade.digital/tree/conflitos-pendentes))

É a branch onde existem conflitos que precisam ser resolvidos antes de irem pra master. Nela, muito provavelmente haverá textos a serem traduzidos do Inglês, provenientes do projeto PrivacyTools.

### Fluxo Básico de Desenvolvimento

1. Uma vez que a branch `conflitos-pendentes` esteja atualizada com a branch `master`, modificações feitas no [repositório PrivacyTools](https://github.com/privacytools/privacytools.io/tree/master) são trazidas para a branch `conflitos-pendentes`, gerando inúmeros conflitos e textos a serem traduzidos do Inglês para o Português. 
2. Commits são feitos forçando a inclusão desses conflitos na branch `conflitos-pendentes`.
3. Nesse ponto, os colaboradores do projeto podem resolver os conflitos dessa branch, além de traduzir e atualizar os arquivos do projeto. Esse trabalho pode ser feito diretamente na branch `conflitos-pendentes` ou em branches adicionais, o que é recomendado caso haja um número elevado de colaboradores ativos.
4. Uma vez que os conflitos sejam resolvidos, os colaboradores devem trazer as modificações em `conflitos-pendentes` de volta para a branch `master`.
5. Colaboradores com acesso ao servidor roda um script de deployment, para que as modificações da `master` sejam refletidas no site.

Note que se você deseja colaborar, não é necessário participar de todo esse fluxo de desenvolvimento. O mais importante é resolver conflitos e traduzir textos no passo 3.