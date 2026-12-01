# Silo IDE: notas de versão

**Versões disponíveis para download:** 6.0.0 no Windows 10 e 11 (64 bits); 5.1.0 no macOS 11 ou mais novo (chip Apple); 6.0.0 no Linux x64

| Arquivo | Uso |
|---|---|
| `SiloIDE-4.2.3-setup.exe` | Instalador do Windows (não precisa de administrador) |
| `SiloIDE-4.2.3-portable.zip` | Versão portátil do Windows: descompacte e rode `SiloIDE.bat` |
| `SiloIDE-4.2.3-macos-arm64.dmg` | macOS: abra e arraste o Silo IDE para Aplicativos; na primeira vez, clique com o botão direito e escolha Abrir |
| `SiloIDE-4.2.3-linux-x64.tar.gz` | Linux com GTK 3: extraia com `tar xzf` e rode `./SiloIDE/silo-ide.sh`; o Java já vai dentro |

O download é direto, na página inicial. Quem já tem o Silo IDE instalado recebe as versões novas sozinho, ao abrir o programa ou em **Ajuda > Procurar atualizações**.

---

## 6.0.3

**Front-end gerado funciona.** Chega pela atualização automática; não há instalador novo.

- **Telas do front:** o front-end gerado chama a API no endereço certo, com o contexto do app. Antes, as listas e os formulários davam 404.
- **Abrir no navegador:** um projeto com front-end abre o servidor do front, e não a raiz do backend, que não tem página.

---

## 6.0.2

**Correção no realce de código.** Chega pela atualização automática; não há instalador novo.

- **Arquivos com texto longo:** a IDE não fecha mais com `StackOverflowError` ao abrir um arquivo com texto longo entre aspas ou crases, como o template inline de `app.component.ts` de um projeto Angular.

---

## 6.0.1

**Ajustes no editor de estilo e no menu do projeto.** Chega pela atualização automática; não há instalador novo.

- **Editor de estilo no projeto:** o Editor de estilo do front-end saiu do menu Arquivo e está no botão direito do projeto, para você não precisar procurar a pasta. Aparece quando o projeto tem front gerado.
- **Janela com o visual do Silo:** o editor de estilo usa o tema e o ícone do Silo.
- **Aba Outline:** o ícone volta a aparecer na barra lateral.
- **Mensagens de status:** a IDE fala em "serviço" (no ar, parado), e não mais em Tomcat.

## 6.0.0

**App sem código com front, editor de estilo e atualização do front.** Chega pela atualização automática; os instaladores no site continuam os da 4.2.3.

- **App sem código com front:** Arquivo > Novo app sem código gera a API Spring Boot com CRUD REST e, se você escolher, um front Angular, React ou Vue. Tipos de campo novos: texto longo, e-mail, data e hora e lista de opções.
- **Editor de estilo do front:** Arquivo > Editor de estilo do front-end muda o tema (cores, fonte, tamanho, arredondamento e espaçamento), a cor de cada botão, campo e tabela em cada estado (mouse sobre, foco e desabilitado) e a ordem dos campos na lista.
- **Telas arrastando peças:** o formulário e a lista viram um canvas de 12 colunas. Arraste campos, textos, botões e a tabela e escolha o que cada botão faz.
- **Ações dos botões:** limpar, fechar, salvar, abrir uma URL, mostrar uma mensagem, chamar a API do backend (a resposta aparece na tela), criar um registro e atualizar a lista.
- **Atualizar front gerado:** regenera o front de um projeto antigo sem perder as suas edições. O que você mexeu fica como está, e a versão nova vai para um arquivo `.novo` ao lado.
- **Iniciar com o front:** o botão Iniciar também instala as dependências do front na primeira vez e sobe o seu servidor; Parar encerra os dois. Se faltar o Node 18 ou mais novo, a IDE oferece instalar o Node 20 LTS.
- **H2 no Iniciar:** a conexão H2 usa a própria URL e não mostra mais o aviso de host ou usuário vazios.

---

## 5.1.0

**Projetos movidos e apagados, seleção que fica e tela de abertura nova.** Chega pela atualização automática; os instaladores no site continuam os da 4.2.3.

- **Projeto desmarcado fica desmarcado:** desmarcar um projeto e reiniciar o Silo IDE não o marca de novo. Antes, a IDE remarcava ao abrir os projetos que estavam publicados no Tomcat.
- **Pasta dos projetos mudou:** se a pasta de um projeto foi movida, o Silo IDE procura o projeto nos repositórios configurados e atualiza o caminho sozinho, sem precisar cadastrar de novo.
- **Projeto apagado:** se o projeto não existe mais, ele fica desmarcado e não sobe, e o log avisa para removê-lo ou apontar a nova pasta. Um projeto cadastrado duas vezes com o mesmo caminho sai da lista.
- **Ícones das abas:** os ícones das abas de commit e do terminal voltaram a aparecer.
- **Tela de abertura:** novo texto, com tudo o que a IDE reúne: editor para várias linguagens, Git, Jira, cliente de banco de dados, servidores, testes de API a partir do Swagger e plugins que aprendem as convenções dos projetos da sua empresa.
- **Plugins 5.1.0:** o pacote de plugins de produto foi recompilado para o Silo IDE 5.1.0.

## 5.0.2

**O status do Tomcat desceu para o canto de baixo.** Chega pela atualização automática; os instaladores no site continuam os da 4.2.3.

- **Status do Tomcat embaixo:** o status (Tomcat parado, iniciando ou rodando) e a barra de progresso da subida ficam no canto de baixo, à esquerda do idioma. A barra de cima fica só com o banco, os Perfis, o Iniciar/Debug/Publicar, o ▶ e o ■.

## 5.0.1

**Aplicar, navegador e simulador de volta embaixo.** Chega pela atualização automática; os instaladores no site continuam os da 4.2.3.

- **Canto de baixo, à direita:** Aplicar configuração em todos, Abrir no navegador e Abrir o Tomcat local no simulador de celular voltaram para baixo, e o idioma foi para o lado deles.
- **Arquivo fechado não volta:** um arquivo fechado no editor não abre de novo quando o Silo IDE é reiniciado. Antes, se ele era o arquivo em foco ao fechar, a IDE reabria esse arquivo ao iniciar.

## 5.0.0

**Os controles do Tomcat foram para a barra de cima.** Chega pela atualização automática; os instaladores no site continuam os da 4.2.3.

- **Banco, Perfis, Iniciar, ▶ e ■ no topo:** ficam ao lado do status do Tomcat, junto com os atalhos de abrir no navegador e no simulador de celular. A área de trabalho ganhou o espaço da barra que ficava embaixo.
- **Janela mínima mais larga:** de 980 para 1100 pixels; em janelas estreitas o rótulo "Idioma:" some para os controles caberem.

## 4.2.5

**Formulários que abrem outra janela chegam com os dados.** Chega pela atualização automática; os instaladores no site continuam os da 4.2.3.

- **Formulários que abrem outra janela:** quando a página envia um formulário para uma janela nova (como o logon automático dos portais de autoatendimento), a aba nova recebe os dados do formulário. Antes ela abria o endereço sem os dados e o sistema dava erro de logon automático.

## 4.2.4

**Links que abrem outra janela no Silo Browser funcionam como no Chrome.** Chega pela atualização automática; os instaladores no site continuam os da 4.2.3.

- **Página de origem:** a aba nova recebe a página de onde você veio (cabeçalho `Referer`), como no Chrome. Portais que conferem isso davam erro 403 e agora abrem.
- **Aba privada:** um link que abre outra janela a partir de uma aba privada abre em outra aba privada, com o mesmo login, em vez de cair numa aba normal sem sessão.

## 4.2.3

**O Silo Browser volta no lugar e dá para copiar a mensagem do commit.** Chega pela atualização automática, e o instalador do Windows no site já é o da 4.2.3.

- **Silo Browser no lugar em que você deixou:** se a aba dele foi puxada para ser a primeira do editor, ela continua a primeira quando a IDE abre de novo, em vez de ir para o fim.
- **Copiar a mensagem do commit:** no histórico do arquivo e no grafo do Git, o botão direito copia a mensagem completa (título e corpo), além do hash.

## 4.2.2

**A árvore de arquivos lembra o que estava aberto.** Chega pela atualização automática; o instalador do Windows no site continua o da 4.0.2.

- **Árvore de arquivos como você deixou:** pastas, projetos e repositórios abertos ou fechados voltam do mesmo jeito na próxima abertura, em vez de abrir sempre expandida.

## 4.2.1

**Abas e painéis que ficam onde você deixou.** Chega pela atualização automática; o instalador do Windows no site continua o da 4.0.2.

