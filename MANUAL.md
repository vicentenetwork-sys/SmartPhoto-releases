# Manual do SmartPhoto

O SmartPhoto organiza as suas fotos e vídeos no seu próprio PC: importa de cartões, celulares e pastas, separa tudo em pastas por data, encontra fotos por lugar, câmera, tags e pessoas, reconhece rostos e encontra cães, gatos e outros animais. As fotos ficam no seu PC e não precisa de internet: só vão para a nuvem se você ligar a cópia no OneDrive, e vão criptografadas. Você usa pelo navegador do PC e também pelo celular, em casa ou de fora, sempre com usuário e senha.

Este manual vale para a versão 2.6.0. Dentro do app, ele fica em **Ajuda**, no menu da esquerda, e o botão **?** ao lado do título de cada tela abre a parte certa.

## Primeiros passos

### O que você precisa

- Um PC com Windows 10 ou 11.
- Um disco interno com espaço para as fotos. Evite o OneDrive e pastas de rede para a biblioteca: o banco de dados do SmartPhoto não gosta de ser sincronizado.
- Para fotos HEIC (iPhone) e vídeos HEVC: as extensões gratuitas **Extensões de Imagem HEIF** e **Extensões de Vídeo HEVC** da Microsoft Store. Sem elas as fotos são importadas, mas as miniaturas só aparecem depois de instalar.

### Abrir o SmartPhoto

1. Descompacte a pasta do SmartPhoto num lugar onde você possa gravar, por exemplo `C:\SmartPhoto`. Não use "Arquivos de Programas".
2. Abra o **SmartPhoto.exe**.
3. O SmartPhoto abre no navegador e fica com um ícone ao lado do relógio do Windows (bandeja).

Para abrir de novo depois, dê dois cliques no ícone da bandeja ou abra o **SmartPhoto.exe** outra vez. Para fechar, clique com o botão direito no ícone e escolha **Encerrar**.

### Criar o seu acesso

Desde a versão 2.0.0 o SmartPhoto pede usuário e senha, também no PC. Na primeira vez (ou na primeira vez depois de atualizar), o PC mostra a tela **Crie seu acesso**:

![Tela Crie seu acesso](img/criar-acesso.png)

1. Escolha um **usuário** (letras minúsculas, sem espaços, por exemplo `reginaldo`) e o seu **nome**.
2. Escolha uma **senha** de pelo menos 10 caracteres. Uma frase curta é fácil de lembrar e difícil de adivinhar.
3. O SmartPhoto mostra a **chave de recuperação**. Guarde-a (copie, baixe ou imprima): é com ela que você define uma senha nova se esquecer a sua. Para continuar, digite o trecho que a tela pede.

Esse primeiro usuário é o **administrador**. Veja Segurança e acesso para o autenticador (2FA), a digital, outros usuários e o acesso de fora de casa.

### Escolher a pasta da biblioteca

Na primeira vez, depois de criar o acesso, aparece a tela **Bem-vindo ao SmartPhoto**.

1. À esquerda, clique na unidade (por exemplo, o disco `D:`).
2. À direita, entre na pasta onde a biblioteca vai ficar. Para criar uma pasta nova, use **Nova pasta**.
3. Confira a linha **Pasta escolhida** embaixo e clique em **Criar biblioteca**.

![Tela de boas-vindas com o seletor de pastas](img/primeira-execucao.png)

As fotos que você importar serão copiadas para essa pasta e organizadas em subpastas por ano, mês, dia e álbum. O SmartPhoto guarda o banco de dados, as miniaturas e os rostos numa subpasta oculta chamada `.smartphoto`.

> Dica: se você já organiza fotos numa pasta e não quer que nada seja copiado nem movido, crie a biblioteca numa pasta vazia e depois use **Adotar pasta** (veja Importar fotos › Adotar uma pasta que você já organiza).

### Conhecer a tela

- **Menu da esquerda:** Biblioteca, Entrada (com a quantidade de fotos esperando), Pessoas, Animais, Tags, Álbuns, Locais, Pastas, Duplicadas e Lixeira; depois Enviar fotos, Liberar espaço (só no celular), Configurações, Ajuda e Sobre. Embaixo fica o seu nome, com **Segurança**, **Bloquear agora** e **Sair**. Em telas estreitas, o menu abre pelo botão de três tracinhos no topo.
- **Caixa de busca** no topo: digite e tecle Enter (por exemplo, "praia 2025").
- **Importar**, no canto de cima à direita, para trazer fotos de uma pasta, cartão ou pendrive. As do celular vão por **Enviar fotos**, no próprio celular.
- **Tarefas em segundo plano:** depois de importar, o SmartPhoto gera miniaturas, encontra cidades, analisa rostos e procura animais. Enquanto isso, aparece no topo um aviso como "Gerando miniaturas · 120". Veja Importar fotos › Acompanhar as tarefas em segundo plano.
- Uma bolinha vermelha em **Configurações** avisa que há versão nova.

## Importar fotos

### Importar de um cartão, pendrive ou pasta

1. Clique em **Importar**, no topo.
2. Em **De onde vêm as fotos**, escolha a pasta. Um cartão de memória ou um pendrive aparece como uma unidade na lista da esquerda; nos cartões de câmera, procure a pasta `DCIM`.
3. Se quiser, preencha **Tags para este lote** (marcam as fotos para a busca, por exemplo "Praia") e **Álbum (opcional)** (escolha um álbum ou digite um nome novo).
4. Para pular a Entrada, marque **Direto para a biblioteca**. Sem marcar, as fotos esperam na **Entrada** até você aprovar (veja Entrada).
5. Clique em **Analisar**.
6. Confira a **prévia**: quantos arquivos são novos, quantos são duplicados (serão pulados) e a árvore **Para onde vão**, com as pastas que serão criadas.
7. Clique em **Importar N arquivos**. Ou em **Descartar**, se mudou de ideia.

![Prévia da importação com os totais e as pastas de destino](img/importar-previa.png)

Durante a cópia, cada arquivo é conferido. Você pode clicar em **Parar** e depois em **Continuar**, mesmo que o PC tenha desligado no meio. No fim aparece **Importação concluída**, com os botões **Importar mais**, **Abrir a Entrada** (ou **Ver na biblioteca**, nas que foram direto) e **Revisar as fotos**.

> **Celular ligado pelo cabo:** o Windows não dá uma letra de unidade ao celular, por isso ele não aparece na lista. Use **Enviar fotos** no próprio celular (veja Celular › Enviar fotos pelo celular) ou copie antes as fotos para uma pasta do PC pelo Windows Explorer e importe essa pasta.

> Os originais nunca são alterados: o SmartPhoto só copia. Fotos que já estão na biblioteca são reconhecidas pelo conteúdo e puladas, mesmo com outro nome.

### Revisar as fotos importadas

A revisão mostra em tela cheia, uma por vez, só as fotos e vídeos que entraram naquela importação, na ordem em que foram tirados. Serve também para o que veio do celular.

> Esta parte vale para as fotos que foram **direto para a biblioteca**. Nas que esperam na Entrada, a tela e as teclas são as mesmas, mas **Fica** aprova a foto: veja Entrada › Revisar em tela cheia.

1. No fim da importação (ou do envio pelo celular), clique em **Revisar as fotos**. Se você saiu dali, use o aviso da **Biblioteca**, que aparece por três dias para a última importação.
2. Decida cada foto pelos botões ou pelo teclado:
   - **Fica** (**→**): a foto continua na biblioteca e passa para a próxima.
   - **Lixeira** (**X** ou **Delete**): vai para a lixeira na hora, sem perguntar, e passa para a próxima.
   - **Favorita** (**F**): marca o coração.
   - **Desfazer** (**Z**): desfaz o último passo, inclusive a ida para a lixeira.
   - **Voltar** (**←**): volta uma foto.
3. Para parar, clique em **Sair** (**Esc**). O aviso na Biblioteca mostra quantas faltam, e **Continuar** abre no mesmo ponto.

- Quando a foto faz parte de um grupo de parecidas, as outras aparecem embaixo dela, com a sugerida em verde. Clique numa para ir até ela. Logo depois de importar, os grupos podem demorar um pouco a aparecer.
- No fim aparece quantas ficaram, quantas são favoritas e quantas foram para a lixeira. De lá elas ainda podem ser restauradas.
- O X do aviso faz ele não aparecer mais para aquela importação.
- Usuários **Só ver** não revisam.

### Fotos que você já apagou

Se o cartão, a pasta ou o Takeout tem fotos que você já apagou da biblioteca, elas ficam de fora, e a prévia mostra quantas são em **Já apagadas por você (ficam de fora)**. Para trazê-las de volta, clique em **Trazer as N mesmo assim** antes de importar. Valem as fotos apagadas de vez e as que estão na lixeira.

