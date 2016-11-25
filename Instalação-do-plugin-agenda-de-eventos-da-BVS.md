# Instalação do Plugin Agenda de Eventos da BVS para Wordpress

## Plugins obrigatórios 

* Repositório Notícias da BVS para WP: https://github.com/bireme/bvs-noticias
** Onde baixar:

  ZIP: _https://github.com/bireme/bvs-events-calendar/archive/master.zip_

  GIT: _https://github.com/bireme/bvs-events-calendar.git_

* posts-to-posts: https://wordpress.org/plugins/posts-to-posts/
** Onde baixar: 
  ZIP: _https://downloads.wordpress.org/plugin/posts-to-posts.1.6.5.zip_

  GIT: _http://plugins.svn.wordpress.org/posts-to-posts/trunk/_





## Instruções para instalação 

### Via arquivo Arquivos compactados (ZIP)

* Baixar os arquivos compactados (.zip);

* Descompactar esses arquivos em uma área temporária;

* Copiar ou transferir os arquivos e diretórios da área temporária para o diretório '''wp-content/plugins''' da instância WordPress que se deseja instalar.

* Para adicionar os arquivos de tradução do WordPress Admin

  Criar o diretório languages abaixo de wp-content;
     ex.: _mkdir htdocs/wp-content/languages/_

### Via repositório GIT

**NOTA: é necessário ter o software cliente do GIT instalado**

* Clonar o repositório abaixo do diretório ***plugins*** utilizando o nome ***bvs-noticias***:
  
   ex.:

      _cd /sua-instância/htdocs/wp-content/plugins_

      _git clone https://github.com/bireme/bvs-events-calendar.git_
                  
### Via repositório SVN

**NOTA: é necessário ter o software SVN (Tortoise sob Windows) instalado.** 

* Clonar o repositório abaixo do diretório '''plugins''' utilizando o nome '''archives-calendar-widget''';
  ex.:

   _cd /sua-instância/htdocs/wp-content/plugins_

   _sudo svn co http://plugins.svn.wordpress.org/archives-calendar-widget/trunk archives-calendar-widget_
