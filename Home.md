
### Criando um repositório local
`git init`

### Adicionando um repositório remoto ao seu local

`git remote add origin https://github.com/wevertonsreis/Git.git`

`git commit -m "Meu primeiro commit"`

### Enviando os commits para o repositório remoto

`git push origin master`

### Listando os branches

`git branch`

### Listando os branches com os commits associados

`git branch -v` 

### Criando um branch

`git branch meubranch` 

### Trocando de branch

`git checkout meubranch`

### Criando e trocando de branch com um comando

`git checkout -b meusegundobrench` 

### Deletando um branch
Para realizar o delete do branch você não deve estar utilizando ele.

`git branch -d meubranch` 

### Deletando um branch remoto

`git branch -dr meubranch`

### Listando os branches remotos

`git branch -r`

### Listando os branches remotos e locais

`git branch -a`

### Criando o branch remoto

`git push origin meubranch`

### Listando os commits

`git log`

### listando os commits e seus respectivos pais

`git log --parents`


### Outras informações

HEAD é um apontador especial que indica qual
é a branch na qual estamos trabalhando.