### Fotos recebidas que não entraram

Se um envio do celular chegou ao PC, mas não entrou na biblioteca, a tela **Importar** do PC mostra o quadro **Fotos recebidas que não entraram**, com a data, a quantidade e o tamanho de cada envio.

- **Importar agora** traz as fotos para a Entrada (ou direto para a biblioteca, se foi essa a escolha no envio), com as tags e o álbum do envio. As que já estão lá são puladas.
- **Descartar…** apaga essas fotos do PC de vez, sem passar pela lixeira. Só aparece para o administrador.

Envios que pararam no meio não aparecem aqui: os pedaços incompletos são apagados depois de 7 dias sem atividade. As fotos originais continuam no celular.

### Importar do Google Takeout

O Google Takeout é a cópia das suas fotos que o Google Fotos deixa baixar em arquivos `.zip`.

1. No Google Takeout, exporte o **Google Fotos** e baixe todos os zips para uma pasta do PC. Não precisa extrair.
2. No SmartPhoto, clique em **Importar** e escolha essa pasta.
3. Aparece o aviso **Google Takeout detectado**, com o número de zips e o espaço livre necessário durante a análise.
4. Clique em **Analisar**. O quadro **Dados do Google Takeout** mostra o que vem do Google: datas, locais, descrições, favoritas (vão para o álbum "Favoritas"), álbuns a criar e nomes de pessoas.
5. Clique em **Importar N arquivos**.

Como o Takeout costuma trazer milhares de fotos já organizadas, a opção **Direto para a biblioteca** vem marcada. Desmarque se quiser que elas passem pela Entrada.

Os dados do Google só preenchem o que a foto não tem. Os nomes de pessoas do Google viram sugestões em **Pessoas**; nada é atribuído sem a sua confirmação. Fotos que estavam na lixeira do Google ficam de fora.

> Dica: se um zip ainda estava baixando, ele é pulado. Quando terminar de baixar, importe a pasta de novo: só entra o que faltou.

### Adotar uma pasta que você já organiza

Adotar traz para o SmartPhoto as fotos de uma pasta sem copiar nem mover nada. Serve para pastas organizadas do seu jeito, inclusive num HD externo.

1. Em **Configurações › Pastas da biblioteca**, clique em **Adotar pasta…** (com a biblioteca vazia, o botão também aparece na tela Biblioteca).
2. Escolha a pasta e clique em **Adotar esta pasta**.
3. Acompanhe o progresso na faixa do topo.

As fotos adotadas aparecem na biblioteca, na busca, em Pessoas e nos álbuns. Tags e outras informações vão para arquivos `.xmp` ao lado de cada foto. Se o HD externo estiver desligado, as fotos só não abrem até você ligá-lo de novo.

### Acompanhar as tarefas em segundo plano

Depois de importar, o SmartPhoto trabalha sozinho nesta ordem: miniaturas, prévias (HEIC), cidades, rostos, animais, os arquivos `.xmp` e, por último, as fotos parecidas (as da Entrada são comparadas logo depois das miniaturas). O aviso no topo mostra a etapa que está rodando e quantas fotos faltam nela, por exemplo "Analisando rostos · 12.350".

- Passe o mouse (ou toque) no aviso para ver todas as etapas e o **Total na fila**.
- **Pausar** e **Retomar** ficam nesse cartão (só no PC).
- Se aparecer "N com erro", clique em **Tentar de novo**. O caso mais comum é uma foto HEIC sem a extensão do Windows.

A análise de rostos é a etapa mais demorada: numa biblioteca grande pode levar horas. Você pode usar o SmartPhoto normalmente enquanto isso.

## Entrada

A **Entrada** guarda o que chegou e ainda não foi para a biblioteca. Enquanto uma foto está lá, ela não aparece na Biblioteca, na busca, nos álbuns, nos locais nem em Pessoas. Nada sai da Entrada sozinho, e não há prazo.

![Entrada com as fotos do celular e de uma pasta](img/entrada.png)

As fotos ficam agrupadas por chegada: as do celular, as de um cartão, as de uma pasta. Em cima, os filtros **Todas**, **Parecidas** e **Vídeos**. O menu mostra quantas estão esperando.

> Quem tem o papel **Só ver** não enxerga a Entrada.

### Aprovar e excluir

- **Aprovar** leva a foto para a biblioteca, na pasta que a regra pede (Ano / Mês / Dia / Álbum).
- **Excluir** manda para a lixeira. A foto excluída não volta numa próxima importação.

1. Selecione as fotos pelo círculo do canto (**Shift + clique** seleciona o intervalo).
2. Na barra de baixo, clique em **Aprovar** ou em **Excluir**.

Para aprovar de uma vez tudo o que chegou junto, use **Aprovar todas** ao lado do título do grupo. As parecidas que você ainda não resolveu vão junto. Se a comparação ainda não terminou, um aviso pergunta se você quer **Esperar** ou **Aprovar mesmo assim**. No filtro **Vídeos**, o botão aprova só os vídeos.

Depois de aprovar ou excluir, o aviso tem **Desfazer** por alguns segundos. Mais tarde, uma foto excluída ainda pode ser restaurada na **Lixeira** (ela volta para a Entrada); uma aprovada não volta para a Entrada.

Clique numa foto para vê-la grande, com as informações e o botão **Aprovar**.

### Organizar antes de aprovar

Com fotos selecionadas, a barra também tem **Favoritar**, **Adicionar tags**, **Adicionar ao álbum** e **Editar informações** (data, descrição e local). Vale a pena escolher o álbum aqui: ao aprovar, a foto já entra na pasta dele.

Rostos e animais só são analisados depois de aprovar, para não gastar tempo com o que será excluído.

### Revisar em tela cheia

Clique em **Revisar**, ao lado do título de um grupo, para decidir uma foto por vez:

- **Fica** (**→**): aprova na hora e passa para a próxima.
- **Lixeira** (**X** ou **Delete**): exclui e passa para a próxima.
- **Favorita** (**F**), **Desfazer** (**Z**) e **Voltar** (**←**).
- **Sair** (**Esc**): as que você ainda não viu continuam na Entrada.

![Revisão das fotos da Entrada](img/revisar.png)

Quando a foto faz parte de um grupo de parecidas, as outras aparecem embaixo dela, com a sugerida em verde. No fim aparece quantas foram para a biblioteca, quantas são favoritas e quantas foram para a lixeira.

### Parecidas na Entrada

O filtro **Parecidas** junta as fotos quase iguais, como na tela Duplicadas, e compara também com as que já estão na biblioteca. As fotos da Entrada são comparadas primeiro, depois as da biblioteca tiradas nos mesmos dias e, por fim, o resto. Enquanto isso, um quadro mostra a porcentagem pronta e o filtro diz "até agora": ainda podem aparecer mais. Nas miniaturas aparece:

- **Sugerida**: a melhor de um grupo;
- **Parecida**: há outras parecidas na Entrada;
- **Já há parecida**: a biblioteca já tem uma foto parecida.

![Parecidas da Entrada, com a sugerida](img/entrada-parecidas.png)

Escolha as que ficam: as outras vão para a lixeira, e as escolhidas continuam na Entrada até você aprovar. As da biblioteca aparecem só para comparar e não são apagadas. Logo depois de importar muitas fotos, os grupos aparecem aos poucos.

## Biblioteca e busca

### Ver as fotos

A tela **Biblioteca** mostra todas as fotos e vídeos em ordem de data, agrupados por mês ("Novembro de 2025 · 120"). Fotos sem data ficam em **Sem data**, no fim. Vídeos têm o selo ▶ com a duração, e Live Photos do iPhone têm o selo **LIVE**.

![Biblioteca com as fotos agrupadas por mês](img/biblioteca.png)

### Abrir uma foto

Clique numa foto para abri-la em tela cheia. À direita fica o painel de informações: data, câmera, lugar, tamanho, pessoas, tags e álbuns.

![Foto aberta com o painel de informações](img/visualizador.png)

- **←** e **→** (ou deslizar para os lados no celular) passam para a anterior e a próxima.
- **Esc** fecha.
- O **coração** (ou a tecla **F**) marca a foto como favorita.
- **Rostos** mostra os rostos encontrados; clique num rosto para dizer quem é.
- **Live** toca o vídeo curto de uma Live Photo.
- **Abrir original** abre o arquivo original numa aba nova (em HEIC, **Baixar original**).
- No painel, dá para adicionar tags e álbuns direto, copiar o caminho do arquivo e usar **Editar**, **Editar informações** e **Compartilhar**.

