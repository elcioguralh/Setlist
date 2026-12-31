# Setlist Palco

App web (PWA) para gerenciar setlists de show, com letras, controle por pedal Bluetooth e temas para palco. Depois de instalado, funciona **100% sem internet**.

## Arquivos
- `index.html` — o app (tudo em um arquivo só, sem dependências externas)
- `manifest.json`, `sw.js`, `icon.svg` — permitem instalar como app de verdade (ícone na tela, tela cheia, offline)

## Como instalar no celular/tablet Android

Para o Android oferecer "Instalar app" (e não só um atalho), os arquivos precisam estar num endereço `http://` ou `https://` — não funciona 100% clicando direto no arquivo (`file://`). Isso é uma exigência do próprio Android/Chrome, não do app. Depois de instalado, ele roda **sem internet**, sempre. Três formas simples, escolha uma:

### Opção A — GitHub Pages (grátis, mais prático)
1. Crie uma conta no GitHub (github.com) e um repositório novo.
2. Suba os 4 arquivos (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) para o repositório.
3. Em **Settings → Pages**, ative o GitHub Pages para a branch principal.
4. Acesse a URL gerada (algo como `https://seuusuario.github.io/seurepo/`) pelo Chrome do celular.
5. Toque no menu (⋮) → **"Instalar app"** ou **"Adicionar à tela inicial"**.
6. Pronto — ícone na tela, abre em tela cheia, e a partir daí funciona sem internet (inclusive em modo avião).

### Opção B — Servidor local no próprio celular (sem precisar de conta em nada)
1. Instale o app **Termux** (Android) pela F-Droid.
2. Copie a pasta do app para o celular (ex: via cabo USB ou Google Drive).
3. No Termux: `pkg install python` e depois, dentro da pasta do app, `python -m http.server 8080`.
4. Abra `http://localhost:8080` no Chrome do celular e instale como nas etapas acima.
5. Depois de instalado, pode até desligar o Termux — o app já ficou salvo offline pelo navegador.

### Opção C — Uso rápido sem instalar "de verdade"
Abra o `index.html` direto no navegador do celular (mandando o arquivo por WhatsApp/e-mail para si mesmo e abrindo). Funciona perfeitamente para tocar, mas o atalho criado será só uma aba do navegador, sem tela cheia total. Os dados (setlists, letras) ficam salvos no aparelho normalmente.

### Tablets e outros navegadores
O processo é o mesmo (Chrome/Edge no Android; no iPad, usar o Safari e "Adicionar à Tela de Início" — funciona de forma parecida).

## Como usar

**Criar um setlist:** tela inicial → "Novo setlist" → dê um nome (ex: nome do show/data).

**Adicionar músicas:**
- Manual: dentro do setlist, "Adicionar música" → preencha título, artista, tom, BPM, notas e a letra.
- Colando do Spotify: dentro do setlist, "Colar do Spotify" → no Spotify, selecione as músicas da playlist, clique com o botão direito → Copiar → cole no app → "Adicionar". O app tenta separar título/artista automaticamente; depois é só abrir cada música para colar a letra, se quiser.

**Reordenar:** use as setas ↑ ↓ ao lado de cada música na lista do setlist.

**Modo Palco:** dentro do setlist, toque em "▶ Palco". Mostra a lista de músicas em destaque, para navegar e tocar em qual vai entocar. Toque na música destacada (ou aperte Enter) para abrir a letra.

**Visualização da letra:** mostra 3 linhas por vez (ajustável em Ajustes ⚙, de 1 a 8 linhas). Avance/retroceda entre trechos; ao chegar no fim da letra, avança automaticamente para a próxima música do setlist.

**Temas para palco (⚙ Ajustes):**
- Escuro — fundo preto, detalhe em âmbar.
- Monocromático (preto/branco) — sem nenhuma cor, contraste máximo, ideal sob luz colorida de palco.
- Monocromático claro — fundo branco, para ambientes muito escuros ou telas que refletem luz.

