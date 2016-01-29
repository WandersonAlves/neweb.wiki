**git clone 'endereçorepositorio em ssh ou https'**: clona o repositorio para o seu computador
**git remote -v**: verifica para qual endereço o repositorio local aponta remotamente
**git pull**: pega as ultimas alterações remotas no projeto
**git push**: envia seus commits locais para o repositorio remoto
**git add * **: adiciona todos os arquivos alterados, adicionados e deletados para o commit
**git commit -m "mensagem do commit"**: realiza o commit das alterações adicionadas pelo **git add**
**git commit -a -m "mensagem do commit"**: **git add * ** + **git commit -m**
**git reset --hard origin/branchatual**: deu merda? Resete tudo pra ultima versão conhecida (não deleta arquivos novos)
**git add -i**: comando add interativo, maior controle sobre o que se está adicionando
**git log -n**: visualiza os N ultimos commits
**git remote update**: atualiza a referencia remota do repositorio local
**git checkout -b "nomebranch": cria e muda para uma nova branch
**git checkout "nomebranch": apenas muda de branch
**git diff**: visualiza as diferenças entre os arquivos alterados