### Selecionar várias fotos

1. Passe o mouse numa foto e clique no círculo do canto de cima, à esquerda. No celular, o círculo fica sempre visível.
2. Com uma foto selecionada, clicar em outras fotos também seleciona. **Shift + clique** seleciona tudo entre a última foto marcada e a clicada.
3. A barra embaixo mostra quantas fotos estão selecionadas e as ações: **Favoritar**, **Compartilhar**, **Baixar .zip**, **Adicionar tags**, **Remover tags**, **Adicionar ao álbum**, **Editar informações**, **Trazer para a biblioteca** (só para fotos de pastas adotadas) e **Mover para a lixeira**.
4. O X da barra (ou **Esc**) limpa a seleção.

![Fotos selecionadas com a barra de ações embaixo](img/selecao.png)

### Favoritas

Marque com o coração as fotos de que você mais gosta:

- na foto aberta, clique no coração do canto de cima ou tecle **F**;
- na grade, passe o mouse na foto e clique no coração do canto de cima, à direita (no celular, marque com a foto aberta ou pela seleção);
- em várias de uma vez, selecione e use **Favoritar**. Se todas já são favoritas, o botão vira **Tirar das favoritas**.

Para ver só elas, marque **Só favoritas** na tela **Busca** ou abra o álbum **Favoritas**, o primeiro da tela **Álbuns**.

As favoritas são da casa: todos os usuários veem os mesmos corações, e quem tem o papel **Só ver** não muda. As favoritas do Google Fotos já chegam marcadas. O coração não muda a foto de pasta.

### Compartilhar e baixar várias

1. Selecione as fotos (ou abra uma só).
2. Clique em **Compartilhar**, para mandar por um app do aparelho (WhatsApp, e-mail e outros), ou em **Baixar .zip**, para salvar todas num arquivo.
3. Escolha como elas vão:
   - **Boa para enviar**: JPEG menor, que abre em qualquer aparelho, sem o local e sem os dados da câmera. Serve também para fotos HEIC.
   - **Original**: o arquivo completo. Leva o local onde a foto foi tirada.
4. Confirme. No celular, se aparecer **Tudo pronto**, toque em **Compartilhar** mais uma vez.

![Opções para baixar ou compartilhar as fotos selecionadas](img/compartilhar.png)

- Dá para compartilhar até 30 por vez. Para mais, use o **.zip**.
- Vídeos vão sempre como estão, com o local, se a câmera gravou.
- **Compartilhar** só aparece nos navegadores que permitem. **Baixar .zip** aparece sempre que há fotos selecionadas.

### Buscar fotos

Digite na caixa do topo e tecle Enter. A busca procura em nomes de cidades, tags, álbuns, pessoas, animais, câmeras, descrições e datas ("2025", "praia 2025", "Ana"). Também acha os animais pela espécie, mesmo sem nome: "cachorro", "cão", "gato", "pássaro", "cavalo".

Na tela **Busca**, os filtros refinam o resultado:

- **Tag**, **Álbum**, **Lugar**, **Câmera** e **Pessoa**.
- **De** e **Até**, para um período.
- **Tipo**: Tudo, Fotos ou Vídeos.
- **Só favoritas**, **Sem local**, **Sem pessoas** e **Data estimada** (fotos cuja data veio do nome ou da data do arquivo, e não da câmera).
- **Limpar filtros** tira os filtros e mantém o texto buscado.

![Busca com filtros](img/busca.png)

No celular, os filtros ficam no botão **Filtros**.

### Atalhos de teclado

- Grade de fotos: **Enter** abre, **Espaço** seleciona, **Shift+Espaço** seleciona o intervalo, **Esc** limpa a seleção.
- Foto aberta: **←** e **→** passam as fotos, **F** marca como favorita, **Esc** fecha.
- Revisão: **→** fica (na Entrada, aprova), **←** volta, **X** ou **Delete** manda para a lixeira, **F** favorita, **Z** desfaz, **Esc** sai.
- Editor: **Ctrl+Z** desfaz, **Ctrl+Y** refaz, **Esc** cancela.

## Pessoas

### Como funciona o reconhecimento de rostos

Depois da importação, o SmartPhoto procura rostos em cada foto, tudo no próprio PC, sem internet. Rostos parecidos são juntados em grupos na seção **Quem é?**. Normalmente **nada é atribuído sozinho**: o SmartPhoto só agrupa e sugere, e cada foto só entra numa pessoa com a sua confirmação. Se preferir, ligue a confirmação automática (veja Confirmar rostos automaticamente).

Vídeos não passam pelo reconhecimento de rostos.

### Dar nome a um grupo ("Quem é?")

1. Em **Pessoas**, desça até **Quem é?** e clique num grupo.
2. Confira os rostos. Se algum não for da mesma pessoa, clique no **✗** dele ("Não é dessa pessoa"). Ele sai do grupo e não é sugerido de novo.
3. Digite o nome no campo **Nome**, ou escolha uma pessoa que já existe (aí os rostos vão para ela).
4. Clique em **Nomear**.

Para um grupo de desconhecidos (multidão, cartazes), use **Não conheço (ignorar)**. Se as fotos vieram do Google Takeout, o grupo pode mostrar "Google Fotos: Nome?" com o nome marcado lá; você ainda confirma em **Nomear**.

### Dar nome a um rosto numa foto

1. Abra a foto e clique em **Rostos** (canto de cima à direita).
2. Clique no rosto marcado com "Quem é?".
3. Digite o nome e clique em **Salvar** (ou **Criar e salvar**, para uma pessoa nova).

No mesmo balão: **Não é Fulano** tira o rosto da pessoa, e **Ignorar rosto** serve para desconhecidos ou rostos de fundo.

### Confirmar sugestões

Depois que uma pessoa tem nome, o SmartPhoto procura outras fotos parecidas. Um número laranja no cartão da pessoa mostra quantas sugestões estão esperando.

1. Abra a pessoa em **Pessoas**.
2. No quadro **Estas N fotos parecem ser Fulano**, confira os rostos.
3. Use **✓** para confirmar um rosto e **✗** ("Não é") para descartar. Ou selecione vários e use **Confirmar N selecionadas** ou **Não é (N)**.
4. **Confirmar todas (N)** aceita todas de uma vez.

O que você marcar como "Não é" não volta a ser sugerido.

### Confirmar rostos automaticamente

Com muitas fotos, confirmar sugestão por sugestão cansa. A confirmação automática põe sozinho na pessoa o rosto que se parece com ela acima de uma porcentagem que você escolhe.

1. Vá em **Configurações** › **Pessoas** e ligue **Confirmar rostos automaticamente**.
2. Ajuste a **Semelhança mínima** (de 45% a 95%; o padrão é 65%). Ao soltar o controle, a prévia mostra quantos rostos entrariam sozinhos e em quantas pessoas.
3. Clique em **Salvar e aplicar**.

![Configurações › Pessoas](img/auto-rostos.png)

Daí em diante, cada foto nova analisada também passa pela regra. Para evitar erros:

- Só recebem rostos sozinhas as pessoas com pelo menos 3 rostos confirmados por você. A comparação é feita só com esses rostos, e não com os que entraram sozinhos, para um erro não puxar outros.
- Um rosto parecido com duas pessoas continua como sugestão.
- A mesma pessoa não entra duas vezes na mesma foto.
- Rostos marcados como "Não é" nunca entram.

> Quanto mais baixa a porcentagem, mais rostos entram sozinhos e mais erros aparecem. Comece em 65% e confira algumas pessoas antes de baixar.

### Conferir os rostos que entraram sozinhos

Os rostos que entraram sozinhos ficam marcados até você conferir. O cartão da pessoa mostra "N automáticas para conferir".

1. Abra a pessoa em **Pessoas**.
2. No quadro **Confirmadas automaticamente**, os rostos aparecem com contorno tracejado e a semelhança embaixo, dos menos parecidos para os mais.
3. Use **✓** para manter o rosto (ele deixa de ser automático) e **✗** para tirar da pessoa (ele não entra nela de novo).
4. **Está tudo certo (N)** mantém todos; **Tirar todas** tira todos os que você ainda não conferiu.

Se você subir a porcentagem, os rostos automáticos ainda não conferidos que ficaram abaixo do valor novo voltam a ser sugestão. Desligar a confirmação automática não tira os rostos que já entraram.

### Escolher a ordem das pessoas

O botão ao lado do título **Pessoas** mostra a ordem atual e abre as opções:

- **Mais fotos**: de quem tem mais fotos para quem tem menos.
- **Nome, de A a Z** e **Nome, de Z a A**.
- **Manual (arrastar)**: você põe cada um onde quiser. No PC, arraste o rosto com o mouse. No celular, segure o rosto e arraste. Pelo teclado, **Espaço** pega e solta, e as setas movem.

A ordem manual salva sozinha e não se perde se você passar para outra opção e voltar. Uma pessoa nova, ou que deixou de ser oculta, entra no fim. Com um grupo aberto, arrastar troca de lugar só quem está na tela.

### Organizar as pessoas em grupos

Crie grupos como Família, Amigos e Trabalho para ver só algumas pessoas de cada vez. A mesma pessoa pode estar em vários.

1. Em **Pessoas**, clique em **Selecionar** e marque quem vai para o grupo.
2. Clique em **Pôr no grupo** e escolha o grupo, ou **Novo grupo…** para criar um.
3. Os grupos aparecem como botões no alto, com a quantidade. Clique num deles para ver só aquelas pessoas; **Sem grupo** mostra quem falta organizar.

![Pessoas, com grupos e ordem manual](img/pessoas.png)

- Para tirar alguém, abra o grupo, clique em **Selecionar**, marque e use **Tirar deste grupo**.
- Com o grupo aberto, o botão **⋮** serve para renomear ou apagar. Apagar o grupo não apaga as pessoas nem as fotos.
- Na página de cada pessoa, o botão **Grupos** marca e desmarca os grupos dela.

A ordem e os grupos são da casa: aparecem iguais no PC e no celular, para todos os usuários. Quem tem o papel **Só ver** não muda. São diferentes dos grupos de **Quem é?**, que juntam rostos parecidos ainda sem nome.

### Trocar a foto da pessoa

1. Em **Pessoas**, clique no cartão da pessoa.
2. Na faixa **Rostos**, clique no rosto que você quer.
3. Escolha **Usar como foto da pessoa**.

O rosto precisa já estar com o nome da pessoa. Se não estiver, dê o nome a ele primeiro (veja Dar nome a um rosto numa foto).

### Renomear, juntar, ocultar e apagar pessoas

Na página da pessoa:

- **Renomear**: clique no lápis ao lado do nome, edite e tecle Enter.
- **Juntar com…**: quando a mesma pessoa aparece duas vezes (por exemplo "Ana" e "Ana Paula"). Os rostos da outra passam para esta e a outra deixa de existir.
- **Ocultar**: tira a pessoa da lista principal (ela fica em **Ocultas**). **Mostrar** traz de volta.
- **Apagar pessoa**: os rostos voltam a ficar sem nome. As fotos continuam na biblioteca.

## Animais

### Como funciona a procura de animais

Depois da importação, o SmartPhoto procura animais em cada foto, também no próprio PC e sem internet: cães, gatos, pássaros, cavalos, ovelhas, vacas, elefantes, ursos, zebras e girafas. Os animais da mesma espécie que se parecem são juntados em grupos na seção **Quem é?** da tela **Animais** (menu da esquerda), para você dar um nome a cada um, como faz com as pessoas.

Nada é atribuído sozinho: cada foto só entra num animal com a sua confirmação. Não existe confirmação automática para animais.

Animais muito parecidos, como dois cães pretos da mesma raça, podem cair no mesmo grupo. Confira o grupo antes de dar o nome e tire com o **✗** as fotos que forem de outro animal. Animais muito pequenos na foto são encontrados (e entram na busca pela espécie), mas só ganham nome se você disser.

As bibliotecas criadas antes da versão 1.6.0 passam pela procura de animais sozinhas, em segundo plano, depois da atualização. Vídeos não passam pela procura.

### Ver as fotos por espécie

No topo da tela **Animais** ficam as espécies encontradas, com o número de fotos de cada uma (por exemplo **Cães (412)** e **Gatos (138)**). Clique numa espécie para ver só os animais e grupos dela e, embaixo, todas as fotos com essa espécie, com ou sem nome. **Todos** volta a mostrar tudo.

### Dar nome a um animal

1. Em **Animais**, desça até **Quem é?** e clique num grupo. O cartão mostra a espécie (Cão, Gato...).
2. Confira as fotos. Se alguma não for o mesmo animal, clique no **✗** dela ("Não é esse animal").
3. Digite o nome no campo **Nome**, ou escolha um animal da mesma espécie que já existe.
4. Clique em **Nomear**.

Para animais de outras pessoas, de rua ou desenhados, use **Não conheço (ignorar)**. Um animal e uma pessoa podem ter o mesmo nome, mas dois animais de espécies diferentes não.

Numa foto aberta, o botão **Animais** (ou **Rostos e animais**, quando a foto tem os dois) mostra as caixas dos animais. Clique no animal para dar o nome, como num rosto.

### Ordem e grupos de animais

Funcionam como em Pessoas (veja Pessoas › Escolher a ordem das pessoas e Organizar as pessoas em grupos): o botão de ordem fica ao lado de **Com nome**, e os grupos aparecem logo abaixo. A ordem e os grupos dos animais são separados dos das pessoas, e dá para combinar uma espécie com um grupo.

### Sugestões, renomear, juntar e apagar animais

A página de cada animal funciona como a de uma pessoa: as sugestões de outras fotos parecidas (só da mesma espécie) aparecem para você confirmar ou dizer **Não é**, a faixa **Recortes** troca a foto do animal ou tira uma foto dele, e os botões **Renomear**, **Juntar com…** (só com animais da mesma espécie), **Ocultar** e **Apagar animal** ficam no topo.

O nome dos animais também vai para o arquivo `.xmp` ao lado da foto, como palavra-chave "Animais|Nome".

## Tags, álbuns e locais

### Tags

Tags são palavras que marcam fotos para a busca, como "Praia" ou "Aniversário". Elas não mudam a pasta das fotos.

- Ao importar: preencha **Tags para este lote**.
- Depois: selecione as fotos e use **Adicionar tags** ou **Remover tags**, ou digite no campo **Adicionar tag** do painel da foto.
- Na tela **Tags**, clique numa tag para ver as fotos. No menu **…** de cada tag há **Renomear** (se o nome já existir, as duas viram uma só) e **Apagar tag**.

### Álbuns

Álbuns juntam fotos de qualquer data e pasta, como "Férias 2025".

- **Novo álbum**: na tela **Álbuns**.
- **Pôr fotos num álbum**: selecione as fotos e use **Adicionar ao álbum** (dá para digitar o nome de um álbum novo), ou use o campo **Adicionar a um álbum** no painel da foto.
- **Tirar fotos de um álbum**: abra o álbum, selecione e use **Tirar do álbum**.
- No menu **…** de cada álbum há **Renomear** e **Apagar álbum** (as fotos continuam na biblioteca). O álbum **Favoritas** guarda as fotos com o coração e não pode ser renomeado nem apagado.

![Tela Álbuns](img/albuns.png)

Pela regra de pastas padrão, o primeiro álbum da foto vira uma subpasta. Pôr a foto num álbum depois da importação não move o arquivo; para isso, use **Reorganizar biblioteca** (veja Pastas e organização).

### Locais (cidades)

Fotos com GPS ganham o nome da cidade, sem internet. A tela **Locais** mostra uma cidade por cartão; clique para ver as fotos dela. A busca da cidade roda em segundo plano depois da importação.

Para uma foto sem GPS, use **Editar informações** e escolha a cidade (veja Editar › Corrigir data, local e descrição).

## Pastas e organização

### Como as fotos são organizadas em pastas

As fotos importadas são copiadas para a pasta da biblioteca seguindo a **regra de pastas**. A regra padrão é **Ano / Mês / Dia / Álbum**, por exemplo:

`2025/11 - Novembro/14/Férias/IMG_0001.HEIC`

Sem álbum, a pasta do álbum não é criada. As tags não criam pastas.

As fotos que esperam na Entrada ficam na pasta `Entrada` da biblioteca, numa subpasta por chegada, e só vão para a pasta da regra quando você aprova.

### Mudar a regra de pastas

1. Em **Configurações › Biblioteca**, escolha **Ano / Mês / Dia / Álbum (padrão)**, **Ano / Mês / Dia** ou **Personalizada**.
2. Na personalizada, monte a regra com os botões **{ano}**, **{mes}**, **{dia}**, **{album}** e **{camera}**, separando as pastas com "/". Texto fixo também vale, por exemplo `Fotos/{ano}`.
3. Confira o **Exemplo** e clique em **Salvar regra**.

![Regra de pastas em Configurações](img/regra.png)

A regra nova vale para as próximas importações. Para mover as fotos que já estão na biblioteca, use **Reorganizar biblioteca**.

### Reorganizar a biblioteca