**Tamanho da letra:** também em Ajustes, de Pequena a Extra grande.

## Controles por pedal Bluetooth

Pedais Bluetooth de página (para partitura) normalmente emulam teclas de teclado — geralmente setas, Page Up/Down, Enter ou Espaço. O app já responde a todas essas teclas, então basta parear o pedal ao celular/tablet como um teclado Bluetooth comum; nenhuma configuração adicional é necessária.

| Tecla | Ação |
|---|---|
| ↓ / → / Page Down | Próxima música (no palco) / próximo trecho da letra |
| ↑ / ← / Page Up | Música anterior (no palco) / trecho anterior da letra |
| Enter / Espaço | Abrir a letra da música selecionada / avançar trecho |
| Esc / Backspace | Voltar |
| Toque na tela | Metade direita = avança, metade esquerda = volta (na letra) |

Se o seu pedal usa outras teclas específicas (alguns modelos permitem configurar quais teclas ele envia), configure-o para emular Seta ou Page Up/Down — isso garante compatibilidade total.

## Como atualizar o app já publicado (sem perder os setlists)

Quando eu te mandar uma nova versão dos arquivos:
1. No GitHub, vá até o repositório → **Add file → Upload files**
2. Suba os arquivos novos com os **mesmos nomes** (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) — o GitHub substitui os antigos automaticamente
3. Espere 1–2 minutos pro GitHub Pages atualizar
4. No celular, **feche o app por completo** (deslize para fechar, não só minimize) e abra de novo. Se ainda aparecer a versão antiga, feche e abra mais uma vez — o app verifica por atualização assim que abre.

Os seus setlists e músicas **não são apagados** nesse processo — eles ficam guardados separadamente dos arquivos do app. Ainda assim, antes de qualquer atualização grande, é uma boa prática ir em **Ajustes ⚙ → Exportar** e guardar esse arquivo de backup, só por segurança.

## Sincronizar entre celular e computador (PC)

Não existe uma nuvem automática — a sincronização é manual, mas simples:
1. No PC, abra a mesma URL do app (a do GitHub Pages) num navegador normal
2. Monte ou edite o setlist com calma, usando teclado e tela grande
3. Vá em **Ajustes ⚙ → Exportar** — isso baixa um arquivo `setlist-backup.json`
4. Leve esse arquivo pro celular (AirDrop, e-mail, iCloud Drive, WhatsApp — qualquer meio)
5. No celular, abra o app → **Ajustes ⚙ → Importar** → selecione o arquivo

Isso substitui os dados do celular pelos do arquivo importado — é uma via de mão única por vez (não mescla os dois), então sempre importe a versão mais atualizada.

## Letra x Cifra, destaque e alinhamento

- Cada música agora tem dois campos de texto separados: **Letra** e **Cifra**. No modo Palco, ao abrir a música aparecem dois botões no topo, **Letra** e **Cifra**, para alternar entre as duas telas. Os mesmos controles (setas, Page Up/Down, Enter, Espaço, pedal Bluetooth) navegam a que estiver ativa no momento.
- **Cifra**: o espaçamento colado é sempre preservado exatamente como veio (fonte de largura fixa), pra não desalinhar os acordes. Não tem opção de alinhamento — é sempre a esquerda, do jeito que foi colada.
- **Letra**: o alinhamento padrão continua centralizado, mas dá pra mudar por música (Esquerda/Centro/Direita) no campo "Alinhamento da letra", na tela de edição da música.
- **Destaque (negrito)**: para destacar um trecho (ex: o refrão), envolva o texto com `**` na hora de editar a letra ou a cifra. Exemplo: digitar `**Refrão**` numa linha faz ela aparecer em negrito e na cor de destaque no modo Palco.
- No rodapé da tela de Letra/Cifra agora aparece **">> Nome da próxima música"**, pra você já saber o que vem a seguir sem precisar sair da tela.

## Tamanhos de fonte individuais (modo Palco)

