# Bolacha Studio — histórico de versões / version history

## 2026.12.26 — 2026-12-26

- O registro da geração sai todo no idioma do app: a linha do código de conferência da imagem e os avisos de arquivos que faltam saíam em parte em inglês.
- *The build log comes out wholly in the language of the app: the line about the image's check code and the messages about missing files were partly in English.*
- Nomes com apóstrofo aparecem inteiros no registro da geração.
- *Names with an apostrophe show whole in the build log.*
- Guias: na primeira vez, o macOS pode bloquear o .dmg além do app; os dois são liberados do mesmo jeito.
- *Guides: macOS may block the .dmg as well as the app the first time; both are allowed the same way.*

## 2026.12.25-3 — 2026-12-25

- Menus em camadas (.psd): importar um não troca mais as imagens do menu de outro projeto, e atualizar mantém o som, a legenda e as setas de cada botão.
- *Layered menus (.psd): importing one no longer replaces the menu pictures of another project, and updating it keeps each button's sound, subtitle and arrows.*
- Capítulos acrescentados, movidos ou apagados: botões, listas de cenas e imagens de capítulo continuam nas cenas certas. Capítulos com nome seu ficam com o nome.
- *Chapters added, moved or deleted: buttons, scene lists and chapter pictures stay on their scenes. Chapters you named keep their names.*
- Blu-ray: um disco cheio agora guarda espaço para o empacotamento (podia sair cerca de 2% maior que o disco), e as cópias preparadas contam também o som.
- *Blu-ray: a full disc now leaves room for its packing (it could come out about 2% too big to burn), and prepared copies count their sound too.*
- Um arquivo que falta numa linha do tempo de vários clipes agora para a geração, em vez de deixar um buraco no filme.
- *A file missing from a timeline of several clips now stops the build instead of leaving a hole in the film.*
- DVD: um arquivo na cadência de cinema usado sem transcodificar volta a gerar o disco, e um botão desenhado além da borda do menu não faz mais a geração falhar.
- *DVD: a film-rate file used without transcoding builds again, and a button drawn past the menu's edge no longer makes the build fail.*
- Preparar para o disco não trava mais com uma gravação danificada; uma cópia com taxa maior que a da linha do tempo não é mais usada.
- *Prepare for Disc Now no longer hangs on a damaged recording; a copy made at a higher bitrate than the timeline's is no longer used.*
- Legendas: arquivos com espaços nas linhas em branco são lidos certo, os tempos das legendas em imagem não atrasam mais, e uma fala que começa depois do fim não se perde.
- *Subtitles: files with spaces on their blank lines are read right, picture subtitle times no longer drift, and a line that starts after its end is no longer lost.*
- Menus: o que é digitado num botão não vai mais para outro. Itens colados em outro projeto não levam ligações para o que não existe lá.
- *Menus: what is typed for one button no longer goes to another. Items pasted into another project don't bring links to things that aren't there.*
- A apresentação de fotos volta a andar no monitor, o som não começa mais depois de sair da Prévia, e fechar o programa sempre pergunta sobre alterações não salvas.
- *A slideshow plays on the monitor again, sound no longer starts after leaving the Preview, and quitting always asks about unsaved changes.*
- O código da imagem não aparece mais para um projeto que já mudou.
- *The image's check code is no longer shown for a project that has changed.*

## 2026.12.25-2 — 2026-12-25

- DVD: uma legenda longa não impede mais a criação do disco. Algumas frases compridas numa linha só passavam do que o DVD permite, e a geração falhava; agora elas são ajustadas para caber, sem diferença visível. O Blu-ray não tinha esse problema.
- *DVD: a long subtitle line no longer stops the disc from being made. Some long sentences on one line held more than a DVD allows, and the build failed; they are now made to fit, with no visible difference. Blu-ray wasn't affected.*

## 2026.12.25 — 2026-12-25

