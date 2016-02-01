##**LEMBRANDO QUE TUDO DEVE SER FEITO NO GIT BASH, DOWNLOAD: <https://git-scm.com/>**

# Gerando chave ssh:

1. Abrir o **GitBash** em qualquer canto.
2. `ssh-keygen -t rsa -b 4096 -C "teuemailaqui@noteucu.com"`
3. Ai dale enter na pergunta de onde salvar
4. Ele pede senha como opcional, pode usar sem senha mesmo.
5. Pronto, se tudo deu certo, vai aparecer um desenho estranho na tela.

# Adicionando ao agente:

1. Ainda no mesmo bash do exemplo anterior, mandar `ssh-add ~/.ssh/id_rsa`

# Adicionando ao GitHub

1. No mesmo bash `clip < ~/.ssh/id_rsa.pub`, isso vai copiar a key SSH pra seu CTRL+C
2. Ir nas configurações da sua conta do GitHub
3. Ir em 'SSH Keys', adicionar uma nova e no campo 'Key' colar a key do passo 1
4. Salvar

# Clonando repositorio

1. Escolha um local para salvar o projeto e use o comando `git clone git@github.com:WandersonAlves/neweb.git`
2. Se tudo der certo, o NEW.EB/ vai estar no diretorio selecionado.

# Instalando dependencias

As dependencias foram removidas de `res/js/vendor/` e agora é necessario usar o bower.js (somente o responsiveslides.js ficou lá pois: não encontrei no bower)

1. Caso não possua o bower, instalar o node.js em https://nodejs.org/en/
2. Depois de instalado rodar o comando `npm install bower`
3. Depois do bower instalado, usar o comando `bower install` que suas dependências serão usadas