- **A posição das abas fica salva de verdade:** as abas de plugins (como Task Outline) voltavam ao lugar padrão a cada abertura, porque chegam depois da IDE abrir. Agora voltam onde você deixou, mesmo quando o plugin é recarregado.
- **O layout é de cada máquina:** com a sincronização ligada, a posição de blocos, abas e painéis não vem mais de outro computador.
- **Blocos com ícones laterais:** arraste um ícone para mudar a ordem ou para outro bloco; o clique direito no ícone tem Mover para, Ocultar e Restaurar layout padrão.
- **Alça ⠿:** trocar um bloco de lugar funciona com a alça toda, não só em cima dos pontinhos.
- **📌 Fixar Notas, Arquivos e Log:** o painel aberto ao passar o mouse fica aberto enquanto você trabalha nele, o resto da janela se ajusta ao lado e ele volta fixado na próxima abertura.

## 4.2.0

**Abas que você arruma do seu jeito e editor mais leve.** Chega pela atualização automática; o instalador do Windows no site continua o da 4.0.2.

- **Todas as abas são móveis:** as abas dos arquivos no editor também mudam de ordem arrastando, e a ordem volta igual ao reabrir.
- **Clique direito numa aba de painel** (Log, Console, Debug, Busca, Arquivos, Banco...): mover para outro bloco, ocultar a aba ou restaurar o layout padrão.
- **Abas de plugins** também podem ser arrastadas e voltam no lugar onde você deixou.
- A ordem das abas das **Configurações** e das sub-abas do **Debug** também muda arrastando e fica salva.
- **Restaurar layout padrão** agora volta tudo: blocos, abas, ordem, abas ocultas, painéis recolhíveis e abas com ícones.
- **Digitação mais leve em arquivos grandes:** o editor não copia mais o arquivo inteiro a cada tecla. Num arquivo de 12 mil linhas, a memória descartada ao digitar caiu cerca de 40% e as coletas de lixo, de 29 para 8.
- A barra de caminho do editor é calculada fora da tela, e a aba Estrutura só se atualiza quando está à vista.
- O dicionário do corretor ortográfico (cerca de 20 MB) sai da memória quando a IDE fica parada e volta sozinho quando precisa.

---

## 4.1.0

**Produtividade no editor, revisão sem pull request e homologação no Docker.** Chega pela atualização automática; o instalador do Windows no site continua o da 4.0.2.

- **Testes na margem:** cada método de teste ganha um ▶ na margem do editor; um clique roda só aquele teste e o ícone fica verde ou vermelho com o resultado.
- **Linha do tempo do arquivo:** arraste para ver o arquivo como estava em cada commit, com as linhas que mudaram em destaque.
- **Buscar em tudo:** aperte Shift duas vezes para procurar arquivos, classes, ações, configurações e tabelas num lugar só.
- **TODO e FIXME do projeto** também no menu Código, com filtro por autor.
- **Saúde das dependências:** o botão Atualizar no pom.xml troca a versão da dependência (a que corrige a vulnerabilidade vem primeiro).
- **Profiler ao vivo:** memória e CPU da aplicação em tempo real e os 10 métodos mais lentos.
- **Abrir projeto de uma URL:** cole o endereço do GitHub, GitLab ou Bitbucket, até de uma branch, e a IDE clona, monta e sobe num clique.
- **Modo apresentação:** o editor ocupa a janela, o cursor fica bem destacado e um círculo segue o mouse.
- **Revisão interna sem pull request:** mande suas alterações num arquivo para um colega comentar linha a linha.
- **Compartilhar a sessão:** exporte os arquivos abertos e os breakpoints para um colega abrir do mesmo jeito.
- **Minhas métricas:** tempo por ticket e arquivos mais editados, guardados só na sua máquina.
- **Plugins novos no pacote de plugins:** gerador de tela de cadastro a partir de uma tabela, conferência dos padrões da equipe antes do commit, homologação no Docker (banco e versão da branch num clique) e assistente de migração de versão (lista o que quebra ao trocar a versão de uma dependência).

---

## 4.0.2

**Correção nas Ferramentas do desenvolvedor do Silo Browser.** Chega pela atualização automática, e o instalador do Windows no site já é o da 4.0.2.

- **Ferramentas do desenvolvedor (F12):** a janela do DevTools não fica mais "Não respondendo" e aceita clique, digitação e rolagem. Ela também passa a usar o ícone do Silo IDE.

---

## 4.0.1

**Senha mestra, janela flutuante e correções no Silo Browser.** Chega pela atualização automática.

- **Senha mestra para as senhas salvas do Silo Browser:** em **Menu da página > Senhas salvas… > Senha mestra…**. A janela Senhas salvas, onde se veem (**Mostrar senha**) e copiam as senhas, pede a senha mestra toda vez que abre; o preenchimento nos sites continua automático.
- **Janela flutuante (PiP):** ao trocar de aba durante uma reunião (câmera ou microfone ligados) ou um vídeo, a página continua numa janelinha por cima das outras; clique para voltar à aba. Liga e desliga no menu da página.
- **Silo Browser:** Ctrl+roda do mouse volta a dar zoom na página, o Enter volta a pular linha ao escrever um e-mail no Gmail, e a roda do mouse rola as mensagens do Chat dentro do Gmail (antes rolava a lista de conversas).
- **Abas do navegador:** as abas fixadas não somem mais, e Ctrl+Shift+T reabre as abas fechadas também depois de reabrir a IDE. **Restaurar backup** traz de volta as abas que estavam abertas.
- **Tela inteira pedida pela página** (vídeos) volta a funcionar.
- **Uma janela só, com aviso:** ao abrir o Silo IDE quando ele já está aberto, aparece um aviso e a janela aberta vem para a frente.
- **Bloco de Log recolhível:** não se fecha mais ao escolher o terminal (PowerShell, Git Bash...) com o mouse.
- **Plugin de login e editor:** o provedor de login e a URL do servidor de login ficam em **Arquivo > Configurações > Aplicações** e só vão para os arquivos de configuração com o plugin ligado. A URL do CAS não se perde mais ao trocar de banco.

---

## 4.0.0

**Visual novo, no estilo do Safari.** Chega pela atualização automática.

- **Visual no estilo do Safari:** abas mais finas e arredondadas em toda a IDE, e o ✕ de fechar só aparece ao passar o mouse sobre a aba.
- **Silo Browser:** recarregar (e parar, enquanto carrega) no fim do campo de endereço, e o menu da página no começo dele. Voltar e avançar, no navegador e no editor, juntos numa cápsula ‹ ›.
- **Botões finos e redondos**, como o Tomcat parado, para sobrar mais espaço.
- **Mais espaço para o editor e o navegador:** abas mais perto do voltar e avançar, e sem a faixa vazia embaixo do Silo Browser.
- **Notas** abrem dentro da janela, sem cobrir a barra de título e o rodapé.
- **Ícones coloridos** também no Windows.
- **Menus com nomes no lugar dos comandos:** Compilar e instalar do zero, Instalar rápido (sem testes), Rodar os testes... O comando continua no Log.

---

## 3.4.6

**Silo Browser em tela inteira.** Chega pela atualização automática.

- **Tela inteira no Silo Browser:** F11 com o foco no navegador, ou Tela inteira no menu ⋮ e no botão direito da aba. As abas e o endereço continuam à mão. Vídeos e sites que pedem tela inteira ocupam a tela toda, e Esc sai.
- **Sincronização:** a IDE não pede mais para reiniciar dizendo que chegaram 0 arquivos.
- **Plugins:** ao desligar um plugin, o que ele punha no editor sai na hora; por exemplo, a sub-aba Designer das telas some e volta quando o plugin é ligado de novo.

---

## 3.4.5

**Sincronização entre máquinas corrigida.** Chega pela atualização automática.

- **Aviso de atualização de outra máquina:** a IDE parava de repetir o aviso a cada abertura. As configurações que chegam agora entram de verdade ao reiniciar, mesmo que a IDE salve algo ao fechar.
- **Tema e conexões de banco:** o tema e as conexões de banco da outra máquina passam a chegar junto com o resto das configurações.
- **Plugins que vêm com a IDE:** não pedem mais para reiniciar toda vez.

---

## 3.4.4

**Preenchimento de formulários no Silo Browser.** Chega pela atualização automática.

- **Preenchimento de formulários:** o Silo Browser lembra o que você digitou nos campos (e-mail, usuário, busca) e sugere ao clicar no campo. Senhas e cartões nunca são guardados, e dá para apagar tudo no menu ⋮.
- **Botão direito nas abas do navegador:** o menu (Fixar aba, Duplicar, Fechar...) voltou a abrir. Fixar aba também está no menu ⋮.
- **Memória:** a janela Memória da IDE mostra quanto o Silo Browser está usando.

---

## 3.4.3

**Sincronização segura, Silo Browser e terminais com botão direito.** Chega pela atualização automática.