- Volume dos sons: "Igualar no disco" aumenta ou abaixa cada som por inteiro, sem distorcer. Os arquivos não mudam, e "Volume original" desfaz.
- *Sound levels: "Even Out on the Disc" raises or lowers each sound as a whole, without distorting. Your files don't change, and "Original Volume" undoes it.*
- Capítulos de uma lista: cole tempos e nomes (de um e-mail, de uma planilha, da lista da montagem) e veja o que foi entendido antes de criar. Listas que começam em 01:00:00:00 contam a partir do zero.
- *Chapters from a list: paste times and names (from an e-mail, a spreadsheet, the editor's list) and see what was understood before creating them. Lists that start at 01:00:00:00 count from zero.*
- Blu-ray: som dos filmes sem compressão (PCM, 24 bits), em estéreo ou 5.1, na página Disco.
- *Blu-ray: uncompressed film sound (PCM, 24-bit), stereo or 5.1, on the Disc page.*
- Legenda forçada: uma legenda que aparece mesmo com as legendas desligadas, para falas em outro idioma num filme dublado.
- *Forced subtitles: a track that shows even with subtitles off, for lines in another language in a dubbed film.*
- Uma notificação quando o disco fica pronto, é gravado ou dá erro, e quando é hora de pôr o próximo disco.
- *A notification when the disc is ready, burned or fails, and when the next blank disc is wanted.*
- O código de conferência da imagem do disco (SHA-256) na página Gerar, num arquivo ao lado da imagem e no relatório em PDF.
- *The disc image's check code (SHA-256) on the Build page, in a file beside the image and in the PDF report.*
- Em 29,97, os tempos na tela agora acompanham o relógio.
- *At 29.97, the times on screen now keep up with the clock.*

## 2026.12.24-3 — 2026-12-24

- Menus: 20 visuais de cinema novos (Cinema, Cidade, Show, Floresta, Neve, Órbita, Casamento e outros), cada um com sua cena em tela cheia, cores e letra, escolhidos numa galeria. Eles substituem os visuais antigos.
- *Menus: 20 new cinematic looks (Cinema, City, Concert, Forest, Snow, Orbit, Wedding and others), each with its own full-screen scene, colours and lettering, picked from a gallery. They replace the old looks.*
- Menus: o fundo pode ficar desfocado e escuro, para os botões e as fotos se destacarem; os menus de cenas já vêm assim.
- *Menus: the background can be blurred and darkened, so buttons and photos stand out; the scene menus come that way.*
- Menus: os nomes dos botões podem ficar alinhados à esquerda, embaixo do título.
- *Menus: button names can line up on the left, under the title.*
- DVD 16:9: as letras e as fotos do menu não saem mais esticadas.
- *DVD 16:9: menu letters and photos no longer come out stretched.*
- Projeto de exemplo: agora é um Blu-ray com filme, música e legendas, feito no seu Mac na primeira vez que você abre.
- *Sample project: now a Blu-ray with film, music and subtitles, made on your Mac the first time you open it.*

## 2026.12.24-2 — 2026-12-24

- Um nome ou número ainda sendo digitado entra no projeto ao salvar, conferir, gerar o disco ou escolher outro item, e sempre no item certo.
- *A name or number still being typed goes into the project when you save, check, build or pick another item, and always into the right one.*
- Trocar um arquivo por outro não usa mais a cópia preparada do antigo; uma cópia interrompida no meio nunca é usada.
- *Replacing a file no longer uses the old one's prepared copy; a copy stopped halfway is never used.*
- Som e imagem de arquivos que não começam no zero ficam juntos no disco.
- *Sound and picture of files that don't start at zero stay together on the disc.*
- Quando a imagem de um vídeo termina muito antes do som, ou um arquivo some durante a geração, o programa para e avisa, em vez de entregar um disco incompleto.
- *When a video's picture ends long before its sound, or a file goes missing during the build, the program stops and says so instead of handing over an incomplete disc.*
- A imagem do disco (.iso) é conferida depois de criada; se não ficar certa, a geração falha e diz por quê.
- *The disc image (.iso) is checked after it is made; if it isn't right, the build fails and says why.*
- Blu-ray: capítulos escolhidos no fim de uma lista e nos botões de menu levam ao lugar certo.
- *Blu-ray: chapters chosen at the end of a playlist and on menu buttons lead to the right place.*
- Encontrar arquivos movidos: entre dois de mesmo nome, vale o que está na pasta mais parecida; na dúvida, continua faltando.
- *Finding moved files: of two with the same name, the one in the most similar folder is taken; when in doubt, it stays missing.*
- Juntar o projeto numa pasta: nomes com acento e as imagens dos roteiros de legenda vão junto.
- *Project in one folder: names with accents and the pictures of subtitle scripts go along.*
- Legendas: apagar falas não fecha mais o programa, e vários arquivos de legenda podem entrar de uma vez.
- *Subtitles: deleting lines no longer closes the program, and several subtitle files can be added at once.*
- Gravação: parar uma gravação em andamento pede confirmação; "Apagar antes um disco regravável" não fica marcado para o próximo disco; com mais de um gravador, vale o escolhido.
- *Burning: stopping a burn in progress asks first; "Erase a rewritable disc first" isn't kept for the next disc; with more than one burner, the chosen one is used.*
- Prévia: som e legendas na ordem do disco, e voltar à página continua de onde estava.
- *Preview: sound and subtitles in the disc's order, and coming back to the page goes on from where it was.*

## 2026.12.24 — 2026-12-24

- Corrigido: o app podia fechar sozinho ao escolher um vídeo na página Projeto.
- *Fixed: the app could close by itself when a video was picked on the Project page.*
- Som 5.1 vai para o disco em 5.1, e seis sons mono podem ser juntados num 5.1.
- *5.1 sound goes on the disc in 5.1, and six mono sounds can be joined into one 5.1.*
- Vídeo com esquerda e direita em duas trilhas mono: Juntar em estéreo… leva as duas para o disco.
- *A video with left and right on two mono tracks: Join into Stereo… puts both on the disc.*
- Vídeo HDR é convertido para o brilho e as cores do disco, e vídeo entrelaçado mantém o movimento suave.
- *HDR video is converted to the disc's brightness and colours, and interlaced video keeps its smooth motion.*
- Filme de 24 quadros guardado em vídeo de 29,97 é reconhecido, e o Blu-ray de 23,976 recupera os quadros originais.
- *24-frame film stored in 29.97 video is recognised, and a 23.976 Blu-ray gets the original frames back.*
- Volume dos sons, na página Disco, avisa quando um som está bem mais alto ou mais baixo que os outros.
- *Sound Levels, on the Disc page, says when a sound is much louder or quieter than the others.*
- Arquivo › Juntar o projeto numa pasta… copia o projeto e tudo o que ele usa, para arquivar ou levar a outro Mac.
- *File › Gather the Project in a Folder… copies the project and everything it uses, to archive or take to another Mac.*
- Arquivo › Relatório em PDF… põe o disco no papel, para o cliente.
- *File › PDF Report… puts the disc on paper, for the client.*
- Legendas antigas mantêm os acentos, e projetos com muitos menus ficaram mais rápidos.
- *Older subtitle files keep their accents, and projects with many menus are faster.*

## 2026.12.21-2 — 2026-12-21

- O menu abre com o botão Destacado primeiro no DVD (a partir de um botão, no fim de um vídeo e quando o disco começa) e na Prévia, como já acontecia no Blu-ray.
- *A menu opens with its Highlighted First button on the DVD (from a button, at the end of a video and when the disc starts) and in the Preview, as it already did on Blu-ray.*

## 2026.12.21 — 2026-12-21

- O app não fecha mais sozinho quando uma linha é apagada enquanto um tempo nela ainda está sendo digitado (falas, clipes extras, fotos).
- *No more crash when a row is removed while a time in it is still being typed (subtitle lines, extra clips, slides).*
- Uma cópia preparada que o projeto salvo ainda usa não vai mais para o Lixo quando o projeto é fechado sem salvar.
- *A Prepared Copy that the saved project still uses is no longer sent to the Trash when the project is closed without saving.*
- Sair pergunta sobre as mudanças antes de parar uma geração ou gravação: Cancelar deixa a gravação seguir.
- *Quitting asks about unsaved changes before it stops a build or burn: Cancel keeps the burn going.*
- Fechar a janela pergunta se quer salvar com a janela ainda aberta.
- *Closing the window asks whether to save while the window is still open.*
- Um DVD sem nenhuma região marcada toca em todas as regiões, e não em nenhuma.
- *A DVD with no region ticked plays in every region instead of none.*
- O pico de vídeo do DVD deixa espaço para as trilhas de som, e discos com muitas trilhas ficam dentro do que os aparelhos leem.
- *A DVD's video peak leaves room for its sound tracks, so discs with many tracks stay within what players read.*
- Verificar avisa de um DVD com mais de 99 títulos e de 4:3 e 16:9 misturados nas timelines ou nos menus de um DVD.
- *Disc Check warns of a DVD with more than 99 titles and of 4:3 and 16:9 mixed in one DVD's timelines or menus.*

## 2026.12.17-3 — 2026-12-17

- Desfazer até o ponto em que o projeto foi aberto ou salvo não conta mais como mudança, então fechar não pergunta se quer salvar.
- *Undoing back to the point where the project was opened or saved no longer counts as a change, so closing doesn't ask to save.*

## 2026.12.17-2 — 2026-12-17

- Se o app fechar de repente durante a geração de um disco, os codificadores que ele começou agora param junto, em vez de continuar rodando escondidos.
- *If the app quits unexpectedly while a disc is being built, the encoders it started now stop too, instead of running on in the background.*
- Preparar para o disco agora: as cópias de dois projetos com um arquivo de mesmo nome não se sobrescrevem mais, e uma cópia que termina depois de abrir outro projeto não cai nele.
- *Prepare for Disc Now: copies from two projects with a file of the same name no longer overwrite each other, and a copy that finishes after another project was opened no longer lands in it.*
- Esquecer a cópia preparada guarda a cópia até o projeto ser fechado, então o Desfazer ainda consegue usá-la; depois ela vai para o Lixo.
- *Forget the Prepared Copy keeps the copy until the project is closed, so Undo can still use it; then it goes to the Trash.*
- Sair durante uma geração ou gravação pergunta primeiro sobre o trabalho, depois sobre as mudanças não salvas.
- *Quitting during a build or burn asks about the job first, then about unsaved changes.*
- A página Gerar avisa quando há arquivos faltando (sem o vídeo, só os arquivos de autoria; sem um som, a faixa fica em silêncio), com um botão Localizar.
- *The Build page warns when files are missing (without the video only the authoring files are made; without a sound file the track is silent), with a Locate button.*
- Uma cópia do app ainda chamada Discwright ou Bolacha, aberta com duplo clique num projeto, se renomeia e abre esse projeto.
- *A copy of the app still named Discwright or Bolacha, opened by double-clicking a project, renames itself and opens that project.*
- Correções menores: edição de capítulos, salvamentos automáticos de projeto sem nome, textos de licenças e Créditos.
- *Smaller fixes: chapter edits, auto-saves of an untitled project, licence notes and Credits wording.*

## 2026.12.17 — 2026-12-17

- Bolacha Studio 3.0: janela nova, nativa do Mac, em português ou inglês, nas cores do sistema; o motor que faz o disco é o mesmo.
- *Bolacha Studio 3.0: a new native Mac window, in English or Portuguese, in the system's colours; the engine that makes the disc is the same.*
- Sete páginas na barra lateral, uma por etapa: Projeto, Timelines, Menus, Fluxo, Disco, Preview e Gerar; o cartão da barra mostra o espaço no disco e o Disc Check o tempo todo.
- *Seven pages in the sidebar, one per step: Project, Timelines, Menus, Flow, Disc, Preview and Build; the sidebar card always shows disc space and Disc Check.*
- Os projetos da 2.x abrem na 3.0, com as imagens dos menus em camadas e as cópias preparadas.
- *2.x projects open in 3.0, layered-menu pictures and prepared copies included.*
- Os arquivos do app (modelos de menu, menus em camadas, salvamentos automáticos, cópias preparadas, o exemplo) ficam em Documentos/Bolacha Studio; as ferramentas de disco e os ajustes continuam onde estavam.
- *The app's files (menu templates, layered menus, auto-saves, prepared copies, the sample) now live in Documents/Bolacha Studio; the disc tools and settings stay where they were.*
- Sair enquanto um disco está sendo gerado ou gravado pergunta antes.
- *Quitting while a disc is being built or burned asks first.*

## 2.4 — 2026-12-09

- O Bolacha Studio agora é software livre sob a Licença Pública Geral Affero GNU (AGPL), versão 3: a licença está em Help › About and Credits e nos guias.
- *Bolacha Studio is now free software under the GNU Affero General Public License, version 3: the licence is in Help › About and Credits and in the guides.*
- O código-fonte de cada versão é publicado ao lado do .dmg, na página da versão.
- *The source code of each version is published beside the .dmg, on the release page.*
- Nada muda na geração nem na gravação dos discos.
- *No change to how discs are built or burned.*

## 2.3 — 2026-12-04

- Janela mais simples: saiu a barra de passos; o topo tem Desfazer, Refazer, + Add (importar e todo "Novo…"), Preview, o disco, a contagem de problemas e Find a Command.
- *Simpler window: the step bar is gone; the top bar is Undo, Redo, + Add (every import and New…), Preview, the disc, the problem count and Find a Command.*
- A esquerda agora tem Project (arquivos, menus, timelines e playlists numa lista só, com durações) e Build. As configurações do disco abrem em Properties pelo selo do disco.
- *The left side is now Project (files, menus, timelines and playlists in one list, with durations) and Build. Disc settings open in Properties from the disc badge.*
- A barra do editor de menu cabe numa linha; alinhar, espaçar e igualar tamanhos estão no menu Object, e Safe Area / Arrow Key Paths / Snap no menu View.
- *The menu editor's toolbar fits on one row; align, space evenly and same size are in the Object menu, Safe Area / Arrow Key Paths / Snap in View.*
- O Disc Check ganhou a checagem Languages and Names: faixas de som e de legenda sem idioma, códigos de idioma desconhecidos, disco ainda chamado UNTITLED_DISC e timelines longas sem capítulos.
- *Disc Check has a new check, Languages and Names: sound and subtitle tracks with no language, unknown language codes, a disc still named UNTITLED_DISC, and long timelines with no chapters.*
- Revisão completa de valores e textos: limites, predefinições, rótulos e visuais da biblioteca agora são escolhas e nomes nossos. Menus .psd em camadas marcam as camadas com [Button] e [Highlight].
- *Full review of values and wording: limits, presets, labels and library looks now use our own choices and names. Layered .psd menus mark their layers with [Button] and [Highlight].*
- Saíram ajustes que não faziam nada (proteção contra cópia, dois lados, quebra de camada manual). Projetos antigos abrem; um visual antigo da biblioteca abre como Plain.
- *Settings that did nothing were removed (copy protection, two sides, manual layer break). Older projects open; an old library look opens as Plain.*

## 2.2 — 2026-12-03

- Ícone novo: a bolacha-disco num quadrado azul de vidro, com o anel do miolo mais liso.
- *New icon: the biscuit-disc on a night-blue glass square, with a smoother centre ring.*
- Auditoria de licenças e privacidade revisada; nada muda na geração nem na gravação dos discos.
- *Licence and privacy audit reviewed; no change to how discs are built or burned.*

## 2.1 — 2026-12-02

- Os guias e o Help › About and Credits não trazem mais a linha de crédito de colaboração.
- *The guides and Help › About and Credits no longer carry the collaboration credit line.*
- Nada muda na geração nem na gravação dos discos.
- *No change to how discs are built or burned.*

## 2.0 — 2026-12-02

- Help › About and Credits: tudo com que o app é feito, de quem é e a licença, com os avisos completos a um clique. Os guias trazem os mesmos créditos.
- *Help › About and Credits: everything the app is made with, whose it is and its licence, with the full notices one click away. The guides carry the same credits.*
- Help › Support Bolacha Studio: um link para doação voluntária. O app é gratuito e continua gratuito; a doação é um presente e não compra licença, recurso nem suporte.
- *Help › Support Bolacha Studio: a link for a voluntary donation. The app is free and stays free; a donation is a gift and buys no licence, feature or support.*

## 1.9 — 2026-12-02

- Os guias agora trazem os termos de uso (gratuito, fornecido como está) e o aviso de marcas, e apontam para o pacote atual de código-fonte das ferramentas de disco.
- *The guides now carry the terms of use (free, provided as is) and the trademark notice, and point to the current source package of the disc tools.*
- Nada muda na geração nem na gravação dos discos.
- *No change to how discs are built or burned.*

## 1.8 — 2026-11-30

- Ao gerar de novo, só é codificado o que mudou: um filme ou menu com os mesmos arquivos e ajustes da vez anterior é aproveitado como está, então gerar depois de uma mudança pequena leva minutos em vez de horas. (A primeira geração na 1.8 ainda codifica tudo uma vez. Para codificar tudo do zero, apague a pasta do disco em Movies/Bolacha Studio.)
- *Building again encodes only what changed: a film or menu whose files and settings are the same as last time is used as it is, so a build after a small change takes minutes instead of hours. (The first build with 1.8 still encodes everything once. To encode everything from scratch, delete the disc's folder in Movies/Bolacha Studio.)*
- Legendas de Blu-ray: uma linha muito curta logo depois de outra também recebe o tempo que o aparelho precisa.
- *Blu-ray subtitles: a very short line right after another also gets the time the player needs.*

## 1.7 — 2026-11-30

- Legendas de Blu-ray: cada linha agora dá ao aparelho tempo de prepará-la antes de aparecer, e uma linha não é mais apagada uma fração de segundo antes da seguinte. Alguns aparelhos de mesa podiam travar (o filme seguia, nenhum botão respondia) em discos com muitas legendas. Gere o disco de novo na 1.7 para ter a correção.
- *Blu-ray subtitles: each line now gives the player time to prepare it before it is shown, and a line is no longer cleared a split second before the next one. Some set-top players could freeze (film still playing, no button answering) on discs with many subtitle lines. Build the disc again with 1.7 to get the fix.*

## 1.6 — 2026-11-27

- Blu-ray: os botões do menu agora iniciam o filme como um título próprio, como nos discos comerciais. Alguns aparelhos de mesa ignoravam os botões Menu e Title de vez em quando (mais depois de pular capítulos).
- *Blu-ray: menu buttons now start the film as its own title, as on pressed discs. Some set-top players ignored the Menu and Title buttons now and then (more often after skipping chapters).*
- Várias cópias: cada cópia seguinte espera um disco virgem novo, em vez de puxar de volta o disco que acabou de ser gravado.
- *Several copies: each further copy waits for a new blank disc, instead of taking the disc just burned straight back in.*
- A janela Welcome pode ser desligada (na própria janela ou em Preferences) e ganhou um botão de fechar.
- *The Welcome window can be turned off (in the window or in Preferences) and has a close button.*

## 1.5 — 2026-11-27

- Uma segunda forma de gravar: "Burn with: macOS / cdrecord". O cdrecord conversa direto com o gravador, então grava com gravadores que o macOS não consegue usar, como alguns em caixas USB antigas. O app percebe esses gravadores e escolhe o cdrecord sozinho.
- *A second way to burn: "Burn with: macOS / cdrecord". cdrecord talks to the drive directly, so it burns with drives macOS can't use, such as some in old USB enclosures. The app spots those drives and picks cdrecord by itself.*
- Com mais de um gravador ligado, escolha qual usar em "Burner".
- *With more than one burner plugged in, choose which one under "Burner".*
- As ferramentas de disco são atualizadas uma vez (cerca de 24 MB) para incluir o cdrecord.
- *The disc tools are updated once (about 24 MB) to add cdrecord.*

## 1.4 — 2026-11-27

- Se o app ainda se chama Discwright ou Bolacha na sua pasta Applications, ele passa a se chamar Bolacha Studio na primeira vez que abrir.
- *If the app is still called Discwright or Bolacha in your Applications folder, it renames itself to Bolacha Studio the first time it opens.*

## 1.3 — 2026-11-27

- Nome novo: Bolacha Studio.
- *New name: Bolacha Studio.*
- A bolacha do ícone agora tem a borda lisa e arredondada.
- *The icon's biscuit now has a smooth, round edge.*

## 1.2 — 2026-11-27

- Nome novo e ícone novo: uma bolacha que também é um disco.
- *New name and a new icon: a biscuit that is also a disc.*
- As ferramentas de disco agora rodam do macOS 14 em diante (antes, menus de DVD e Blu-ray exigiam o macOS mais novo); elas são baixadas mais uma vez na primeira abertura.
- *The disc tools now run on macOS 14 and later (before, DVD menus and Blu-ray needed the newest macOS); they download once more on first launch.*
- Se o macOS fechar o app (por exemplo, para instalar uma atualização), as mudanças não salvas ficam na pasta Auto-Save.
- *If macOS quits the app (for example to install an update), unsaved changes are kept in the Auto-Save folder.*

## 1.1 — 2026-11-27

- Guias em português e inglês, no .dmg e no menu Help.
- *Guides in Portuguese and English, in the .dmg and in the Help menu.*
- Textos mais claros em alguns comandos e no Check Project.
- *Clearer wording in a few commands and in Check Project.*
- Avisos de licença completos de todas as bibliotecas do app.
- *Complete licence notices for every library built into the app.*

## 1.0 — 2026-11-27

- Primeira versão pública, com atualização automática (Help > Check for Updates).
- *First public version, with automatic updates (Help > Check for Updates).*
- Na primeira abertura, baixa as ferramentas livres de disco que usa (cerca de 24 MB, uma vez só).
- *On first launch it downloads the free disc tools it uses (about 24 MB, once).*