Em **Ajustes ⚙** dá pra ajustar separadamente: tamanho da Letra, tamanho da Cifra, e no modo Palco (a lista de músicas do show) o tamanho do nome da música, do artista/lista, da tonalidade e das notas do show — cada um com seu próprio controle A− / A+.

## Sincronizar automaticamente entre dispositivos (PC ↔ celular)

Isso é opcional — sem configurar nada aqui, o app continua funcionando exatamente como sempre (local, offline, exportar/importar manual). Mas se você quiser que o setlist se mantenha sincronizado sozinho entre o PC e o celular, sem precisar exportar/importar toda vez, siga este passo a passo. Leva uns 10 minutos, uma vez só.

**Importante sobre privacidade:** os dados ficam guardados num repositório **separado e privado** do GitHub — não no mesmo repositório público onde está o app. Assim, ninguém além de quem tiver o token consegue ver ou editar seu setlist, mesmo que descubram o link do app.

### 1. Criar o repositório privado (só uma vez)
1. No GitHub, toque no **+** → **New repository**
2. Nome sugerido: `setlist-dados`
3. Marque como **Private** (importante — diferente do repositório do app, que é público)
4. Não marque nenhuma outra opção
5. Toque em **Create repository**

### 2. Gerar o token de acesso (só uma vez)
1. No GitHub: toque no seu ícone de perfil → **Settings**
2. Role até **Developer settings** (geralmente no fim do menu)
3. **Personal access tokens → Fine-grained tokens → Generate new token**
4. Dê um nome (ex: "Setlist Palco - sync")
5. Em **Repository access**, escolha **Only select repositories** e selecione o `setlist-dados` que você criou
6. Em **Permissions → Repository permissions**, encontre **Contents** e mude de "No access" para **Read and write**
7. Toque em **Generate token**
8. **Copie o token na hora** — o GitHub só mostra ele uma vez. Cole num app de notas temporariamente se precisar, até configurar no app.

### 3. Configurar no app (fazer em CADA aparelho que você quer sincronizado)
1. Abra o app → Ajustes ⚙ → seção "Sincronização entre dispositivos (GitHub)"
2. **Token de acesso:** cole o token gerado no passo 2
3. **Repositório:** digite `seu-usuario/setlist-dados` (troque pelo seu usuário do GitHub)
4. Toque em **Salvar**

Repita esses 4 passos no PC e no celular, usando o **mesmo token e mesmo repositório** nos dois. A partir daí, o app sincroniza sozinho toda vez que abrir com internet.

### Como funciona no dia a dia
- **Abriu o app com internet, sem ter mexido em nada desde a última sincronização:** puxa a versão mais nova sozinho, sem perguntar nada.
- **Você editou algo neste aparelho e o outro lado não mudou:** envia sua edição sozinho, sem perguntar nada.
- **Os dois lados mudaram desde a última sincronização (situação rara):** o app NÃO decide sozinho — aparece uma faixa no topo da tela perguntando se você quer manter a versão daqui ou usar a do GitHub. Nada é sobrescrito sem sua confirmação.
- **Sem internet, ou GitHub fora do ar:** o app simplesmente não tenta, e segue funcionando 100% offline com os dados que já tem salvos — nenhum risco pro uso no palco.
- **Durante uma apresentação (modo Palco ou Letra/Cifra aberto):** o app nunca troca o setlist debaixo do seu dedo. Se uma sincronização automática encontrar uma versão nova nesse momento, ela fica "guardada" e só é aplicada quando você sair de volta pra tela de setlist.
- Também existe um botão **"🔄 Sincronizar agora"** em Ajustes, pra forçar quando quiser.

### Segurança do token
- O **token** dá acesso de escrita ao repositório `setlist-dados` — trate como uma senha, nunca compartilhe com a banda.
- O arquivo de **backup `.json`** (Exportar/Importar) continua sendo o jeito certo de compartilhar o setlist com os colegas — esse nunca contém o token, é seguro de enviar por WhatsApp/e-mail.
- Se quiser desativar a sincronização num aparelho, use o botão **Desativar** em Ajustes — isso apaga o token salvo ali (não afeta o que já está no GitHub nem os outros aparelhos).