- **Sincronização mais segura:** uma máquina nova não apaga mais as configurações da outra, e a lista de projetos não chega vazia. Projetos e abas abertas da outra máquina são somados quando a pasta ou o arquivo existe nela, sem fechar nada. Os plugins instalados vão junto. A IDE só pede para reiniciar quando chega uma configuração nova.
- **Silo Browser:** o navegador da IDE ganhou nome, botão no topo, sessão lembrada entre aberturas, abas fixadas, ícone dos sites, indicador de carregamento, aba anônima, Ctrl+Shift+T para reabrir, câmera e microfone, e a memória dele no rodapé. Em Abrir no navegador, ele aparece na lista.
- **Terminais e console:** botão direito com copiar, colar, salvar a saída, limpar, interromper e tamanho da fonte.
- **Mais espaço na tela:** abas, botões de voltar e avançar e bordas dos blocos menores.
- **Correções:** cedilha no endereço do navegador, campo de login sem cursor, rolagem do mouse em algumas páginas e as ferramentas do desenvolvedor que travavam no Windows.

---

## 3.4.2

**O navegador agora fica dentro da IDE.** Chega pela atualização automática.

- **Navegador numa aba do editor:** o Navegador (Chromium) abre ao lado dos arquivos, com a barra nas cores do tema da IDE. Cada página aberta é uma aba embaixo, como Código e Diff.
- **Links em nova aba e atalhos:** links que abrem em nova janela viram uma nova página embaixo. Ctrl+T, Ctrl+W, Ctrl+L, Ctrl+F, zoom, F5 e F12 funcionam dentro da aba (no Mac, Cmd).
- **Menos memória:** a página que não está à vista não é desenhada, e fechar a última página encerra o navegador.
- **Reiniciar no Mac e no Linux (3.4.1):** depois de sincronizar ou instalar plugins, o Reiniciar não trava mais na tela de abertura.
- **Sincronização sem perder o que chegou (3.4.1):** as mudanças de outra máquina ficam guardadas até o reinício.

---

## 3.4.0

**A IDE igual em todas as suas máquinas, tema Vidro e navegador.** Chega pela atualização automática.

- **Sincronização entre máquinas:** configurações, notas, tarefas, plugins, sessões e abas abertas ficam iguais no Windows, no Mac e no Linux. A sincronização usa uma pasta de nuvem (Google Drive, OneDrive, Dropbox, iCloud) ou um repositório privado no GitHub, e não exige login. Senhas só vão cifradas, com uma frase secreta que fica com você.
- **Tema Vidro:** claro e escuro, transparente no estilo do iOS e do macOS.
- **Navegador da IDE (Chromium):** janela própria com abas e favoritos, baixada só na primeira vez que você abre. Cada aba fechada libera memória, e ao fechar a última o navegador sai da memória.
- **Senhas de sites:** o navegador oferece salvar a senha ao entrar num site e preenche nas próximas vezes. As senhas ficam cifradas, passam para as suas outras máquinas só pela sincronização com frase secreta, e o recurso pode ser desligado.
- **Árvore de projetos sempre certa (3.3.3):** ao ligar ou instalar um plugin com a IDE aberta, os projetos voltam ao grupo certo sem reiniciar.

---

## 3.3.2

**Plugins sem erro de arquivo em uso.** Chega pela atualização automática.

- **Plugin em uso trocado ao reiniciar:** no Windows, instalar ou atualizar um plugin que está aberto na IDE não dá mais o erro "arquivo em uso". O plugin novo fica guardado e entra no lugar na próxima abertura.
- **Reiniciar agora:** depois de instalar ou atualizar plugins, a IDE pergunta se quer reiniciar. Reiniciar salva o trabalho aberto e abre a IDE de novo sozinha.

---

## 3.3.1

**Loja privada de plugins.** Chega pela atualização automática.

- **Loja privada com token:** uma loja de plugins pode ficar num repositório privado do GitHub, Nexus, Artifactory, GitLab ou servidor com login. Em **Gerenciar plugins > Loja da equipe**, o botão 🔑 guarda um token só de leitura, cifrado e só no computador de cada pessoa, e a IDE envia esse token apenas para o endereço da loja. Os plugins de exemplo saíram do site e passam a ser distribuídos assim.

---

## 3.3.0

**A IDE explica os erros do console, sobe o Docker antes da aplicação e mostra a saúde do projeto.** Chega pela atualização automática no Windows, no Mac e no Linux.

- **Atualização automática também no Mac e no Linux:** quem instalou pelo `.dmg` ou pelo `.tar.gz` recebe a 3.3.0 sozinho, ao abrir o Silo IDE ou em **Ajuda > Procurar atualizações**, como já acontece no Windows. Quem estava na 3.0.0 pula direto para a 3.3.0, com todas as novidades da 3.1.0 e da 3.2.0.
- **Diagnóstico de erro no console:** a IDE reconhece erros comuns no Log (porta em uso, Tomcat errado para a aplicação, versão do Java, classe não encontrada, falta de memória, banco de dados, Maven e npm) e mostra 💡 no rodapé com a explicação e, quando dá, o botão que corrige. Os plugins ensinam os erros do seu produto.
- **Docker Compose antes da aplicação:** marque no serviço e a IDE sobe os contêineres do projeto, espera ficarem prontos e só então sobe a aplicação.
- **Grafo do Git e worktrees:** o histórico com as linhas das branches, filtro e detalhes de cada commit. Com os worktrees, você abre outra branch em outra pasta para corrigir algo urgente sem guardar o que está pela metade.
- **Saúde do projeto:** testes do último build, Git, dependências desatualizadas ou vulneráveis e Sonar num só lugar.
- **Plugins sem programar, parte 2:** o `plugin.json` ganha comandos (abrir endereço ou arquivo, copiar texto, rodar git e comandos), snippets, modelos de arquivo, regras do checklist de commit e erros do Log explicados pelo plugin.

---

## 3.2.0

**Plugins sem programar, ambiente que se corrige sozinho e Loja oficial.** Chega pela atualização automática.

- **Plugins sem programar:** um plugin pode ser só um arquivo `plugin.json`. Ele agrupa os projetos na árvore, confere e corrige o ambiente, grava a conexão do banco nos arquivos de configuração e passa propriedades para as aplicações.
- **Verificar ambiente com correção automática:** cada item mostra qual plugin fez a verificação, e o botão Corrigir automaticamente resolve de uma vez o que não precisa de escolha.
- **Tomcat 10 (Jakarta EE) opcional:** instale pela Ajuda. A IDE avisa quando um projeto precisa dele.
- **Servidores de linguagem:** Python, Go, Rust, C/C++, C#, PHP, Ruby, Lua, Shell e Dart ganham autocompletar, erros, dicas e ir para a definição quando o servidor da linguagem está instalado.
- **Subir em ordem:** cada aplicação pode esperar outras e ter um endereço de saúde que diz quando ela está pronta.
- **Arquivo da equipe:** um `.siloide/team.json` no repositório prepara a máquina de quem chega, com loja, plugins, JDKs, repositórios e configurações.
- **Sugestão de plugins:** a IDE olha os projetos e sugere os plugins que conhecem cada um.
- **Loja oficial e plugins assinados:** a Loja oficial da Silo traz plugins de exemplo assinados. Cada empresa pode criar a própria chave, assinar os seus plugins e aceitar só plugins assinados.

---

## 3.1.0

**Aplicações WAR no Tomcat da IDE, sem plugin.** Chega pela atualização automática.

- **WAR com Maven no Tomcat da IDE:** aplicações web feitas com Maven (sem Spring Boot), novas ou antigas, sobem no Tomcat da IDE junto com as outras aplicações, sem precisar de plugin. Na janela da aplicação, o campo Como subir escolhe entre o Tomcat da IDE e o WildFly.
- **Regras de módulos nos plugins:** escolha de módulos, publicação parcial, classes compartilhadas e recarga de tela sem reiniciar o Tomcat agora vêm do plugin de telas. Sem ele, a IDE sobe os projetos como uma IDE comum.
- **Pacote de plugins 3.1.0:** atualize o pacote de plugins junto com a IDE; os plugins novos precisam desta versão.

---

## 3.0.4

**Núcleo mais neutro: banco, telas e ajuda.** Chega pela atualização automática.

- **Conexão com destino nos plugins:** a Conexão com o banco continua na IDE e serve para qualquer projeto; onde ela é gravada nos arquivos do projeto fica a cargo de cada plugin.
- **Formato de telas no plugin:** ícones, cores, dobra e conferência dos arquivos de tela vêm do plugin de telas. Sem ele, esses arquivos abrem como texto comum.
- **Ajuda sem exemplos de produto:** os detalhes de cada produto ficam na ajuda dos plugins.
- **Pacote de plugins 3.0.4:** atualize o pacote de plugins junto com a IDE.

---

## 3.0.3