1. Em **Configurações › Biblioteca**, clique em **Reorganizar biblioteca…**.
2. Confira a prévia: quantos arquivos mudam de pasta, exemplos de "de → para" e a árvore de destino.
3. Clique em **Reorganizar N arquivos**.

Antes de mover, o SmartPhoto faz uma cópia de segurança do banco de dados. Os arquivos `.xmp` vão junto com as fotos e nada é apagado. Dá para parar e continuar depois, e **Desfazer última reorganização** devolve cada arquivo à pasta anterior. Pastas adotadas não são reorganizadas.

### Ver por pastas

A tela **Pastas** mostra a árvore de pastas da biblioteca com a quantidade de arquivos de cada uma. Clique no nome de uma pasta para ver as fotos dela; as setas abrem e fecham as subpastas.

![Tela Pastas](img/pastas.png)

### Pastas adotadas e verificar a biblioteca

Em **Configurações › Pastas da biblioteca** ficam a pasta raiz e as pastas adotadas.

- **Verificar biblioteca** procura arquivos movidos ou renomeados por fora do SmartPhoto, arquivos novos e os que sumiram. Use depois de mexer nas pastas pelo Windows Explorer.
- **Deixar de acompanhar** tira uma pasta adotada da biblioteca. Os arquivos no disco não são tocados.
- Uma pasta com o selo **Desconectada** está fora do ar (HD externo desligado, por exemplo). As fotos voltam quando ela voltar.

### Trazer fotos adotadas para a biblioteca

Para copiar fotos de uma pasta adotada para dentro da pasta da biblioteca, organizadas pela regra:

1. Selecione as fotos.
2. Clique em **Trazer para a biblioteca** e confirme em **Trazer**.

O original continua onde está.

## Editar

### Editar uma foto

1. Abra a foto e clique em **Editar**, no painel.
2. Na aba **Ajustes**, use **Automático** ou mexa em **Brilho**, **Contraste**, **Realces**, **Sombras**, **Saturação**, **Temperatura** e **Nitidez**. Clique duas vezes num controle para zerá-lo.
3. Na aba **Cortar e girar**, escolha a **Proporção** (Livre, Original, 1:1, 4:3, 3:2, 16:9), arraste os cantos para cortar, use **Endireitar**, **Girar à esquerda**, **Girar à direita** e **Espelhar**.
4. Segure **Segure: antes/depois** para comparar com a original.
5. Clique em **Salvar cópia**.

![Editor de fotos](img/editor.png)

A edição cria `<nome> (editada).jpg` ao lado da original. Na biblioteca aparece só a editada; a original fica guardada. Para mexer de novo, abra a foto e clique em **Editar**: os ajustes anteriores continuam lá e podem ser mudados, sempre a partir da original.

### Voltar à original

Numa foto editada, o painel mostra o quadro **Foto editada em …**:

- **Ver a original** mostra como a foto era.
- **Voltar à original** apaga a cópia editada e a foto volta a ser a original.

### Corrigir data, local e descrição

1. Abra a foto e clique em **Editar informações** (ou selecione a foto e use o botão da barra).
2. Mude **Data e hora**, **Descrição** ou **Local**. No local, digite o nome da cidade e escolha na lista, ou cole as coordenadas (por exemplo `-23.43, -45.07`).
3. Clique em **Salvar**.

![Editar informações de uma foto](img/informacoes.png)

O arquivo original não é alterado: as informações vão para o banco do SmartPhoto e para o arquivo `.xmp` ao lado da foto. Com a data nova, a foto muda de pasta conforme a regra. O painel mostra **Data original** com o botão **Voltar à data original**.

### Corrigir a data de várias fotos

Útil quando a câmera estava com o relógio errado.

1. Selecione as fotos e clique em **Editar informações**.
2. Em **Data**, escolha:
   - **Deslocar**: some ou subtraia dias, horas e minutos. A ordem entre as fotos é mantida, e a prévia mostra a primeira foto antes e depois.
   - **Mesma data**: todas recebem a data escolhida, com 1 segundo a mais em cada uma para manter a ordem.
3. Se quiser, preencha também **Descrição** e **Local** (vazio não muda nada).
4. Clique em **Aplicar em N**.

## Duplicadas e lixeira

### Duplicadas

A importação já pula fotos repetidas. Na tela **Duplicadas**, a aba **Iguais** mostra cópias idênticas que entraram por outros caminhos, por exemplo fotos idênticas em duas pastas adotadas. Clique numa cópia para abri-la e, se quiser, **Mover para a lixeira**.

### Fotos parecidas

A aba **Parecidas** junta fotos quase iguais para você escolher quais ficam:

- **rajadas**: fotos da mesma cena, tiradas com até 10 segundos entre uma e outra;
- **a mesma imagem** em outro tamanho ou regravada, como a original e a que voltou pelo WhatsApp.

![Aba Parecidas com os grupos e a foto sugerida](img/parecidas.png)

Enquanto a biblioteca é comparada, um quadro mostra a porcentagem pronta. Depois de atualizar o SmartPhoto isso pode levar algumas horas numa biblioteca grande, e os grupos aparecem aos poucos.

Em cada grupo, uma foto vem marcada como **Sugerida**: a mais nítida ou, se a diferença for pequena, a maior. Uma favorita é sempre a sugerida e nunca sai. Clique numa foto para vê-la grande e depois escolha:

- **Ficar com a sugerida**: as outras vão para a lixeira.
- **Escolher outras…**: marque as que ficam e confirme.
- **Ficar com todas**: ninguém sai, e o grupo não aparece mais.

Depois de cada escolha há **Desfazer** no aviso, por alguns segundos. Nada vai para a lixeira sem você clicar.

> A comparação é feita no seu PC, sem internet. As fotos que já estavam na biblioteca são analisadas uma vez, em segundo plano, depois das outras tarefas; numa biblioteca grande isso pode levar horas. A sugestão só mede nitidez e tamanho: não percebe olhos fechados nem sorrisos. Vídeos, fotos giradas e cortes grandes ficam de fora.

### Mover para a lixeira e restaurar

- Selecione as fotos e use **Mover para a lixeira**, ou use o botão no rodapé do painel da foto.
- Na tela **Lixeira**, selecione e use **Restaurar** para trazer de volta.

A lixeira é do próprio SmartPhoto: os arquivos ficam numa pasta interna da biblioteca até você esvaziar. Se a foto vem de uma pasta adotada em outro disco, a cópia é conferida antes de a foto sair de lá. Se o PC desligar no meio, o SmartPhoto acerta tudo na próxima abertura.

### Esvaziar a lixeira

Na tela **Lixeira**, clique em **Esvaziar lixeira** e confirme em **Apagar de vez**.

> **Atenção:** esvaziar a lixeira apaga os arquivos de vez, sem volta. Só funciona no PC.

## Segurança e acesso

O SmartPhoto pede usuário e senha em todo lugar: no PC, no celular em casa e de fora de casa. As fotos continuam como arquivos comuns no disco do PC; o login protege quem entra pelo navegador.

### Entrar

![Tela de login](img/entrar.png)

1. Digite o **usuário** e a **senha** e clique em **Entrar**.
2. Se você ativou o autenticador, digite o **código de 6 dígitos** do app. Marque **Confiar neste navegador por 15 dias** para não precisar do código neste aparelho por um tempo (em casa).
3. **Manter conectado neste aparelho** evita digitar a senha toda vez. Use só em aparelhos seus.

Depois de 5 senhas erradas seguidas, o SmartPhoto espera um pouco antes de deixar tentar de novo (30 segundos, depois 1, 5 e 15 minutos). Sem uso por um tempo (60 minutos, ajustável), ele pede a senha de novo.

Para sair, clique no seu nome, embaixo do menu, e escolha **Sair**. Em **Configurações › Segurança › Sessões abertas** você vê onde está conectado e pode **Encerrar** um aparelho ou **Encerrar as outras**.

### Autenticador (2FA)

O autenticador pede, além da senha, um código que muda a cada 30 segundos num app do celular (Google Authenticator, Microsoft Authenticator ou outro). Em casa ele é opcional; **para entrar de fora de casa ele é obrigatório**.

1. Vá em **Configurações › Segurança** e, em **Autenticador (2FA)**, clique em **Configurar**. Confirme a sua senha.
2. No app do celular, adicione uma conta lendo o **QR code** (ou digite o código que aparece embaixo).
3. Digite o código de 6 dígitos que o app mostra e confirme.
4. Guarde os **10 códigos de recuperação**. Cada um vale uma vez e serve para entrar se o celular do autenticador sumir.

![Autenticador em Configurações › Segurança](img/seguranca.png)

### Digital e bloqueio