## Outros ajustes desta versão

- **Tamanho da letra/cifra por música:** na tela de Letra/Cifra, entre o botão "← Palco" e o ícone de Ajustes, agora tem um botão **"A"**. Toque nele para alternar o tamanho só daquela música entre Padrão, Pequena, Grande e Extra Grande — útil quando uma letra específica está maior ou menor do que você gostaria, sem precisar mudar o tamanho padrão de todas as outras.
- **Nome da próxima música maior:** o texto ">> Nome da música" no rodapé da Letra/Cifra está 50% maior, mais fácil de ler de relance durante o show.

## Novidades desta versão

### Arrastar e soltar para reordenar
Na lista de músicas do setlist, segure o ícone **⠿** à esquerda de cada música e arraste pra cima/baixo pra reordenar. As setas ↑↓ continuam funcionando do mesmo jeito, como alternativa.

### Copiar músicas entre setlists
Dentro de um setlist, toque em **"☑ Selecionar"** → marque uma ou várias músicas → **"Copiar para..."** → escolha um setlist existente ou **"Novo setlist com estas músicas"**.

Importante: a cópia usa a **mesma música** nos dois setlists (é o mesmo modelo do "Duplicar setlist" que já existia) — se você editar a letra, cifra, tom etc. dela em um setlist, a mudança aparece em todos os outros lugares onde ela também estiver. Isso é ótimo pra manter tudo consistente (corrige uma vez, corrige em todo lugar), mas se um dia você precisar de uma versão realmente independente por setlist, me avise que dá pra mudar esse comportamento.

### Partitura (PDF ou imagem)
Na edição da música, novo campo **🎵 Partitura** — anexe um PDF, PNG ou JPG. No modo Palco, agora tem uma terceira aba **🎵** ao lado de Letra e Cifra, pra visualizar a partitura com os mesmos controles de pedal/teclado (como ela não tem "linhas" pra paginar, cada toque de avançar/voltar já pula pra próxima/anterior música).

**Atenção, isso é diferente das outras informações:** a partitura fica guardada **só neste aparelho**, num espaço de armazenamento maior e separado (criei essa estrutura nova especialmente pra caber arquivo grande sem quebrar nada do que já existia). Ela **não é enviada pela sincronização automática do GitHub** (arquivos de imagem/PDF são grandes demais pra essa forma de sincronizar) — se quiser a mesma partitura no celular e no PC, anexe o arquivo separadamente em cada aparelho.

### Tela sempre ativa durante o show
Agora, ao entrar no **Modo Palco**, o app tenta automaticamente manter a tela ligada (sem escurecer/bloquear sozinha), usando um recurso nativo do navegador — sem precisar de nenhum ajuste ou botão extra. Ela libera essa trava automaticamente quando você sai de volta pra tela de Setlist.

Um ícone de olho (👁) discreto aparece ao lado do ⚙ quando a trava está ativa.

**Limitações que preciso ser honesto sobre:**
- No **Android** (Chrome), funciona de forma confiável.
- No **iPhone**, esse recurso é recente: só funciona em apps instalados na tela (como o seu) a partir do **iOS 18.4**. Em versões mais antigas, o iOS simplesmente não é capaz de manter a tela ligada nesse cenário. Há também relatos (não totalmente confirmados) de instabilidade em versões beta bem recentes.
- Se o **Modo de Baixo Consumo/Economia de Energia** estiver ligado no iPhone, ele costuma bloquear esse recurso mesmo em versões que deveriam suportar.
- Se o app não conseguir manter a tela ativa, aparece um aviso discreto (uma faixa no topo, dispensável) sugerindo ajustar manualmente o bloqueio automático de tela nas configurações do sistema antes do show — nada quebra, é só um lembrete.