**Árvore de arquivos neutra e serviços sob pedido dos plugins.** Chega pela atualização automática.

- **Árvore neutra:** sem plugin, os projetos aparecem direto na aba Arquivos, sem grupos; os agrupamentos por área vêm dos plugins.
- **Serviços só quando precisam:** os serviços de apoio de um produto só sobem quando o plugin dele pede, e não mais a cada Play.
- **Pacote de plugins 3.0.3:** atualize o pacote de plugins junto com a IDE.

---

## 3.0.2

**Abertura mais leve, coloração incremental, atualização de plugins, painel de memória e Notas com arquivos.** Chega pela atualização automática.

- **Abertura mais leve:** as abas restauradas da sessão aparecem só com o nome e carregam o arquivo quando você clica nelas.
- **Coloração incremental:** ao digitar, só o trecho editado é recolorido, não o arquivo inteiro a cada tecla.
- **Atualização de plugins pela Loja:** a IDE avisa quando um plugin instalado tem versão nova na Loja da equipe e atualiza todos em um clique.
- **Painel de memória:** clique no "IDE xxx MB" do rodapé para ver o que ocupa memória (abas, índices, terminal, log, plugins) e liberar memória ou descarregar as abas paradas.
- **Notas com arquivos:** abra qualquer arquivo de texto, de qualquer extensão, nas Notas, salve com Ctrl+S ou use Salvar como para gravar qualquer aba em um arquivo.

---

## 3.0.1

**Menos memória, guias com tab e Notas mais largas.** Chega pela atualização automática.

- **Menos memória:** o terminal da aba Console só é criado quando você abre a aba, e a memória volta ao sistema também depois de 2 minutos sem uso com a janela na frente.
- **Guias de indentação com tab:** os arquivos indentados com tab (como boa parte dos .java) agora mostram as guias.
- **Notas mais largas:** arraste a borda esquerda do bloco de Notas para aumentá-lo; a largura fica salva.
- **Loja de plugins com link do Google Drive:** aceita o link do pacote de plugins (.zip) ou de um .jar e explica quando o link não pode ser lido.

---

## 3.0.0

**Só a IDE no instalador, com plugins à parte e download livre.**

- **Instalador mais enxuto:** o instalador e a atualização trazem só a IDE, sem plugins de produto e sem aplicações web embarcadas. Quem já tem plugins continua com eles; plugins novos são instalados em **Plugins > Gerenciar plugins > Instalar de arquivo**.
- **Aplicações encontradas no computador:** os plugins procuram as aplicações de que precisam nas pastas comuns e nos webapps do Tomcat, sem atrasar a abertura, e deixam escolher a pasta em **Configurações > Aplicações**.
- **Plugins completos:** cada plugin traz os seus textos e a sua ajuda em português, espanhol e inglês.
- **Node 10 sob demanda:** projetos Angular 7 ou anteriores recebem o Node 10 na primeira vez que precisam, sem pesar no instalador.
- **Download livre:** os instaladores para Windows, macOS e Linux são baixados direto pelo site, sem pedido por e-mail.
- **macOS e Linux na 3.0.0:** o `.dmg` do Mac com chip Apple e o pacote `.tar.gz` do Linux x64 voltam ao site, já na versão 3.0.0.

---

Quem já tem o Silo IDE instalado recebe as versões novas sozinho, ao abrir o programa ou em **Ajuda > Procurar atualizações**. A 1.2.2, a 1.2.3, a 1.2.4, a 1.2.5, a 1.3.0, a 1.3.1, a 1.3.2, a 1.3.3, a 1.3.4, a 1.3.5, a 2.0.1, a 2.0.2, a 2.0.3, a 2.1.0, a 2.1.1, a 2.2.0, a 2.2.1, a 2.2.2, a 2.3.0, a 2.4.0, a 2.5.0, a 2.5.1, a 2.5.2, a 2.5.3, a 2.5.4, a 2.6.0, a 2.6.1, a 3.0.1 e a 3.0.2 chegaram só pela atualização automática, para quem já tinha o Silo IDE instalado.

**Para macOS (chip Apple, macOS 11 ou mais novo):** instalador `.dmg` da 3.0.0, na página inicial em **Baixar para Mac**. As versões seguintes chegam sozinhas pela atualização automática.

**Para Linux (x64, com GTK 3):** pacote `.tar.gz` da 3.0.0, na página inicial em **Baixar para Linux**. Extraia com `tar xzf` e rode `./SiloIDE/silo-ide.sh`; o Java já vai dentro. As versões seguintes chegam sozinhas pela atualização automática.

---

## 2.6.1

**Plugins embutidos em arquivos separados.**

- **Plugins embutidos em arquivos separados:** cada plugin que já vem com a IDE agora é um arquivo próprio, fora do programa principal. Eles chegam pela atualização automática e continuam ligados por padrão; nada muda no uso.

---

## 2.6.0

**Plugins, paleta de comandos, revisão de código por linha, filtro no log, backup das configurações e muito mais.**

- **Plugins:** loja de plugins da equipe e Plugins > Gerenciar para ligar e desligar, com dependências entre plugins. Nada muda para quem já usa: o que existia continua ligado.
- **Navegação e editor:** paleta de comandos (Ctrl+Shift+P), sessões de trabalho, recentes com prévia (Ctrl+E), Ctrl+G, minimapa, guias de indentação, parênteses coloridos, dobrar código, templates, modo Zen, zoom, macros, ferramentas de linhas, comparar seleções e anotações por linha.
- **SQL e banco:** formatador de PL/SQL, Ctrl+clique em tabela e coluna para ir à definição, quem usa a coluna, objetos inválidos do schema e aviso dos dependentes antes de compilar.
- **Git:** desfazer o último commit ainda não enviado e revisar pull requests (GitHub) e merge requests (GitLab) com comentário por linha.
- **Log do Tomcat:** filtro de texto e cores por tipo de linha; a detecção de erro ficou bem mais rápida.
- **Visual:** abas coloridas e fixadas, densidade, ícones de status, barra de status, fonte por linguagem, temas da comunidade e editor de temas.
- **Outros:** Notas e terminal com abas, relatório semanal, SonarQube no menu do projeto, importar atalhos de outras IDEs, backup completo das configurações com backup automático diário e Primeiros passos para quem acabou de instalar.

---

## 2.5.4

**Novo logo e janela aparecendo mais cedo.**

- **Novo logo.**
- **Janela aparece mais cedo:** o terminal embutido do bloco Log agora é montado depois de a janela abrir, e não antes; até lá o bloco mostra o console comum.

---

## 2.5.3

**Abertura mais leve com muitos projetos.**

- **Abertura mais leve:** a árvore do bloco Arquivos não é mais redesenhada inteira a cada projeto que termina de ler o status do Git, e o menu do botão direito de cada arquivo só é montado quando você clica.

---

## 2.5.2

**Menos memória e Ctrl+Shift+R rápido.**

- **Menos memória:** os dicionários do corretor ortográfico e as contagens de uso acima dos métodos ocupam uma fração do espaço de antes.
- **Ctrl+Shift+R rápido com muitos projetos:** a busca de arquivos não trava mais a janela a cada letra; com centenas de milhares de arquivos, cada busca caiu de cerca de 2 segundos para poucos milissegundos.
- **Listas de arquivos liberadas:** as listas da busca rápida e do filtro do bloco Arquivos são descartadas depois de um tempo sem uso e remontadas quando você volta a buscar.

---

## 2.5.1

**Barra de rolagem nos avisos longos e Diff que não fica mais vazio.**

- **Barra de rolagem nas mensagens longas:** quando a checagem antes do push (ou qualquer outro aviso) traz muitos erros, a lista fica numa caixa com barra de rolagem e os botões, como o de enviar mesmo assim, ficam sempre visíveis.
- **Diff não fica mais vazio:** ao sair da subaba Diff de um arquivo, abrir o Diff de outro e voltar, o diff do primeiro aparece de novo, sem precisar passar pela subaba Código.

---

## 2.5.0

**Notas, Arquivos e Log que abrem ao passar o mouse, e as opções de layout juntas num menu.**

- **Notas ao passar o mouse:** basta parar o mouse sobre a faixa 📝 Notas para o bloco abrir, sem clicar; tirando o mouse de cima, ele se recolhe sozinho.
- **Arquivos como painel recolhível:** em Exibir > Layout, o bloco de projetos e arquivos vira uma faixa na borda esquerda que abre por cima do editor ao passar o mouse e se recolhe ao sair, deixando o editor com o espaço todo. Arraste a borda para mudar a largura. Desligado, fica como sempre foi.
- **Log como painel recolhível no rodapé:** também em Exibir > Layout, o bloco Log vira uma faixa horizontal acima do rodapé que abre de baixo para cima ao passar o mouse.
- **Exibir > Layout:** painéis recolhíveis, blocos em altura total, ícones, abas e Restaurar layout padrão ficam juntos num submenu.