O SmartPhoto **bloqueia sozinho** depois de 15 minutos sem mexer (ajustável em **Configurações › Segurança › Bloqueio**; 0 desliga). Para bloquear na hora, clique no seu nome e escolha **Bloquear agora**. Bloqueado, ele pede a **digital** ou a **senha** e volta para onde você estava.

Para usar a digital (ou o Windows Hello no PC):

1. Em **Configurações › Segurança › Digital**, clique em **Ativar neste aparelho** e confirme a senha.
2. Encoste o dedo (ou olhe para a câmera do Windows Hello) quando o aparelho pedir.

A digital só desbloqueia; para entrar continua valendo a senha. Ela não funciona quando o endereço é um número (IP): no PC abra **http://localhost:8760**; no celular use o endereço com o nome do PC (`nome-do-pc.local`) ou o endereço de fora de casa. Cada endereço pede uma ativação.

### Usuários

O administrador pode criar usuários para a família em **Configurações › Usuários**. Todos veem a mesma biblioteca; o **papel** decide o que cada um pode fazer:

- **Administrador**: tudo, inclusive usuários, acesso, pastas, biblioteca e atualizações.
- **Padrão**: ver, importar, enviar pelo celular, editar, dar nomes, álbuns, tags e mover para a lixeira.
- **Só ver**: olhar, buscar, compartilhar e baixar. Não vê a Entrada nem as pastas do disco do PC.

![Lista de usuários](img/usuarios.png)

Ao criar um usuário, você define uma **senha temporária**; a pessoa troca por uma dela no primeiro login. Na mesma tela dá para mudar o papel, desativar, dar uma senha temporária nova ou **Zerar o 2FA** de quem perdeu o celular do autenticador.

### Acesso de fora de casa

Com o acesso de fora ligado, você abre o SmartPhoto de qualquer lugar por um endereço como `https://minhasfotos.ddns.net:47213`.

1. No roteador, crie um nome de **DDNS** (por exemplo, no-ip ou o DDNS do próprio roteador). Reserve um IP fixo para o PC no roteador.
2. Ative o **autenticador (2FA)** de cada usuário que vai entrar de fora (veja Autenticador).
3. No PC, em **Configurações › Acesso**, ligue a **Rede de casa** e depois **Fora de casa** e digite o nome do DDNS.
4. Em **Porta externa**, fica uma porta alta sorteada (por exemplo 47213). Se quiser outra, digite ou clique em **Sortear outra**.
5. Escolha o **Certificado** (veja abaixo) e clique em **Salvar**. Confirme a sua senha.
6. No roteador, encaminhe a **porta externa** que aparece na tela para a **porta 8761** deste PC (TCP).

Os dois tipos de certificado:

- **Certificado do SmartPhoto** (qualquer porta): criado no próprio PC e válido só para o nome do seu DDNS. Cada aparelho que vai abrir de fora instala esse certificado uma vez: em casa, leia o QR code da seção **Fora de casa** com o celular e siga as mesmas instruções do certificado da rede de casa (abas **Android** ou **iPhone**). É outro certificado, diferente do da rede de casa. Se você trocar o nome do DDNS, instale o novo.
- **Let's Encrypt** (só com a porta 443): abre em qualquer navegador sem instalar nada. O SmartPhoto pede o certificado sozinho (alguns segundos) e o renova antes de vencer. Ele exige a porta 443, porque a validação do Let's Encrypt sempre chega por ela. Se der erro, confira o DDNS e a porta no roteador e clique em **Pedir certificado de novo**.

> Uma porta alta e diferente da 443 diminui as tentativas automáticas de robôs da internet, mas não é proteção de verdade: quem protege é a senha com o autenticador (2FA).

Contam como **de fora de casa**:

- quem chega pela internet;
- quem abre pelo **endereço do DDNS**, mesmo estando em casa;
- quem chega com o IP do próprio roteador, pois alguns roteadores trocam o IP de quem vem da internet pelo deles.

Em casa, para usar as regras de casa, abra pelo IP ou pelo nome do PC (`https://<IP do PC>:8761`).

De fora de casa, o código do autenticador é sempre pedido, as ações de administração ficam só em casa e cada entrada de fora aparece como aviso para o administrador no próximo acesso de casa.

### Esqueci a senha

No **PC**, na tela de login, clique em **Esqueci a senha** e digite a **chave de recuperação**, o usuário de um administrador e a senha nova. O autenticador (2FA) desse usuário é desligado; ative de novo depois. Outros usuários recebem uma senha temporária do administrador (veja Usuários).

Para gerar uma chave nova (a antiga deixa de valer), use **Configurações › Segurança › Gerar nova chave de recuperação**.

> Sem a senha e sem a chave: com o SmartPhoto encerrado, apague os arquivos `acesso.db` e `acesso.chave` da pasta `dados`. Na próxima abertura, o PC pede para criar o acesso de novo (usuários, sessões e digitais recomeçam; as fotos não mudam).

## Celular

### Ligar o acesso pela rede de casa

O celular acessa o SmartPhoto pela rede Wi-Fi de casa, com conexão segura (HTTPS), e entra com usuário e senha.

1. No PC, vá em **Configurações › Acesso** e ligue a chave **Rede de casa** (ou use **Conectar celular** no menu do ícone da bandeja).
2. Se o Windows perguntar sobre o Firewall, permita o acesso em **redes privadas**.

> Dica: reserve um IP fixo para o PC no roteador (reserva de DHCP). Assim o endereço não muda e o app no celular continua funcionando.

### Conectar um celular (QR code)

Na tela **Acesso**, siga os passos na ordem:

1. **Use o mesmo Wi-Fi**: o celular precisa estar na mesma rede que o PC.
2. **Instale o certificado (só na primeira vez)**: leia o primeiro QR code com o celular para baixar o certificado e siga as instruções das abas **Android** ou **iPhone**. Sem ele, o endereço abre com um aviso de segurança e o app não pode ser instalado na tela inicial.
3. **Leia o QR code do endereço** com a câmera do celular e entre com o seu usuário e senha.
4. **Instale o app no celular**: veja a seção abaixo.

O endereço do celular termina em **:8761** e começa com **https://** (por exemplo, `https://192.168.0.200:8761`). O endereço com **:8760** só funciona no próprio PC.

### Instalar como app no celular

O SmartPhoto se instala no celular como um app, pelo próprio navegador (não é preciso loja nem APK). Instalado, ele abre em tela cheia, sem a barra do navegador, com ícone na tela inicial. O convite aparece só no celular e no tablet.

1. Abra o SmartPhoto no celular e entre com o seu usuário e senha.
2. Na **Biblioteca**, toque em **Instalar** no aviso **Instale o SmartPhoto** (ou em **Instalar o app**, no menu ☰).
   - **Android (Chrome)**: confirme em **Instalar** na janela do navegador.
   - **iPhone (Safari)**: toque em **Como instalar** e siga os passos: botão Compartilhar › **Adicionar à Tela de Início** › **Adicionar**.
3. Abra o SmartPhoto pelo ícone na tela inicial.

![Aviso Instale o SmartPhoto na Biblioteca do celular](img/celular-instalar.png)

Se o aviso disser **Para instalar como app, instale antes o certificado**, o celular ainda não confia no SmartPhoto: toque em **Ver como**, baixe o certificado e siga os passos do Android ou do iPhone. Sem o certificado, o navegador só cria um atalho (que abre dentro do navegador). No Android, se aparecer **Adicionar à tela inicial**, escolha **Instalar**, não **Criar atalho**.

Com **Agora não**, o aviso some por 30 dias; o item **Instalar o app** continua no menu.

No app instalado:

- Quando sai uma versão nova, aparece **Nova versão do SmartPhoto**. Toque em **Atualizar** quando quiser; a tela recarrega.
- Se o celular não alcança o PC (fora do Wi-Fi de casa sem o acesso de fora, ou PC desligado), aparece **Sem conexão com o PC**. As fotos voltam sozinhas quando a conexão volta, ou toque em **Tentar de novo**.

### Enviar fotos pelo celular

1. No celular, toque em **Enviar** (no topo) ou em **Enviar fotos** (no menu).
2. Toque em **Escolher fotos e vídeos** e escolha os arquivos.
3. Se quiser, preencha **Tags (opcional)** e **Álbum (opcional)**. Marque **Direto para a biblioteca** se não quiser passar pela Entrada.
4. Toque em **Enviar N arquivos** e mantenha a tela aberta.
5. Quando o envio termina, a importação começa sozinha no PC. Depois aparece **Fotos na Entrada**, com o botão **Revisar as fotos** (veja Entrada › Revisar em tela cheia).

