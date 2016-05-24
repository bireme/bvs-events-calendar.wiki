# Como ajustar o site para utilização do Plugin BVS agenda de eventos para WordPress

Depois da instalação e ativação dos plugins, é necessário fazer ajustes iniciais.

Recomendamos voce utilize o plugin BVS agenda de eventos em um subsite.

**OBS:** Essas atividades devem ser feitas pelo administrador do WordPress

## Habilitar o tema BVS Events Calendar na rede

* No menu **Administração da Rede**, habilite o tema que você irá usar (no caso, **BVS Events Calendar**)

[imagem]

## Criar um subsite para publicação da agenda de eventos

No menu horizontal, navegue em `Meus sites > Painel da Rede > Sites > Adicionar novo`, Irá aparecer um formulário onde você deve preencher os campos:

Exemplo:

* Endereço do site (URL): `agenda-eventos`
** Apenas letras minúsculas (a-z), números e hifens são permitidos.
* Título do site: `Agenda de Eventos`
* idioma do site: `Selecionar o idioma`
* Email do admin: `Completar com email do administrador`

Depois de completado as informações clique em 'Adicionar Site'

**OBS:** Essas atividades devem ser feitas pelo administrador do WordPress

## Habilitar o tema BVS Events Calendar no subsite

* No subsite onde será publicada a agenda de eventos, ative o tema. No menu lateral, navegue em `Aparência > Temas` e ative o tema **BVS Events Calendar**


## Verificar a configuração de leitura do seu subsite

* No menu lateral, navegue em 'Configurações > Leitura', no formulário de 'Configurações de Leitura' na seção `A página inicial mostra` escolha 'Seus posts recentes' 

   Com essa configuração, a estrutura da informação da publicação da agenda será criado por padrão. 
   
   Para customização do layout da agenda de eventos deverá ser escolhida a opção `Uma página estática`. Essa Página deve ser criada e associada ao item `Eventos`


## Apagar todos os widgets que vem por padrão nesse tema.

* No menu lateral, navegue em `Aparência > Widgets  `, entre em 'Logo' e exclua todos os widgets

# Como criar uma agenda de eventos

## Cadastrar um evento

No menu lateral, navegue em 'Eventos > Adicionar Evento', no formulário preencha os seguintes campos


* Título do Evento
* Descrição do Evento
* Data do Início
* Data do Fim
* Local: `Informação que ficará armazenado como texto`
* Localização: `Informação para o serviço de geolocalização`
* Mensagem de inscrição
* Homepage: `Identificar a homepage do evento`
* Resumo

**Observação:** para esse evento ser recuperado de forma estruturada preencha as opções `categorias e tags`


## Cadastrar programas
* Os programas são as grandes áreas ou temas que são divididos o evento. 
 
  Exemplo: `Programas científicos e Área temática`
 