---

## 2.4.0

**IA completando ao digitar, histórico da área de transferência, corretor ortográfico, perguntas ao banco em português e outros bancos de dados.**

- **IA completando enquanto você digita:** ao parar no fim de uma linha, a sugestão aparece em cinza depois do cursor. Tab aceita, Ctrl+→ aceita só a próxima palavra, Esc descarta e Alt+\ pede na hora. Liga e desliga em Código > Assistente de IA.
- **Histórico da área de transferência:** Ctrl+Shift+V (ou Editar > Histórico da área de transferência) mostra os últimos 40 textos copiados para colar de novo.
- **Corretor ortográfico em português, inglês e espanhol:** sublinha erros de digitação em comentários, textos, arquivos .properties e .md e na mensagem de commit, com sugestões no botão direito e um dicionário só seu.
- **Perguntar ao banco em português:** no Data Source, o botão 💬 transforma a pergunta em SQL usando as tabelas e os comentários do esquema. O SQL vai para o editor para você conferir antes de rodar.
- **Outros bancos além do Oracle:** PostgreSQL, SQL Server, MySQL e MariaDB nas conexões e no Data Source. A IDE baixa o driver JDBC quando falta.

---

## 2.3.0

**Revisão de merge request do GitLab com IA, menus organizados, Notas e links no log.**

- **Comentários do merge request (GitLab):** botão direito no projeto > Git > **Comentários do MR (GitLab)** lista o que o revisor pediu na branch atual, com arquivo, linha e o código ao lado. Dois cliques abrem o arquivo na linha; dá para responder e marcar como resolvido sem sair da IDE.
- **Onde corrigir (IA):** a IA lê todos os comentários a resolver e descreve quais arquivos e linhas mudar e o quê.
- **Corrigir com IA:** a IA propõe a correção de um comentário e mostra o diff para você aceitar ou recusar. Nada é commitado sozinho.
- **Aviso de comentários:** o Log avisa quando o merge request da branch tem comentários a resolver (ao abrir a IDE, depois de cada push e de 10 em 10 minutos).
- **Menus do botão direito organizados:** as opções ficam em submenus por assunto. No projeto: Git, Maven, Gradle, Jira e tarefas, Código, Celular e Aplicação. Nos arquivos: Novo, Copiar/colar/excluir, Histórico e Mostrar em. No editor: Navegar e buscar, Banco de dados, Refatorar, Depuração e Histórico.
- **Gradle no botão direito:** build, clean build, test, assemble, tasks ou as tarefas que quiser, nos projetos Gradle.
- **Ticket da branch:** Jira e tarefas > **Abrir o ticket da branch no navegador**.
- **Notas:** a faixa 📝 na borda direita abre um bloco de notas por cima dos painéis, na altura toda da janela, com lista de tarefas. Clique na bolinha para concluir e o texto fica riscado; clicar fora recolhe. Fica salvo sozinho.
- **Links no Log e no Console:** Ctrl+clique num endereço, como o link para criar o merge request que o GitLab mostra depois do push, abre no navegador padrão.

---

## 2.2.2

**Árvore da aba Arquivos expandindo de verdade ao abrir a IDE.**

- **Pastas e grupos que não abriam:** logo depois que a IDE subia, a setinha virava mas os itens só apareciam depois de trocar de aba e voltar. A correção da 2.2.1 não resolvia todos os casos; agora a árvore abre na hora.

---

## 2.2.1

**Correções na aba Arquivos e excluir arquivo ou pasta.**

- **Árvore que não expandia:** quando a IDE abria já na aba Arquivos, as pastas não expandiam até trocar de aba e voltar. Agora expandem direto.
- **Excluir pela árvore:** botão direito > **Excluir** ou a tecla Delete no que está selecionado. A IDE pede confirmação, apaga a pasta com tudo o que tem dentro e, quando o Windows permite, manda para a Lixeira. Depois, a seleção vai para o item seguinte ou o anterior.

---

## 2.2.0

**Uma aba só para arquivos, Git e o que sobe no Tomcat.**

- **Abas Subir e Git dentro da aba Arquivos:** no painel Projetos ficou só a aba **Arquivos**. Ao lado do nome de cada projeto aparecem a caixa para subir no Tomcat, a branch e a quantidade de alterações, e o botão direito no projeto traz pull, push, commit, troca de branch e as outras opções do Git junto com as de arquivos.
- **Alterações e Subir no Tomcat em cada projeto:** dentro do projeto, o nó **Alterações** lista os arquivos alterados (clique para ver o diff; o botão direito tem stage, commit, reverter e excluir) e o nó **Subir no Tomcat** mostra o que está escolhido e deixa marcar forms, reports e telas. O F5 relê as pastas e o status do Git de uma vez.

---

## 2.1.1

**Correção: a IDE não trava mais com vários avisos ao abrir.**

- **A IDE não trava mais ao abrir com vários avisos:** quando dois avisos da inicialização (novidades, atualização, painel do dia, branch atrasada, tickets do Jira...) apareciam um logo depois do outro, a janela principal podia ficar sem responder no Windows, e era preciso fechar a IDE pelo Gerenciador de Tarefas. Agora os avisos aparecem um de cada vez, só depois que o anterior fecha, e clicar na janela principal com um aviso aberto traz o aviso para a frente em vez de travar.

---

## 2.1.0

**Painel do dia, checklist antes do commit, histórico local e comparação com o banco.**

- **Memória fiel ao Gerenciador de Tarefas:** o rodapé mostra a memória do processo inteiro do Silo IDE (ex.: **IDE 412 MB**), o mesmo número da coluna Memória do Gerenciador de Tarefas (no Linux e no Mac, a memória residente). Antes ele mostrava só o heap Java (ex.: 84 MB), bem menor do que o Windows mostra. O heap, o limite `-Xmx` e o restante continuam na dica; a barrinha segue medindo o heap e fica vermelha a partir de 85% do limite.
- **Avisos da inicialização do seu jeito:** em **Arquivo > Configurações > Inicialização** você liga ou desliga cada aviso que aparece sozinho ao abrir a IDE (novidades, resumo do dia, sugestão de pull na branch atrasada, tickets do Jira, atualização disponível, arquivos não salvos, tour, verificação do ambiente e JDK 8). O que for desligado continua disponível pelo menu.
- **Comparar com o banco:** num arquivo .sql de package, procedure, function, trigger, type ou view, **Alt+F9** (ou o botão ⇄ no rodapé do editor, ou o botão direito) abre o diff lado a lado entre o que está compilado no banco da conexão ativa e o arquivo do repositório. Só aparece o que muda de verdade no código: dono, aspas e GRANTs não contam. Dá para trazer um bloco do banco para o arquivo com » e salvar ali mesmo, e o rodapé diz quantos objetos estão iguais, diferentes ou faltando no banco.
- **☀ Painel do dia:** ao abrir a IDE (uma vez por dia) e em **Ajuda > Painel do dia**, uma janela mostra os seus **tickets em andamento** (e os outros abertos para você), as **horas lançadas hoje** no Jira por ticket, com o botão **Lançar horas do dia**, as **branches abertas** de cada repositório (com commits fora da branch pai, quantos sem push e há quantos dias foram mexidas) e os **pull requests pendentes** no GitHub (revisões pedidas a você e os seus PRs abertos). Clique no ticket ou no PR para abrir no navegador. Substitui o antigo Resumo do dia; liga e desliga pela própria janela ou em Configurações > Inicialização.
- **Atualizar a partir da branch pai:** o aviso de branch atrasada não pede mais para atualizar sempre da develop. A IDE descobre de qual branch a sua saiu (a branch usada ao criá-la pela IDE, o histórico local do Git ou a branch remota mais próxima) e sugere o pull dela, dizendo como chegou nessa conclusão. Se errar, clique com o botão direito no projeto > **🌳 Branch pai...** e informe o pai do repositório (ex.: `release/2.5`); em branco, volta a descobrir sozinha. O Resumo do dia e a Linha do tempo da branch usam o mesmo pai.
- **Checklist antes do commit:** na aba **Stage**, ao clicar em Commit, a IDE confere antes se ficou **conflito de merge** sem resolver (ou marcador `<<<<<<<` no código), **debug esquecido** (`System.out`, `printStackTrace()`, `console.log`, `debugger`, `DBMS_OUTPUT.PUT_LINE`, import sem uso...), **arquivo novo esquecido** fora do commit (na mesma pasta ou citado no código), **alteração deixada de fora** de um arquivo que está no commit, e **compila e roda os testes rápidos** das classes alteradas. Se tudo passar, o commit sai direto. Se aparecer algo, uma janela lista os pontos (duplo clique abre o arquivo na linha) e você escolhe entre **Adicionar os esquecidos ao commit**, **Voltar e corrigir** ou **Commitar assim mesmo**; durante a compilação dá para **Commitar sem esperar**. O botão **☑ Checklist** da aba Stage liga e desliga o checklist e a compilação e roda o checklist sem commitar.
- **🕘 Histórico local como no IntelliJ:** a cada salvamento a IDE guarda uma versão do arquivo, mesmo que ela nunca vá para o Git, e também quando o arquivo muda fora da IDE (pull, checkout) e antes de desfazer ou apagar pela aba Git. Botão direito no editor ou num arquivo da aba Arquivos > **Histórico local...** mostra as versões com data, hora e motivo; clique numa para ver o diff novo (palavras destacadas, mapa, **»** para trazer só um bloco e 💾 para aplicar) ou use **Restaurar esta versão**. Dá para comparar com a versão anterior ou entre duas versões (Ctrl+clique), buscar um texto em todas as versões, **marcar uma versão com nome** antes de um refactoring e, no botão direito de uma pasta, **recuperar arquivos apagados**. Em **⚙ Configurar histórico** você liga ou desliga e define dias (padrão 30), versões por arquivo (60) e espaço máximo (200 MB).