**Recomendação prática:** antes de um show importante, vale testar previamente se a tela do seu iPhone realmente fica ligada sozinha no Modo Palco. Se não ficar, ajustar manualmente o tempo de bloqueio automático (Ajustes do iPhone → Tela e Brilho → Bloqueio Automático → Nunca, durante o show) continua sendo a forma 100% garantida, independente de versão do iOS.

## Novidades desta versão

### Arrastar e soltar para reordenar
Na lista de músicas do setlist, cada linha agora tem uma alça **⠿** à esquerda. Pressione e segure nela para arrastar a música pra nova posição (funciona com o dedo no celular e com o mouse no PC). As setas ↑ ↓ continuam funcionando do mesmo jeito, como alternativa.

### Copiar músicas entre setlists
Dentro de um setlist, toque em **"☑ Selecionar"** (só aparece se o setlist já tiver músicas). Toque nas músicas que quiser marcar, depois em **"Copiar para..."** — escolha um setlist existente ou **"+ Novo setlist com estas músicas"**.

**Importante sobre como funciona:** a cópia usa a mesma música (não duplica os dados) — é o mesmo comportamento de "Duplicar setlist" que já existia. Ou seja, se depois você editar a letra, cifra ou qualquer campo dessa música num setlist, a mudança aparece em todos os outros setlists que também a usam. Se um dia precisar que sejam versões totalmente independentes (editáveis sem afetar uma à outra), me avise que eu ajusto.

### Partitura (PDF ou imagem)
Na tela de editar música, novo campo **"🎵 Partitura"** — anexe um PDF ou imagem (PNG/JPG). No modo Palco, aparece um terceiro botão **🎵** ao lado de Letra/Cifra pra alternar. Pedal/teclado (setas, Page Up/Down) navegam para a próxima/anterior música nesse modo, já que a partitura é exibida inteira, sem paginação por linhas.

**Atenção — isso NÃO sincroniza automaticamente entre dispositivos.** Arquivos de partitura são grandes demais para a sincronização via GitHub que configuramos (que tem limite de 1MB por arquivo, ótimo pra texto, pequeno demais pra PDF/imagem). Cada aparelho precisa ter o arquivo anexado separadamente — é a única informação que fica de fora da sincronização automática; tudo o resto (letra, cifra, tom, notas, ordem das músicas) sincroniza normalmente.

### Tela sempre ativa (Wake Lock) durante o show
Ao entrar no **Modo Palco**, o app agora tenta manter a tela ligada automaticamente, sem precisar mexer nas configurações do celular — e libera essa trava sozinho ao sair de volta pra lista de setlists. Um pequeno ícone de olho (👁) aparece no topo da tela quando está ativo.

**Limitações importantes que preciso ser transparente:**
- **Android (Chrome):** funciona bem e de forma estável.
- **iPhone:** esse recurso é recente da Apple e só funciona de forma confiável em apps instalados na Tela de Início a partir do **iOS 18.4**. Em versões mais antigas (16.4 a 18.3), funciona no Safari normal, mas **não** no app instalado — é uma limitação do próprio iOS, não do nosso app. Já houve inclusive relatos de instabilidade em versões bem recentes do iOS.
- **Modo de Baixo Consumo/Economia de Energia** no iPhone costuma bloquear esse recurso mesmo em iOS atualizado — vale desligar antes do show, por precaução.
- Se o app não conseguir manter a tela ligada (navegador sem suporte, ou o sistema recusar), aparece um aviso discreto no topo da tela sugerindo ajustar manualmente o bloqueio automático nas configurações do sistema — nada trava ou quebra, é só um lembrete.

**Recomendação prática:** antes de um show importante, ainda vale a pena ajustar manualmente o tempo de bloqueio de tela do celular (deixar mais longo) como reforço, principalmente no iPhone — trate o Wake Lock automático como um "bônus" que funciona na maioria das vezes, não como garantia absoluta em todo aparelho/versão de iOS.

