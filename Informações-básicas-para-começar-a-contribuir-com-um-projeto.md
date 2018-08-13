Nessa seção, será detalhado o modelo de desenvolvimento de seis projetos diferentes: Marp, Blender, PyCharm, Lua, VSCode e node.js. Com isso, pode-se analisar as semelhanças e diferenças entre distintos projetos colaborativos de software.

## Marp

Marp é um software para se criar apresentações utilizando Markdown. Seu código fonte está disponível no Github e sua licença código é MIT.

Não há documentação específica, apenas alguns exemplos base para os usuários no [site](https://yhatt.github.io/marp/).

Por não apresentar documentação, o projeto não parece ser simples de modificar. No entanto, ele é desenvolvido em cima do framework Electro, portanto, pode ser uma facilidade para aqueles que já tem familiaridade com o projeto.

Há um roadmap do projeto na Wiki do github. O dono do projeto já disse que não aceitará contribuições externas, mesmo assim são feitas sugestões através dos Pull Requests. O projeto é comandado por um desenvolvedor japonês chamdao Yuki Hattori, as decisões são tomadas por ele e somente ele contribui para o projeto.

Mesmo sendo o único contribuidor do projeto, são aceitos reports de erros e sugestões utilizando os issues do github e pull requests.

Não há meios simples de contribuir financeiramente com o projeto, e também não há empresas que patrocinam desenvolvedores.

## Blender

Blender, ou blender3d, é um programa open-source desenvolvido pela Blender Foundation que realiza, por exemplo, modelagem, animação, edição de vídeo ou de jogos.

Seu [código fonte](https://git.blender.org/blender.git) está disponível sob a licença GNU General Public License, que garante ao usuário o direito de rodar, estudar, compartilhar e modificar o programa.

O projeto é bem [documentado](https://wiki.blender.org/wiki/Main_Page), incluindo instruções claras para a compilação em diversas plataformas Linux, em MacOS e em Windows, e orientações de estilo de código, estruturação de arquivos, e como contribuir com suas modificações.

Existem projetos que serão incorporados ao Blender ainda neste ano, de acordo com a empresa, como o [Eevee](https://code.blender.org/2017/03/eevee-roadmap/), uma ferramenta de renderização de alto nível com foco na indústria de jogos.

Contribuições externas são aceitas através de _Patches_, arquivos de texto que contém as principais diferenças entre o código antigo e o que foi desenvolvido pelo contribuidor, e serão aceitos ou não pelos desenvolvedores da empresa. Caso o usuário deseje trabalhar em algo maior, como uma nova _feature_, recomenda-se entrar em contato com os desenvolvedores da área em que se quer trabalhar, a fim de verificar se a modificação ou adição é realmente necessária ou desejada pela empresa, e como proceder com ela. Os desenvolvedores podem ser encontrados via IRC sob a _#blendercoders_ e no site da empresa é possível consultar o nome dos responsáveis por cada área.

Empresas como a AMD e a Valve são citadas como algumas das principais patrocinadoras do programa, e o destino dos [fundos arrecadados](https://www.blender.org/foundation/development-fund/) pelo projeto é detalhadamente explicado, indo, em sua maioria, para quem contribui em grandes partes com o projeto.

## PyCharm
A IDE PyCharm, desenvolvida pela JetBrains, é uma plataforma para desenvolvimento de sistemas em Python, disponibilizando ferramentas como suporte para frameworks, debugger e criação e visualização de banco de dados. Possui duas versões, <b>PyCharm Professional Edition</b> e <b>PyCharm Community Edition</b>. É possível contribuir com a versão <i>Community</i> mas não necessariamente as modificações serão realizadas na versão <i>Professional</i>.

Para os desenvolvedores que gostariam de fazer parte da comunidade e contribuir com o projeto, a JetBrains disponibiliza uma documentação e especificação com as regras e diretrizes a serem seguidas para que a contribuição seja aceita. A página [Contributing to IntelliJ Project](https://www.jetbrains.org/display/IJOS/Contribute) apresenta na seção Contribute Code as ações a serem tomadas pelo desenvolvedor antes que este possa de fato enviar adições ou modificações ao projeto.

Existem duas maneiras de contribuir com código: envio de patches, para consertar bugs específicos detalhados na [IntelliJ's YouTrack bug database](https://youtrack.jetbrains.net/issues/IDEA) ou desenvolvimento de plugins para a plataforma, seguindo a [documentação oficial](https://www.jetbrains.org/display/IJOS/Writing+Plug-ins). Para enviar patches, o desenvolvedor deve primeiramente assinar um acordo de contribuição, disponibilizado pela JetBrains [nesta página](www.jetbrains.com/agreements/cla/). 
Uma vez aceito, o desenvolvedor pode começar a realizar as modficações desejadas no código localizado no [repositório oficial do projeto](https://github.com/JetBrains/intellij-community/tree/master/python), no GitHub, seguindo o [guia de código](https://www.jetbrains.org/display/IJOS/IntelliJ+Coding+Guidelines). Ao enviar uma modificação, esta será analisada por um desenvolvedor interno da empresa e, se aceita, incorporada à próxima versão do software. Toda e qualquer modificação é propriedade da JetBrains, como especificado no acordo supracitado. A produção de plugins é mais simples e não exige a assinatura do acordo. As contribuições são totalmente voluntárias, sem nenhum tipo de recompensa ou patrocínio. Porém é possível se tornar um desenvolvedor oficial com acesso direto ao projeto caso o desenvolvedor tenha um histórico de boas contribuições.

Para ambas as formas de contribuição, a empresa disponibiliza extensa documentação e suporte, bem como tutoriais e dicas de como testar e compilar as modificações realizadas pelo desenvolvedor antes de serem enviadas (por meio de Pull Requests no Github) ao repositório remoto. Existe também o fórum da JetBrains, com uma [seção dedicada ao PyCharm](https://intellij-support.jetbrains.com/hc/en-us/community/topics/200379535-PyCharm), para discussões e dúvidas entre os desenvolvedores. Assim como o PyCharm, a empresa disponibiliza diversas outras ferramentas para outras finalidades e linguagens, a maioria com versões livres, que também pode ser modificadas.

## Lua

Lua é uma linguagem de programação desenvolvida por um time que consiste 
Roberto Ierusalimschy, Waldemar Celes e Luiz Henrique de Figueiredo com o principal intuito de ser leve. Ela é patrocinada pela puc-rio mas também recebe doações de usuários. O time não aceita contribuições de código exteriores porém a comunidade fez várias adições que não são suportadas oficialmente  já que o código é open source e é fácil de ser compilado com um compilador de C.

## VsCode

VSCode é um editor de código fonte gratuito, desenvolvido pela Microsoft sendo "free and open-source", ou seja pode ser classificado em ambos, free software e open-source software. Seu código é mantido no GitHub (https://github.com/Microsoft/vscode), podendo ser editado, melhorado por quaisquer contribuidores por meio de "Pull Requests" ao serem aprovados pela equipe (selecionada pela Microsoft). Vale lembrar que ao enviar um PR você precisa aceitar um termo de que o seu trabalho, vulgo o código produzido, basicamente dizendo que você será considerado contribuidor pela sua parte do trabalho.
Existe não apenas um roadmap público mas também um conjunto de páginas dedicadas a Project Management no GitHub (https://github.com/Microsoft/vscode/wiki/Roadmap), parece bastante organizado com várias secções detalhadas.
Existe uma secção no GitHub dedicada aos issues a serem resolvidos (https://github.com/Microsoft/vscode/issues) no qual contribuidores externos podem criar novas issues, que poderão ser resolvidas por quaisquer usuários, ou fechadas, recebendo auxilio da equipe da Microsoft. Todos os membros participantes e contribuintes para o projeto podem ser encontrados na aba de contribuintes do repositório (https://github.com/Microsoft/vscode/graphs/contributors).
O projeto VSCode é licenciado sob a licença MIT. Como indica o nome, a licença foi desenvolvida pelo MIT. Sendo uma licença bastante liberal ela basicamente permite que o usuário copie, modifique, distribua, venda etc, ou seja, faça muitas coisas com o software.
O desenvolvedor fornece no próprio GitHub guias bastante compreensíveis (https://github.com/Microsoft/vscode/wiki/How-to-Contribute), com tutoriais de ambientação, instalação de software necessário para compilar, rodar e debugar.
Basicamente quem mantém e é responsável pela administração geral do VSCode é a Microsoft, recrutando as pessoas que liderarão o projeto e investindo nele.

## Nodejs

Node.js é um interpretador de código javascript usado para desenvolver webpages dinâmicas em servidores, usando assim javascript fora do web browser.
Possui o código aberto e seu código pode ser encontrado no Github (https://github.com/nodejs/node) na qual a licença adotada é a licença do MIT.
Sua documentação está disponível no arquivo Readme do github e é bem completa sendo assim, fácil de ser estudado.
Como sua documentação é bem estruturada e descritiva e seus arquivos estão bem organizados o node.js acaba sendo uma linguágem fácil de ser executada e modificada. seu código disponível no github também é muito bem comentado, sendo fácil assim de identificar e entender as funções do código.
O projeto é comandado pelo node.js foundation que toma conta do desenvolvimento do código e disponibilização dele para o público.

Não há um roadmap divulgados em seus sites. Mas a fundação mantém uma página de novidades e notícias sobre o node.js além de promover conferências todo ano para apresentar novidades e divulgar o sistema para o público.

Contribuições externas são aceitas por meio de pull requests no github, na qual a equipe de desenvolvimento é encarregada de aceita-los ou não.
Os membros do projeto são encontrados na documentação do github assim como seus emails para contato.

O projeto arrecada doações de empresas grandes que utilizam o sistema, como IBM, Google, Intel, Microsoft e muitos outros. Não há uma declaração da fundação de como esse dinheiro é gasto, provavelmente deve ser gasto no desenvolvimento de melhorias para o framework.