---

## 2.0.3

**Quanto de memória a IDE está usando, diff como no IntelliJ e mais ajuda com o Jira.**

- **Rodapé:** mostra a memória do próprio Silo IDE (ex.: **IDE 412 de 1536 MB**) com uma barrinha que fica vermelha a partir de 85% do limite. Passe o mouse para ver heap usado e reservado, limite, memória fora do heap e threads; clique para liberar memória na hora (o Log diz quanto foi liberado). Tomcat, Node e Gradle continuam na aba **Memória**.
- **Diff como no IntelliJ:** dentro de um bloco alterado, as palavras que mudaram ficam num tom mais forte. Entre o HEAD e o arquivo local, uma faixa liga cada bloco ao seu par, e o botão **»** reverte só aquele bloco. Ao lado da barra de rolagem, um mapa mostra todas as alterações do arquivo, e o botão **␣** ignora espaços em branco ao comparar.
- **Clonar e instalar dependência fora do Nexus:** quando a compilação falha porque falta uma biblioteca que não está no Nexus nem na máquina, a IDE procura o repositório Git do projeto dono (no `<scm>` dos poms do repositório local do Maven, na URL usada da última vez e ao lado dos projetos já clonados) e pergunta se pode clonar. Se houver tag ou branch da versão pedida, clona nela; depois adiciona o projeto à lista, roda `mvn install` e compila de novo.
- **Avisos dos seus tickets:** com a IDE aberta, ela confere os seus tickets do Jira de tempos em tempos (padrão: a cada 5 minutos, em Conexão > Atualizar) e avisa quando chega um ticket novo para você ou quando um status muda. A lista **👤 Meus tickets** se atualiza sozinha.
- **Começar um ticket:** ao abrir um ticket pela busca, a branch com o nome dele já fica pronta, é só teclar Enter. Ao criar a branch, o card passa para Em andamento (dá para desmarcar).
- **🕘 Horas do dia:** sugere quanto lançar em cada ticket a partir dos seus commits do dia em todos os projetos, mostra o que já foi lançado, distribui um total como `8h` e lança tudo de uma vez.

---

## 2.0.2

**Vários tickets do Jira de uma vez.**

- **Tarefas (Jira):** cole vários tickets ou links juntos, separados por vírgula, espaço ou quebra de linha (ex.: `FATURCONV-58967, FATURCONV-58970`), e todos aparecem na lista; a barra de status diz quais não foram encontrados. A busca também aceita uma JQL, como `sprint in openSprints() AND assignee = currentUser()`.
- **Meus tickets:** a janela de Tarefas sempre abre com os seus tickets abertos, mesmo com um ticket copiado (ele fica no campo de busca), e o botão **👤 Meus tickets** volta para a sua lista.

---

## 2.0.1

**Projetos clonados aparecem na lista e telas sem reiniciar o Tomcat.**

- **Telas sem reiniciar o Tomcat:** ao salvar um Task.Config, Struct, Manager.Config, ValueSet ou texto de uma tela, a IDE recarrega só o módulo daquela tela, e não o Tomcat inteiro. Depois é só abrir a tela de novo no navegador.
- **F5 e Atualizar** na lista de projetos também procuram projetos novos nas pastas do repositório, como um projeto clonado fora da IDE.
- **Projeto que voltou:** um projeto da lista cuja pasta foi apagada e clonada de novo volta a aparecer sem reiniciar a IDE.
- **Clonar projeto** adiciona os projetos que estão em subpastas do repositório e avisa quando o git não consegue clonar.
- **Avisos** mostram o texto inteiro, em várias linhas, em vez de cortar com reticências.
- **Dependência fora do Nexus:** quando a compilação para porque falta uma biblioteca que não está no Nexus nem na máquina, o Log mostra quem pede essa versão e o nome certo do projeto a clonar, sem perder tempo compilando de novo com `-U`.
- **Abrir e arrastar arquivos:** **Arquivo > Abrir arquivo...** abre `.txt`, `.md` e qualquer arquivo de texto, mesmo fora dos projetos; arquivos arrastados do Explorer para a janela (ou soltos no atalho da IDE) abrem no editor.
- **Jira:** na janela de Tarefas, mude o status do card e lance horas (`1h 30m`, `45m`, `1:30`...) com o dia e o que foi feito.
- **Temas antigos:** temas de extensões instalados antes da 2.0 passam sozinhos para as cores novas, sem reinstalar.

---

## 2.0.0

**Temas novos e nomes novos nos textos.**

- **Temas:** em **Exibir > Tema** há três opções novas: **Grafite** (escuro em cinza neutro), **Daltonismo** (azul e laranja no lugar de verde e vermelho, inclusive nas cores de diferenças do Git) e **Seguir o sistema** (muda sozinho entre claro e escuro junto com o Windows ou o macOS).
- **Nomes:** textos, ajuda e documentação passam a usar nomes neutros, sem nomes de produtos de terceiros.
- **Temas de extensões:** as cores do visual ganharam nomes novos. Temas de extensões instalados antes da 2.0 precisam ser instalados de novo em **Exibir > Extensões**.

---

## 1.3.5

**Uma janela só e busca de arquivos que aguenta código colado.**

- **Uma única IDE aberta:** ao abrir o Silo IDE de novo, a janela que já está aberta vem para a frente, em vez de abrir uma segunda IDE.
- **Busca de arquivos:** colar código no campo de busca (com chaves, parênteses ou colchetes) não gera mais erro. Só `*` e `?` valem como curingas; o resto é texto. A mesma regra vale para a busca de nomes no editor e para o filtro de arquivos da busca em texto.

---

## 1.3.4

**Silo IDE para macOS e Git Bash no Console.**

- **macOS (chip Apple):** instalador `.dmg` e atualização automática. A janela usa a barra de título nativa do Mac, sem os botões do Windows (os ícones de configurações, ajuda e idioma ficam mais à direita), e os diálogos usam a moldura do sistema.
- **Terminal no Console:** no macOS e no Linux a lista de shells ganhou o **Terminal**, que abre o zsh ou o bash do sistema na pasta escolhida.
- **Git Bash no Windows:** o Console também encontra o Git Bash no Git que acompanha a IDE, quando o Git do computador não é encontrado.

## 1.3.3

**Breakpoint que não para agora explica o motivo.**

- **Diagnóstico no Console:** ao conectar e a cada classe carregada, o depurador confere os breakpoints e escreve no Console (linhas `[debug]`) por que um deles não vai parar: classe que ainda não carregou no servidor, linha sem código, fonte diferente do que está rodando ou classe compilada sem informação de linhas.
- **Linha sem código:** um breakpoint numa continuação de expressão ou anotação passa para a próxima linha com código, até 5 linhas abaixo, e o Console avisa qual.
- **Falha ao conectar:** o motivo também aparece no Console, e não só na barra da aba Debug.

## 1.3.2

**Navegação entre o Java e o PL/SQL, catálogos de extensões e barra mais limpa.**

- **Java para PL/SQL:** Ctrl+clique (ou F3) no nome da package ou procedure dentro de uma string de chamada, como `prepareCall("{call PKG_PEDIDO.CALCULA(?)}")`, abre o fonte já na procedure ou função. Nas classes Java que só repassam a chamada para o banco, **Alt+F3** vai direto para o PL/SQL.
- **De onde vem o fonte:** dos projetos de banco abertos no Silo IDE e, se não estiver neles, do banco conectado no Data Source.
- **PL/SQL para Java:** num arquivo de package, F3 ou Ctrl+clique vai à definição e **Ctrl+Shift+G** (**Usos no Java**) lista todas as classes que chamam aquela package ou procedure.
- **Extensões:** o campo **Catálogo** virou uma lista com o catálogo oficial do Silo IDE (temas e snippets publicados aqui no site) e os temas e snippets do VS Code do Open VSX, convertidos na instalação. Também dá para instalar um `.vsix` baixado.
- **Visual:** **Aplicar configuração em todos** e **Abrir no navegador** ficaram só com o ícone; o nome aparece ao parar o mouse.

