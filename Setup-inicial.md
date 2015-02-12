## npm

Caso não tenha o [Node.js](https://docs.npmjs.com/) instalado é necessário configurar ele global

	sudo npm install npm -g

	Test: Run npm -v

Com o `npm` configurado precisamos instalar ele local no projeto. Dentro da pasta `wp-content\themes\wp-base-theme`

	sudo npm install

---------------------------------------

## Grunt

Caso não tenha o [Grunt.js](http://gruntjs.com/getting-started) instalado é necessário configurar ele global

	sudo npm install -g grunt-cli

Com o `grunt` configurado iremos baixar todas as dependências necessárias (incluindo o `bower`, `bundle` e plugins do Wordpress ) na pasta `wp-content\themes\wp-base-theme`

	grunt packages

Tendo todas as dependências instaladas podemos executar o comando de `watch` que irá compilar o `js`, `sass` e fazer o `sync`. Caso não esteja utilizando o `sync` veja como desativá-lo na descrição do [rsync](rsync)

	grunt watch

---------------------------------------

## SASS

Dentro da pasta do `SASS` temos dois diretórios, um de `source` aonde iremos construir todos os módulos, definir as variáveis, animações, fontes, unidades, extends e mixins. A pasta de `output` deverá terá os arquivos que serão gerados para o `CSS`.

Para gerar o `CSS` independente da função de `watch` do `grunt` devemos executar o comando que verifica todo o `SASS` com o `scsslint` e depois cria os arquivos.

	grunt css

---------------------------------------

## JS

---------------------------------------

## WP Plugins

Centralizamos a chamada de todos os plugins necessários dentro de um arquivo no formato `json` que está na raiz do projeto, chamado `.wp-plugins-config`. Nenhum plugin instalado será enviado para o repositório para evitar que ele fique muito pesado, portanto é muito importante que eles estejam registrados neste arquivo. A estrutura dele segue a seguinte arquitetura:

	{
		"pluginName" : {
		"options" : {
			"repository" : "http://plugins.svn.wordpress.org/google-sitemap-generator/",
			// url para raiz do repositório SVN do plugin
			"path": "../../plugins"
			//pasta de plugins relativa ao Gruntfile
		},
		"map": {
			"google-sitemap-generator": "tags/4.0.8"
			// nome da pasta que será criada dentro de plugins : referencia da tag, branch ou trunk do plugin
		}
	}

Com os plugins registrados precisamos executar a `task` para que o `grunt` baixe todos os arquivos

	grunt wp-plugins

---------------------------------------

## rsync

Para tentar manter a organização do projeto sem todos os arquivos do core do Wordpress utilizamos o `rsync`, que roda junto com o `watch` do `grunt` e verifica se ouve modificação em algum arquivo do seu projeto e joga para outra pasta. Na prática o seu projeto terá apenas os arquivos do tema necessários para ele funcionar e a instalação do wordpress fica em outra pasta, sem confusão, sem milhares de arquivos para subir para o `git` e sem ficar preso a uma versão do wordpress.

A configuração do `rsync` é feita com um arquivo que fica na raiz do projeto chamado `.rsync-config`. Nele definimos o caminho da pasta para onde ele deve executar a sincronia. Caso este arquivo não exista o terminal exibirá uma mensagem.

Caso você ache que tudo isso não é necessário você pode desabilitar o `sync` modificando o `gruntfile.js`. Ele tem funções dentro do `exec` que definem o sync e depois uma configuração para verificar em quais arquivos ele deve fazer o `watch`. Removendo isso você será feliz sem o `rsync` (ou não) ;)# 