Se outra importação estiver rodando no PC, aparece **As fotos já estão no PC**: elas esperam na fila e entram sozinhas quando a outra terminar, mesmo que o SmartPhoto reinicie. Pode fechar a tela.

Se o Wi-Fi cair, o envio continua de onde parou. Fotos que já estão na biblioteca são puladas.

Fotos que você já apagou da biblioteca ficam de fora: no fim do envio aparece quantas são, com o botão **Trazer mesmo assim**.

> Dica: no iPhone, as fotos HEIC podem chegar convertidas em JPEG. Para manter os originais, toque em **Opções** na tela de escolha das fotos e marque **Atual** em vez de **Mais compatível**.

### Liberar espaço no celular

A tela **Liberar espaço**, no menu do celular, mostra as fotos e os vídeos que aquele celular enviou e que já estão guardados no PC, por dia, com miniatura e nome. Cada um foi conferido no PC; se a cópia em outro disco está ligada, ele só aparece depois de copiado também para lá.

![Liberar espaço, no celular](img/liberar.png)

O navegador não deixa um site apagar fotos da galeria. Por isso, quem apaga é você:

1. Abra a galeria do celular e apague as fotos que estão na lista.
2. Volte ao SmartPhoto e toque em **Já apaguei** no dia, ou em **Já apaguei todas**. Elas saem da lista; no PC nada muda.

- **Não apague ainda** mostra as que ainda não estão seguras no PC, com o motivo.
- **Excluídas no PC** mostra as que alguém mandou para a lixeira ou apagou no PC. A do celular pode ser a única cópia.

> **Atenção:** apague só o que está na lista. As fotos que você não enviou não estão no PC. E, se apagar pelo app Google Fotos ou pelo Fotos do iCloud com o backup ligado, a foto sai também da nuvem.

> A lista só tem fotos enviadas a partir da versão 2.4.0. Ela é ligada ao navegador do celular: se você limpar os dados do navegador, ou trocar de navegador, ela recomeça vazia. No iPhone, a foto pode ter chegado como uma cópia em JPEG, sem o vídeo da Live Photo: confira antes de apagar as que você quer com movimento.

### Conectar outro computador

Outro computador da casa abre o mesmo endereço (`https://<IP do PC>:8761`) no navegador, aceita o aviso de segurança (ou instala o certificado) e entra com usuário e senha.

O que só dá para fazer no PC: importar de uma pasta, mudar configurações, esvaziar a lixeira, pausar tarefas, atualizar o SmartPhoto e redefinir a senha esquecida.

## Configurações e atualizações

### Abrir com o Windows

Em **Configurações › Geral**:

- **Iniciar com o Windows**: o SmartPhoto abre quando você entra no Windows, só com o ícone na bandeja, sem abrir o navegador.
- **Abrir o navegador ao iniciar**: abre o navegador quando você abre o **SmartPhoto.exe**.

### Rodar como serviço do Windows

Com esta opção, o SmartPhoto fica ligado mesmo sem ninguém entrar no PC (por exemplo, depois de faltar luz), e o celular acessa a qualquer hora.

1. Em **Configurações › Geral**, ligue **Rodar como serviço do Windows**.
2. Confirme a permissão de administrador que o Windows pede.
3. A página recarrega sozinha, e a chave mostra **rodando**.

Com o serviço ligado, o ícone da bandeja tem **Parar o serviço** (para até o PC reiniciar ou até você abrir o SmartPhoto de novo) e **Fechar o ícone** (o serviço continua). Ao ligar o serviço, a porta do celular é liberada no Firewall só para redes privadas. Para voltar ao normal, desligue a mesma chave.

> **Atenção:** se for mudar a pasta do SmartPhoto de lugar, desligue o serviço antes.

![Seção Geral das Configurações](img/geral.png)

### Atualizar o SmartPhoto

O SmartPhoto verifica sozinho, uma vez por dia, se há versão nova. Quando há, aparece uma bolinha vermelha em **Configurações**.

1. Em **Configurações › Atualizações**, leia as novidades da versão.
2. Clique em **Atualizar agora**.
3. A tela **Atualizando…** fica aberta enquanto o SmartPhoto reinicia, e a página recarrega sozinha.

A assinatura da versão nova é conferida antes de instalar. Se a versão nova não abrir, o SmartPhoto volta sozinho para a anterior. **Verificar agora** procura versão nova na hora.

### Atualizar sem internet

1. Num computador com internet, baixe da página de versões do SmartPhoto o arquivo `.zip` da versão, o `latest.json` e o `latest.json.minisig`.
2. Coloque os três numa pasta do PC do SmartPhoto.
3. Em **Configurações › Atualizações**, clique em **Atualizar a partir de arquivo…**, escolha a pasta e clique em **Atualizar com esta pasta**.

### Trocar de biblioteca

Em **Configurações › Biblioteca**, **Trocar biblioteca** faz o SmartPhoto usar a biblioteca de outra pasta (ou criar uma nova lá). Nenhum arquivo é movido, e a biblioteca atual continua onde está.

### Tema

Em **Configurações › Geral › Tema**: **Sistema** (segue o Windows), **Claro** ou **Escuro**.

## Cópias de segurança

As cópias ficam em **Configurações › Cópias**, só no PC e para o administrador.

### Copiar as fotos para outro disco

1. Conecte um HD externo (ou use outro disco do PC).
2. Em **Cópia em outro disco**, clique em **Escolher o disco…**, abra a unidade e clique em **Copiar para cá**. A cópia fica na pasta `SmartPhoto-copia`; o resto do disco não é mexido.
3. A primeira cópia começa na hora e pode levar horas. Você pode continuar usando o SmartPhoto, ou clicar em **Parar**: ela continua de onde parou.

![Cópia em outro disco, cópia na nuvem e cópias do banco](img/copias.png)

Depois disso, só o que mudou é copiado:

- **Copiar sozinho** copia quando o disco é conectado e, se ele ficar conectado, uma vez por dia. **Copiar agora** copia na hora.
- Cada arquivo copiado é lido de volta e conferido.
- **Incluir as pastas adotadas** copia também as fotos que ficam fora da pasta da biblioteca.
- **Incluir usuários e configurações** leva também as chaves de acesso. Marque só se o disco ficar guardado com você.
- **Avisar na Biblioteca depois de** 14 dias sem cópia: mude o número se quiser.

A cópia não pode ficar no mesmo disco da biblioteca, numa pasta de rede nem na pasta do OneDrive. Para uma cópia no OneDrive, use a cópia na nuvem, abaixo.

> **O que você apaga:** quando uma foto sai da biblioteca de vez, ela vai para a pasta `Apagadas` da cópia e fica lá por 90 dias. Dá para pegá-la de volta pelo Windows Explorer.

### Conferir a cópia

**Conferir a cópia** relê todos os arquivos do disco da cópia e mostra os que estragaram. Depois, **Copiar agora** copia esses de novo. Com muitas fotos, pode levar horas.

### Usar a cópia se o disco do PC quebrar

1. Conecte o disco da cópia num PC com o SmartPhoto.
2. Copie a pasta `SmartPhoto-copia\Biblioteca` inteira para o disco interno, com a subpasta oculta `.smartphoto`.
3. No SmartPhoto, escolha essa pasta como biblioteca. Ele confere as fotos e refaz as miniaturas.

As pastas adotadas estão em `SmartPhoto-copia\Adotadas`: copie-as para o disco interno e adote-as de novo.

### Copiar as fotos para a nuvem

Além da cópia em outro disco, o SmartPhoto pode manter uma cópia no seu **OneDrive**. Ela protege contra o que atinge a casa toda, como roubo ou incêndio. Vem desligada, e nada é copiado enquanto você não ligar.

O envio é feito pelo programa do OneDrive que já vem no Windows: ele precisa estar aberto neste PC, com a sua conta.

1. Em **Cópia na nuvem**, veja a pasta sugerida e quanto a cópia ocuparia. Confira no OneDrive se há espaço.
2. Clique em **Usar esta pasta…**. Para outra pasta do OneDrive, use **Trocar…**.
3. Aparece a **chave da cópia na nuvem**. Imprima, ou salve em outro lugar que não seja este PC nem o OneDrive.
4. Digite o trecho da chave que a tela pede e clique em **Já guardei, continuar**. A cópia começa.

> **Atenção:** as fotos são criptografadas antes de ir para a pasta do OneDrive. Sem a chave e sem este PC, ninguém abre a cópia: nem você, nem a Microsoft. Ela não é a chave de recuperação da senha do SmartPhoto; são duas chaves diferentes.