## 1.3.1

**Push confiável, ajuda com arquivo preso no Maven, Jira e mais atalhos no dia a dia.**

- **Commit e push:** no primeiro push de uma branch o Silo IDE roda `git push --set-upstream origin <branch>` sozinho, confere a resposta do git e se a branch chegou mesmo no remoto. Se falhar, mostra a mensagem do git e o motivo provável em vez de dar o push como feito.
- **Maven:** quando o `mvn clean` falha com "Failed to delete" porque um jar da pasta `target` está em uso (por exemplo pelo Tomcat ainda rodando a versão anterior), o Silo IDE mostra quem segura o arquivo, pergunta se pode parar o Tomcat e encerrar esses processos e roda o Maven de novo.
- **Stack trace:** no Log e no Console, Ctrl+clique numa linha `at pacote.Classe.metodo(Arquivo.java:42)` abre o arquivo do projeto na linha.
- **Trocar de branch:** com arquivos alterados, o Silo IDE pergunta antes se guarda num stash e troca, leva as alterações ou cancela, e oferece restaurar quando você volta.
- **Jira:** em **Tarefas**, cole o ticket ou o link ou busque por texto; o Silo IDE mostra o resumo e o status, cria a branch com o nome do ticket e já começa a mensagem do commit com a chave.
- **Blame da linha:** o rodapé mostra quem alterou por último a linha do cursor, quando e a mensagem do commit.
- **Atualização:** o aviso de versão nova mostra as novidades dela antes de instalar.
- **Visual:** ícones de configurações e ajuda do topo redesenhados, acompanhando o tema.

## 1.3.0

**Suporte a Kotlin e Android para apps mobile.**

- **Kotlin:** realce próprio, autocompletar com as funções, classes e constantes do projeto, os componentes e modifiers do Compose (o `import` entra sozinho) e os recursos `R.string`, `R.color`, `R.drawable`...
- **XML do Android:** layouts e manifesto sugerem views, atributos `android:`, valores como `match_parent` e os recursos `@string/`, `@color/` e `@drawable/` do projeto.
- **Navegação:** Ctrl+clique leva à declaração da função Kotlin ou do recurso no `strings.xml`, e Ctrl+O mostra a estrutura do arquivo Kotlin.

## 1.2.5

**Apps Spring Boot abrem pelo Tomcat mesmo quando ele roda em Java 8.**

- **Sem erro 500 de versão do Java:** com um projeto em Java 8 e um app Spring Boot selecionados juntos, abrir o app pelo endereço do Tomcat dava erro 500 (UnsupportedClassVersionError). O proxy que a IDE coloca no Tomcat agora é compilado para Java 8 e funciona em qualquer versão do Java.

## 1.2.4

**Iniciar o Tomcat confere o webapp antes de pular o build.**

- **Sem ClassNotFoundException por build incompleto:** ao subir o Tomcat, a IDE confere se os listeners, filtros e servlets do `web.xml` existem nas classes ou nos jars do `WEB-INF/lib`. Se faltar algum (build interrompido, feito pela metade ou com jars apagados), compila o projeto de novo em vez de pular o build, e o log diz qual classe falta e em qual pasta.

## 1.2.3

**Rodar no Android em um clique e salvar já atualiza o módulo publicado.**

- **Rodar no Android em um clique:** a IDE resolve o Java 17, o Android SDK e a plataforma do projeto, abre o emulador, compila, instala e abre o app, mostrando cada etapa.
- **Salvar e ver na hora:** salvar uma tela (ou outro `.xml`, `.properties`, `.js`) já atualiza o módulo publicado, sem publicar de novo.

## 1.2.2

**Simulador de celular, projetos em subpastas, Data Source mais compacto e mais 6 novidades.**

- **Simulador de celular:** projetos Flutter, Expo, React Native, Ionic e Compose Multiplatform rodam numa janela com iPhone, Pixel, Galaxy ou iPad, com girar, voltar e recarregar. O botão 📱 abre o Tomcat local no tamanho do celular.
- **Instalação em um clique:** o simulador instala o que falta (Android SDK, emulador, aparelho virtual, JDK 17, Node.js e Flutter) na pasta do usuário, sem Android Studio e sem administrador; o 🤖 roda o app no emulador do Android.
- **Projetos em subpastas:** escanear e adicionar acham os projetos com `pom.xml` ou Gradle dentro de outras pastas, com a profundidade escolhida para cada pasta raiz.
- **Data Source mais compacto:** barra só com ícones e o resto no menu 🧰.
- **INSERT, UPDATE e MERGE:** gerados no script a partir do resultado, como no SQL Developer, usando a chave primária da tabela.
- **Fixar e comparar resultados:** 📌 guarda o resultado numa aba e dois resultados fixados podem ser comparados lado a lado, com as diferenças destacadas.
- **Visualizar Markdown:** arquivos `.md` têm a aba Visualizar, com as cores do tema.
- **Iniciar, Depurar ou Publicar** num só combo com o botão ▶, e barra de progresso enquanto o Tomcat sobe.
- **Histórico de busca** na Busca e no Localizar, guardado entre reinícios.
- **Correções:** erro ao clicar no editor, margem de breakpoints sumindo em algumas resoluções, dicas piscando, paleta de Componentes sem tradução e logo sem nitidez.

## 1.2.1

**Correções: diff de arquivos grandes, scripts com BOM e relatórios de erro.**

- **Diff sem travar:** comparar arquivos grandes não estoura mais a memória nem congela a tela.
- **Scripts com BOM:** compilar e validar no banco funciona com scripts salvos com BOM (antes dava ORA-00911).
- **Relatórios de erro:** o envio automático por e-mail volta a funcionar e não se perde mais nas atualizações.

## 1.2.0

**Breakpoints com condição e logpoint, terminal de verdade no Console, depurador PL/SQL e mais 13 novidades.**

