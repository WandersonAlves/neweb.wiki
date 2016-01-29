1. `git clone 'endereçorepositorio em ssh ou https'`: clona o repositorio para o seu computador
2. `git remote -v`: verifica para qual endereço o repositorio local aponta remotamente
3. `git pull`: pega as ultimas alterações remotas no projeto
4. `git push`: envia seus commits locais para o repositorio remoto
5. `git add * `: adiciona todos os arquivos alterados, adicionados e deletados para o commit
6. `git commit -m "mensagem do commit"`: realiza o commit das alterações adicionadas pelo `git add`
7. `git commit -a -m "mensagem do commit" ` : `git add * ` + `git commit -m`
8. `git reset --hard origin/branchatual`: deu merda? Resete tudo pra ultima versão conhecida (não deleta arquivos novos)
9. `git add -i`: comando add interativo, maior controle sobre o que se está adicionando
10. `git log -n`: visualiza os N ultimos commits
11. `git remote update`: atualiza a referencia remota do repositorio local
12. `git checkout -b "nomebranch"`: cria e muda para uma nova branch
13. `git checkout "nomebranch"`: apenas muda de branch
14. `git diff`: visualiza as diferenças entre os arquivos alterados