### Imprimir o setlist
Dentro de um setlist (com pelo menos uma música), toque em **"🖨 Imprimir"**. Abre uma tela de opções:
- **Colunas:** 1, 2 ou 3 — a lista se distribui sozinha entre elas
- **Orientação:** A4 retrato ou paisagem
- **Tamanho da fonte, cor do texto, cor da tonalidade, cor do BPM/notas:** cada um ajustável separadamente
- **Imprimir BPM e notas do show:** liga/desliga essa linha extra por música

Ao tocar em **"🖨 Imprimir"** dentro dessa tela, abre a caixa de impressão nativa do seu sistema (a mesma de qualquer site — funciona igual no Windows, iOS, Android, Chrome, Safari). Lá você também pode trocar tamanho de papel/orientação se quiser, e usar **"Salvar como PDF"** pra gerar um PDF sem precisar de impressora.

Só imprime a listagem (nome, artista, tom, BPM, notas) — não imprime letra, cifra ou partitura. Suas escolhas de estilo ficam salvas no aparelho pra próxima vez (não fazem parte da sincronização entre dispositivos, do mesmo jeito que tema e tamanho de fonte).

### Contagem de BPM com bolinhas (referência de andamento para o baterista)
Se a música tem **BPM** cadastrado, bolinhas coladinhas acendem uma de cada vez, como uma contagem, no andamento da música. **Cada música tem o seu compasso**, escolhido na edição da música, no campo **"Compasso"**, ao lado de Tom e BPM:
- **Binário (4):** 4 bolinhas (1 · 2 · 3 · 4)
- **Ternário (3):** 3 bolinhas (1 · 2 · 3)

Músicas novas (e as que você já tinha cadastrado) começam como **Binário (4)**. Para uma valsa, por exemplo, abra a música, mude "Compasso" para Ternário (3) e salve. Esse campo **sincroniza** junto com o resto do conteúdo da música.

Onde aparecem:
- no **modo Palco**, na música selecionada, na linha do "120 bpm" (muda sozinho ao trocar de música);
- no cabeçalho das telas de **Letra, Cifra e Partitura**, na linha do artista, à direita.

**Em Ajustes ⚙ → BPM — contagem de bolinhas** você escolhe: ativar/desativar, **tamanho** (de cada bolinha), **cor da 1ª bolinha** (a "cabeça do ritmo"), **cor das demais** e **estilo** (liga/desliga ou pulso suave), com pré-visualização do binário e do ternário. Vem ativada por padrão, em âmbar.

- **Cor da 1ª bolinha:** por padrão ela tem a mesma cor das outras. Escolha uma cor própria para destacar a cabeça do ritmo; o botão **"Igual às outras"** desfaz isso.

Detalhes:
- Aceita BPM numérico entre 30 e 300 (ex: `120` ou `120 bpm`). Músicas sem BPM, ou com algo como `120-130`, não mostram as bolinhas.
- É uma referência **visual** (sem som). A contagem começa quando você seleciona a música, não necessariamente no "1" da música — o baterista continua puxando o início.
- A contagem não reinicia quando você avança a letra pelo pedal — só reinicia ao trocar de música, mudar o BPM ou mudar o compasso dela.
- Tamanhos grandes aumentam a altura do cabeçalho da Letra/Cifra.
- As preferências de Ajustes (cores, tamanho, estilo) ficam salvas só no aparelho, como tema e tamanho de fonte.

### Tap tempo (definir o BPM batendo no ritmo)
Bata no botão **Tap** no andamento da música e o app calcula o BPM e **grava sozinho na música**. Está em dois lugares (na lista do setlist não há mais BPM nem Tap, só o tom):
1. **Edição da música:** botão **Tap** logo abaixo do campo BPM. O campo é preenchido; se a música já existe, o valor também é gravado nela na hora. Numa música nova, o valor fica no campo e entra quando você tocar em **Salvar**.
2. **Modo Palco:** **segure por cerca de 1 segundo** o texto do BPM (ex: "120 bpm") da música: ele vira um botão **TAP** por alguns segundos. Bata no ritmo; ao ficar 4 segundos sem bater, volta ao normal sozinho. Navegar pelo pedal/setas também cancela.