- **Breakpoints mais espertos:** condição, contagem de passagens, logpoint (escreve no Log sem parar) e breakpoint de exceção.
- **Valores na linha:** parado no depurador, o editor mostra o valor das variáveis ao fim de cada linha.
- **Nada se perde:** salvamento automático (Arquivo > Salvamento automático) e recuperação dos arquivos não salvos depois de uma queda.
- **Buscar ação** (`Ctrl+3`): qualquer comando dos menus pelo nome ou pelas iniciais.
- **Editor dividido** (`Ctrl+Alt+\`), **trilha pacote › classe › método** com cabeçalho fixo e **contagem de referências** em cada classe e método.
- **Revisão do diff pela IA:** 🔍 Revisar com IA no Stage / Commit aponta problemas antes do commit.
- **Rebase interativo visual** (botão direito no projeto): squash, fixup, reordenar, editar mensagem e descartar commits.
- **Data Source > 🧰:** painel de migrações Flyway e Liquibase e depurador PL/SQL.
- **Análise estática** (botão direito no projeto Maven): Checkstyle, PMD e SonarQube, com marcação no editor.
- **Terminal de verdade no Console:** cores, Tab, setas e programas interativos como `claude` e `vim`.
- **Correção:** Ctrl+C, Ctrl+X e Ctrl+V em todos os editores usam só texto puro e não dão mais erro no Java 25.

## 1.1.0-RC

**Renomear em todo o projeto, vários cursores, monitor de SQL e mais 7 novidades.**

- **Renomear em todo o projeto (Shift+F6):** classe, método ou campo em todos os arquivos do módulo, com prévia e escolha do que aplicar.
- **Histórico local:** botão direito no arquivo aberto mostra as versões salvas nos últimos 30 dias, com comparação lado a lado e restauração, mesmo fora do Git.
- **Stash e cherry-pick** no botão direito do projeto, junto com o painel **TODO e FIXME** com todas as pendências do código.
- **Marcadores:** Ctrl+Alt+B marca a linha, Ctrl+Alt+N e Ctrl+Alt+Shift+N andam entre eles e Ctrl+Alt+Shift+B lista todos.
- **Vários cursores:** Alt+clique, Alt+J para a próxima ocorrência e Alt+Shift+A para seleção em coluna.
- **Mensagem de commit pela IA:** o botão ✨ **Sugerir mensagem** escreve a mensagem a partir das mudanças preparadas.
- **Data Source > 🧰:** diagrama das tabelas com exportação em PNG, massa de dados de teste (CPF e CNPJ válidos) e monitor de SQL que avisa sobre consultas N+1 e lentas.
- **Arquivo faltando no classpath:** o Log diz qual arquivo de configuração falta e onde colocá-lo.
- **Desempenho:** mais rápido para digitar em arquivos grandes e com menos uso de memória no Log.

## 1.0.6-RC

**Assistente de IA, Docker, revisão de pull request, Linux e macOS e mais 20 novidades.**

- **Assistente de IA no editor:** explica erros, sugere correções, gera testes e responde perguntas sobre o código aberto, com a sua própria chave da Anthropic.
- **Comparar esquemas de banco:** compara tabelas, colunas, índices e PL/SQL de duas conexões e gera o script de diferença.
- **Docker Compose:** sobe, para, reinicia e derruba os serviços do projeto, com os logs, num clique.
- **Pull requests do GitHub dentro da IDE:** arquivos com diff, CI e conversa; comente, aprove ou peça mudanças sem sair do editor.
- **Gravação da depuração:** cada parada guarda pilha e variáveis num arquivo que o colega abre e percorre.
- **Profiler leve:** CPU por método e memória por classe da aplicação no ar, sem reiniciar.
- **Pareamento:** o colega acompanha seu editor pelo navegador, em tempo real.
- **Extensões:** temas e snippets de um catálogo ou de um arquivo `.zip`.
- **Linux e macOS:** pacote com Java embarcado.
- **Snippets e modelos da equipe:** um arquivo no projeto, versionado no Git, soma os snippets da equipe aos seus, com variáveis perguntadas na hora. Botão direito numa pasta > **Novo a partir de modelo** cria controller, service, DAO ou tela com o pacote certo.
- **Perfis de execução no WildFly:** a IDE cria o datasource Oracle e os módulos no `standalone.xml` do projeto e permite escolher outro arquivo de configuração.
- **Gerar teste JUnit:** cria a classe de teste com um teste por método público e mocks dos campos injetados (JUnit 5 ou 4 e Mockito).
- **Cobertura de testes no editor:** as linhas aparecem em verde (coberta), amarelo (parcial) e vermelho (sem teste), com o percentual do arquivo na barra de status.
- **Formatador e lint de SQL da equipe:** estilo do Formatar SQL, tamanho máximo de linha e regras próprias, avisadas ao salvar.
- **Painel de logs:** busca por nível, classe e horário nos logs antigos e alertas quando uma linha nova combina com um padrão.
- **Saúde das dependências:** versões mais novas no Maven Central e vulnerabilidades conhecidas, com a gravidade e a versão que corrige.
- **Tarefas do Jira, Azure Boards ou GitHub Issues:** lista seus cards, cria a branch pelo card e o commit já começa com a chave.
- **Canal de atualização:** Estável ou Beta, e **Voltar para a versão anterior** com um clique.
- **Perfil de equipe por link:** cada pessoa cola o link uma vez e as configurações da equipe chegam sozinhas.
- **Estatísticas de uso anônimas e opcionais**, com **Ver o que é enviado**.
- **Ajuda > O que mudou:** as notas de todas as versões, no idioma da IDE, com seletor de versão.
- **Correções:** detecção do JDK 8 sem erro quando não há JDK 8 instalado; blocos PL/SQL que começam com comentário voltam a rodar como PL/SQL; uma falha passageira ao ler uma senha guardada não a deixa mais vazia.

## 1.0.5-RC

**Instalador mais leve e ícone novo em todo lugar.**

- **Instalador 30% menor (226 MB):** componentes auxiliares que nem todos usam saíram do pacote, e o download ficou mais rápido.
- **Ícone novo na barra de tarefas e no menu Iniciar:** os atalhos fixados passam a mostrar a logo atual, sem a imagem antiga guardada pelo Windows.

## 1.0.4-RC

**Logo nova e cinco melhorias pedidas pelos usuários.**

- **Logo nova:** contorno de silo com o símbolo de prompt `>` num círculo em degradê verde-azulado, também na tela de abertura e no ícone.
- **Ajuda > Baixar WildFly:** baixa o WildFly 35.0.1, confere a integridade do arquivo e deixa tudo pronto para os projetos WAR.
- **Classe não encontrada no Tomcat da IDE:** quando um módulo dá `ClassNotFoundException`, a IDE lê a pilha de erro, descobre o projeto e coloca a dependência que falta no `pom.xml` dele.
- **Atalho das validações no rodapé:** um clique liga ou desliga as boas práticas e o Validador de banco de dados.
- **Tempo de cada módulo no build:** depois de um build com vários módulos, o Log mostra os mais lentos primeiro, com o tempo e a porcentagem de cada um.
- **Exportar e importar configurações:** em **Arquivo**, leve todas as suas configurações para outra máquina num arquivo `.siloide-config`, sem senhas nem tokens.

## 1.0.3-RC

**WildFly, validações configuráveis e correção automática de dependências.**

- **Suba todos os seus projetos juntos em um único servidor:** o novo lema do Silo IDE.
- **WildFly por projeto:** projetos WAR escolhem em **Configurar aplicação > Como subir**: **Processo próprio**, **Tomcat da IDE** ou **WildFly**. A escolha fica guardada por projeto, e a IDE gera o WAR e faz o deploy numa pasta separada para cada projeto, na porta 8180.
- **Novo modelo de projeto: Java web (WAR para WildFly)**, com Jakarta EE 10 e um servlet de exemplo.
- **Arquivo > Configurações > Validações:** liga e desliga as boas práticas de desenvolvimento e o **Validador de banco de dados**, com o endereço do validador.
- **Classe não encontrada:** quando o build falha com `package ... does not exist`, ou uma aplicação dá `ClassNotFoundException` ou `NoClassDefFoundError`, a IDE procura a classe no repositório Maven local e nos projetos clonados, adiciona a dependência no `pom.xml` e compila de novo. No editor, **Ctrl+1** sobre um `import` com erro faz o mesmo.
- **Log:** a barra de rolagem acompanha as últimas linhas. Se você sobe para ler, o Log fica parado até você voltar ao fim.

## 1.0.2-RC

**Relatórios por e-mail e Log mais fácil de usar.**

- **Relatórios de erro por e-mail já configurados no instalador:** um clique em **Ajuda > Reportar erro ou sugestão** envia o relatório com o diagnóstico.
- **Sem aviso desnecessário:** sem e-mail configurado, o aviso de registro do computador não aparece mais.
- **Selecionar texto no Log:** enquanto houver texto selecionado, as linhas novas esperam e a seleção não se perde.

## 1.0.1-RC

**Atualização automática.**

- **O Silo IDE se atualiza sozinho:** ao abrir, ele confere se há versão nova e baixa só o que mudou. Os pacotes são assinados digitalmente pela Silo Tecnologia, e o programa recusa qualquer pacote sem essa assinatura.

## 1.0.0-RC

**Primeira versão do Silo IDE: editor, Git, banco e servidores em um lugar.**

**Projetos e servidores**
- Lista de projetos por área, escolha do que subir e perfis de trabalho.
- Tomcat embutido com os módulos escolhidos, publicação sem cópia, porta de depuração e troca de classes a quente.
- Serviços Angular, Spring Boot, Gradle e Java (Maven) em paralelo ao Tomcat, cada um com o JDK que pede.
- Logs com filtros por origem, só problemas e agrupamento de erros repetidos.

**Editor**
- Java, TypeScript, HTML, SQL e XML, com compilação ao salvar, completar código, navegar, refatorar e dobras.
- Correções rápidas (**Ctrl+1**), organizar imports, formatar e dicas de parâmetros.
- Templates Angular com sugestões de componentes, atributos, pipes e avisos de membros inexistentes.
- Validação de XML ao salvar e boas práticas de desenvolvimento no código novo.
- Designer visual de telas e Task Outline, que alteram todos os arquivos da tela, com textos em todos os idiomas.

**Banco de dados**
- Console SQL com binds, plano de execução, comparação entre bancos, histórico e exportação para Excel.
- Blocos PL/SQL com SQLCODE, SQLERRM, a linha do erro e DBMS_OUTPUT.

**Git**
- Alterações, diff, stage e commit, branches, linha do tempo e conferência antes do push.

**Build**
- Maven com ordem entre projetos e resolução automática de dependências entre eles.
- Build só do que mudou, histórico de builds com aviso de lentidão e erro de compilação aberto na linha.

**Java**
- A IDE roda no Java 25, e cada projeto usa o Java 8 a 25 que declara.
- Instalação de JDKs (Temurin 8, 11, 17, 21 e 25) pelo próprio programa, com conferência de integridade.

**Novos projetos**
- **Arquivo > Novo projeto** cria projetos Java, Spring Boot, Python, Node, Vue, React e Angular e baixa as bibliotecas.

**Suporte**
- Saúde do ambiente, pacote de diagnóstico, detecção de travamentos e relatório de erros.
- Ajuda completa em português, espanhol e inglês, e um tour para quem está chegando.
- Temas Claro, Escuro e Alto contraste.