A primeira cópia pode levar dias: 200 GB a 20 Mbit/s são cerca de 24 horas. Você pode usar o PC normalmente e até desligar: ela continua de onde parou. Depois que cada arquivo sobe, ele fica **somente na nuvem** e não ocupa o disco; enquanto isso, a cópia usa até cerca de 5 GB do disco por vez e sempre deixa 10 GB livres.

![Cópia na nuvem ligada](img/nuvem.png)

Depois da primeira vez, a cópia só roda quando você clicar:

- **Copiar agora** envia só o que é novo ou mudou. Se passarem 14 dias sem cópia, a Biblioteca avisa; você pode mudar o número.
- **Pausar** para a cópia até você clicar em **Continuar**.
- **Conferir a cópia** vê se todos os arquivos estão na nuvem, com o tamanho certo, sem baixar as fotos. O que faltar vai de novo na próxima cópia.
- **Incluir usuários e configurações** leva também as chaves de acesso ao SmartPhoto, criptografadas como as fotos.
- **Ver a chave…** mostra a chave de novo, no PC, com a sua senha.
- **Deixar de copiar…** esquece a pasta e a chave neste PC. O que está no OneDrive não é apagado.

A velocidade do envio é a do programa do OneDrive: para limitar, use as configurações dele.

Na pasta `SmartPhoto-nuvem`, os arquivos têm nomes embaralhados. Não mova, não renomeie nem apague nada ali.

Se a cópia não andar:

- **O OneDrive está fechado neste PC:** abra-o pelo menu Iniciar. A cópia continua sozinha.
- **Nenhum arquivo termina de subir:** veja no ícone da nuvem, ao lado do relógio, se o OneDrive está pausado, sem internet ou sem espaço. Vídeos grandes demoram.
- **A pasta da cópia não está no lugar:** veja se o OneDrive está com a mesma conta.

### Trazer de volta uma foto apagada, pela nuvem

O que sai da biblioteca de vez fica mais 90 dias na nuvem, assim como a versão anterior de uma foto que mudou.

1. Em **Cópia na nuvem**, na linha **Apagadas**, clique em **Ver…**.
2. Marque as fotos e clique em **Trazer de volta**. Elas voltam direto para a biblioteca.

### Trazer a biblioteca da nuvem num PC novo

Você precisa da conta do OneDrive e da chave da cópia na nuvem.

1. No PC novo, entre no OneDrive do Windows com a mesma conta e espere a pasta `SmartPhoto-nuvem` aparecer.
2. Instale o SmartPhoto e crie o seu acesso.
3. Na tela em que ele pede a pasta da biblioteca, clique em **Trazer da nuvem…**. Ele procura a cópia no OneDrive; se ela não estiver no lugar de costume, escolha a pasta.
4. Digite a chave, escolha uma pasta vazia e clique em **Trazer as fotos**.

![Trazer a biblioteca da nuvem](img/nuvem-restaurar.png)

O OneDrive traz cada arquivo da nuvem, e o SmartPhoto confere. No fim, a biblioteca abre sozinha, com álbuns, pessoas e tags; as miniaturas são refeitas. Se parar no meio, escolha a mesma pasta para continuar.

- As pastas adotadas ficam ao lado da biblioteca, numa pasta com o mesmo nome e `-adotadas` no fim.
- Se você copiava usuários e configurações, eles ficam numa pasta com `-dados` no fim, só para consulta: os usuários do PC novo são os que você criar nele.
- A cópia na nuvem passa a ser do PC novo. Se o antigo ainda funcionar, ele para de copiar.

O botão aparece também quando a biblioteca não abre, por exemplo depois de trocar um disco quebrado.

### Restaurar o banco

O banco guarda álbuns, pessoas, tags e tudo o que o SmartPhoto sabe das fotos. Ele é copiado uma vez por dia, no mesmo disco da biblioteca. Ficam 7 cópias diárias e 4 semanais.

1. Em **Cópias do banco**, escolha o dia e clique em **Restaurar…**.
2. Confirme em **Restaurar**.

Nenhuma foto é apagada, e o banco atual é guardado antes. Depois, o SmartPhoto confere as fotos do disco: as que entraram depois da cópia são incluídas de novo, e tags, álbuns, pessoas, descrições, datas e locais voltam pelos arquivos `.xmp`. Configurações da biblioteca mudadas depois da cópia precisam ser refeitas.

## Problemas comuns

### Fotos HEIC ou vídeos não aparecem

Se aparecer o aviso **Falta uma extensão do Windows**:

1. Instale da Microsoft Store as **Extensões de Imagem HEIF** e, para vídeos HEVC, as **Extensões de Vídeo HEVC**.
2. Volte ao SmartPhoto e clique em **Tentar de novo** no aviso.

As fotos já estavam importadas; as miniaturas e prévias aparecem depois disso.

### O celular mostra "endereço que não é deste PC"

O endereço salvo no celular não é mais o do PC (o roteador deu outro IP, por exemplo). A página mostra os endereços certos: abra um deles. Para não acontecer de novo, reserve um IP fixo para o PC no roteador.

Se a tela ficar preta ou não abrir, confira se o endereço começa com **https://** e termina em **:8761**: o endereço com **:8760** só funciona no próprio PC.

### A tela ficou em "Atualizando…"

Espere alguns minutos. Se nada mudar, clique com o botão direito no ícone da bandeja, escolha **Encerrar** e abra o **SmartPhoto.exe** de novo: ele já abre na versão nova (ou na anterior, se a nova não funcionou).

### A biblioteca não abriu

Aparece quando o disco da biblioteca não está conectado ou outro SmartPhoto está usando a mesma pasta. Confira o disco e clique em **Tentar de novo**, ou use **Escolher outra pasta**.

Se a mensagem diz que o banco de dados está danificado, as suas fotos continuam na pasta. Clique em **Restaurar esta cópia** para voltar à cópia mais recente do banco, ou em **Ver outras** para escolher o dia.

### Uma tarefa ficou com erro

No aviso das tarefas, no topo, passe o mouse e clique em **Tentar de novo**. Se o erro continuar, os detalhes ficam nos arquivos da pasta `dados\logs`, dentro da pasta do SmartPhoto.

## Onde ficam os arquivos e backup

### Onde fica cada coisa

- **Suas fotos**: na pasta da biblioteca que você escolheu, organizadas pela regra de pastas. Fotos de pastas adotadas ficam onde sempre estiveram.
- **Fotos esperando na Entrada**: na pasta `Entrada`, dentro da pasta da biblioteca. Elas também vão para as cópias de segurança.
- **Banco, miniaturas e rostos**: na subpasta oculta `.smartphoto`, dentro da pasta da biblioteca. A lixeira do SmartPhoto também fica lá.
- **Tags, álbuns, pessoas, animais e correções**: também em arquivos `.xmp` ao lado de cada foto, para outros programas lerem.
- **Configurações do app**: na pasta `dados`, dentro da pasta do SmartPhoto (junto com os registros de erro, em `dados\logs`).
- **Chave da cópia na nuvem**, se ela estiver ligada: em `dados\nuvem-….segredo`, cifrado pelo Windows. O arquivo só abre neste PC.
- **Usuários, senhas e sessões**: em `dados\acesso.db` e `dados\acesso.chave` (as senhas ficam guardadas só como resumo cifrado, nunca em texto).
- **Originais de fotos editadas**: continuam na mesma pasta, ao lado da cópia `(editada).jpg`. No SmartPhoto aparece só a editada; no Windows Explorer você vê as duas.

### Como fazer backup

O jeito mais simples são as cópias automáticas em outro disco e na nuvem (veja Cópias de segurança). Para copiar tudo à mão:

1. Encerre o SmartPhoto (botão direito no ícone da bandeja › **Encerrar**, ou **Parar o serviço** se ele estiver rodando como serviço).
2. Copie a pasta da biblioteca inteira, **incluindo a subpasta oculta `.smartphoto`**, para um HD externo.
3. Copie também a pasta `dados` do SmartPhoto, se quiser guardar as configurações e os usuários.

As cópias diárias do banco, e as feitas antes de reorganizar ou atualizar, ficam dentro de `.smartphoto\backups`.

### Mudar o SmartPhoto de lugar

- **A pasta do programa** (onde está o SmartPhoto.exe): encerre o SmartPhoto, mova a pasta inteira e abra o **SmartPhoto.exe** no lugar novo. Se ele roda como serviço, desligue o serviço antes e ligue de novo depois. Se usa **Iniciar com o Windows**, desligue e ligue a opção no lugar novo.
- **A pasta da biblioteca**: encerre o SmartPhoto, mova a pasta inteira (com a `.smartphoto`) e, ao abrir, use **Escolher outra pasta** ou **Trocar biblioteca** apontando para o lugar novo.