Como calcula:
- precisa de pelo menos **3 toques**; usa a média dos últimos 8 toques;
- uma pausa de mais de 2 segundos recomeça a contagem;
- valores fora de 30 a 300 BPM e toques duplos acidentais são ignorados;
- o botão mostra o valor enquanto você bate (ex: "Tap · 118").

No Palco, só dá para usar o Tap em músicas que **já mostram BPM** (é onde se segura). Para músicas sem BPM, use o Tap na edição da música.

### Modo tela inteira (Letras e Cifras)
Em **Ajustes ⚙ → "Ativar modo tela inteira para:"** há dois botões independentes, **Letras** e **Cifras**. Com o modo ligado, a letra (ou a cifra) aparece **inteira numa tela só**, com o tamanho ajustado sozinho — nunca maior que o tamanho configurado (ou o do botão "A" da música) e **nunca menor que 12**. Avançar pelo pedal vai direto para a próxima música.

- **2 colunas quando necessário:** se a música não couber em 1 coluna com tamanho 12 ou mais, o app divide em **2 colunas**. A divisão é sempre **entre linhas** (nunca quebra uma linha) e a cifra mantém o espaçamento exatamente como foi colada. Nas cifras, o corte evita separar a linha de acordes da letra que está embaixo dela, e prefere cortar num espaço entre estrofes.
- **Quando nem 2 colunas cabem em 12:** em vez de esconder o final da música, o app mostra **aquela música por partes** (como no modo normal, com as "Linhas por tela" dos Ajustes) e avisa uma vez com "Longa demais para a tela inteira". Girar o aparelho ou mudar os ajustes faz o app tentar de novo a tela inteira.
- Cifras e letras longas quase sempre caem em "por partes" em **celular**; em **tablet** e com o celular deitado a chance de caber é bem maior.

### Texto sempre abaixo do cabeçalho
Nas telas de Letra e Cifra (modo por partes), se o texto não couber na área (letra grande, linhas longas, celular deitado), ele **diminui até caber (mínimo 12)** em vez de subir por baixo do cabeçalho. O texto sempre começa logo abaixo das informações da música. Se você muda o tamanho nos Ajustes com a tela aberta, ela atualiza na hora.

### Nomes de música com até 17 caracteres
Na lista do setlist e no modo Palco, o nome da música mostra só os **17 primeiros caracteres**, para a lista ficar mais limpa. É só na exibição: o nome completo continua salvo (aparece ao segurar o cursor sobre ele no computador), e nas telas de Letra/Cifra, na edição e na impressão o nome continua inteiro.

### Incluir música acima ou abaixo (segurar o nome)
Na **lista de um setlist**, **segure o nome de uma música por cerca de meio segundo** (o aparelho vibra de leve, quando suporta). Abre um menu com **＋ Música acima** e **＋ Música abaixo**. Escolha uma e digite o nome da música:
- **Se existir em algum setlist seu**, ela aparece na lista de resultados enquanto você digita (mostrando artista, tom, BPM e **em quais setlists ela está**). Toque no resultado e a música é inserida **exatamente acima ou abaixo** daquela que você segurou, com **todos os dados** (letra, cifra, tom, BPM, notas, partitura).
- **Se não existir**, toque em **＋ Criar nova música "…"** (ou aperte Enter, quando não houver nenhum resultado). Ela é criada vazia, só com o nome, na posição escolhida — você completa depois, tocando nela.

Detalhes:
- A busca ignora **maiúsculas, acentos e pontuação** ("hey good lookin" acha "HEY, GOOD LOOKIN'") e aceita as palavras em **qualquer ordem**.
- Procura nas músicas que **estão em algum setlist**. Uma música que você já tirou de todos os setlists não aparece (use o ↶ Desfazer logo após tirar, ou crie de novo).
- Uma música **que já está neste setlist** aparece apagada ("Já está neste setlist") e não pode ser adicionada duas vezes.
- Quando existem resultados parecidos, **Enter não cria nada sozinho** (só esconde o teclado); para criar mesmo assim, use o botão **＋ Criar nova música**.
- É a **mesma música** nos dois setlists (como em "Copiar para…"): se você editar a letra, a cifra ou as notas dela em um setlist, muda em todos onde ela estiver. Para uma versão independente, crie uma música nova.
- Dá para desfazer pelo **↶** ("Adicionar … acima de …" / "Criar … abaixo de …").
- Um toque rápido no nome continua abrindo a edição da música; **rolar a lista** não dispara o menu. No modo "Selecionar" o gesto fica desligado.

### Desfazer (↶)
Um botão **↶** discreto aparece no canto superior direito, ao lado da engrenagem, nas telas **Meus Setlists**, **lista do setlist**, **edição da música** e **modo Palco**. Ele só aparece quando há algo para desfazer (senão não ocupa espaço), e ao segurar o dedo/mouse sobre ele aparece o que será desfeito.

O que o Desfazer cobre (até as **últimas 40 ações**):
- criar, renomear, duplicar e excluir setlists;
- adicionar, editar e excluir músicas (todos os campos: letra, cifra, tom, BPM, notas, compasso etc.);
- mover (↑ ↓ ou arrastar) e remover músicas do setlist;
- copiar músicas entre setlists, colar do Spotify e importar backup;
- tamanho da letra pelo botão "A" e BPM pelo Tap tempo (uma sessão de batidas vale uma ação);
- **partituras:** anexar, trocar e remover o arquivo, e excluir uma música que tem partitura — o arquivo antigo volta junto.

Detalhes importantes:
- **Modo Palco:** como um toque sem querer não pode mexer no setlist durante o show, o app **pergunta antes de desfazer** ("Desfazer: Mover música?"). Nas outras telas desfaz direto e mostra um aviso "Desfeito: …".
- **Tela de edição da música:** se você já digitou algo e ainda não salvou, o que está digitado é **mantido** quando você desfaz uma ação anterior.
- O histórico fica **só na memória**: ao fechar e reabrir o app, ele começa vazio. Se você puxar uma versão mais nova do GitHub (sincronização), o histórico também é **limpo** — assim, uma ação antiga nunca sobrescreve dados novos que vieram de outro aparelho.
- Ao desfazer, a música/setlist volta ao estado anterior e isso conta como mudança para a sincronização (será enviada no próximo sync).
- **Não são desfeitos:** ajustes de aparência (tema, tamanhos de fonte, cores, opções de impressão e da bolinha de BPM). Ao desfazer uma importação de backup, voltam os setlists e músicas, mas não as preferências de tela que o backup tenha alterado.
- Não aparece nas telas de Letra/Cifra/Partitura nem na de colar músicas, para não ocupar espaço nem correr risco durante a apresentação.

### Qual aba abre primeiro no Palco
Em **Ajustes ⚙ → "Ao abrir uma música no Palco, mostrar primeiro"** escolha **Letra**, **Cifra** ou **🎵 Partitura**. Vale ao tocar na música selecionada (ou apertar Enter/Espaço). Se a música não tiver o que você escolheu, abre o primeiro que ela tiver (letra, depois cifra, depois partitura). O padrão é Letra, igual ao comportamento anterior. Essa preferência fica salva só no aparelho.

## Backup e transferência entre aparelhos

Em Ajustes ⚙ → Backup → **Exportar**, gera um arquivo `.json` com todos os seus setlists e letras. Para levar para outro celular/tablet, use **Importar** com esse mesmo arquivo. Os dados ficam salvos localmente no navegador (não são enviados para nenhum servidor) — por isso o backup manual é recomendado antes de trocar de aparelho, limpar o navegador, ou reinstalar.
