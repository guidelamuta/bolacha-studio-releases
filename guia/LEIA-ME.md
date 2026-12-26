# Bolacha Studio

**Autoração de DVD e Blu-ray no Mac: menus, timelines, capítulos, legendas e várias trilhas de som, gravados em pasta, imagem ou disco.**

Para montar DVDs e Blu-rays de verdade, com menus que funcionam no aparelho da sala. Você importa
os vídeos, monta as timelines com capítulos, desenha os menus (com os modelos da biblioteca ou com
um `.psd` em camadas), liga os botões e testa tudo num controle remoto virtual. Depois o app gera a
pasta do disco (VIDEO_TS ou BDMV), uma imagem `.iso` ou grava direto no disco.

---

## Instalar

1. Abra o `.dmg`. Se o macOS disser que ele não foi aberto, clique em **OK** (não em *Mover para o
   Lixo*), vá em **Ajustes do Sistema → Privacidade e Segurança**, clique em **Abrir Mesmo Assim** e
   digite a senha do Mac.
2. Arraste o **Bolacha Studio** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
3. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   libere do mesmo jeito, em **Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim**
   (mesmo que já tenha liberado o `.dmg`).
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/Bolacha Studio.app"
   ```

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**Bolacha Studio → Verificar atualizações…**. Salve o projeto antes de instalar uma atualização.

## Novidades da 3.0 (versão 2026.12.17)

A janela foi refeita: agora é um app nativo do Mac, em português ou inglês, nas cores do sistema
(claro ou escuro e a cor de destaque escolhida no Mac). O motor que faz o disco é o mesmo da 2.x.

- **Sete páginas** na barra lateral, uma para cada etapa: Projeto, Timelines, Menus, Fluxo, Disco,
  Preview e Gerar. O cartão no pé da barra mostra o espaço no disco e o Disc Check o tempo todo.
- **Os projetos da 2.x abrem na 3.0.**
- **Arquivos do app em Documentos:** modelos de menu, menus em camadas, salvamento automático, cópias
  preparadas, o exemplo e os estilos de legenda ficam em **Documentos/Bolacha Studio**. Na primeira
  abertura, o que estava na pasta antiga do app é levado para lá. As ferramentas de disco e os
  ajustes continuam onde estavam.
- **Saíram:** o Console, as áreas de trabalho, o tamanho da interface e as dicas na barra de estado.

---

## Como usar

O menu **Ajuda → Primeiros passos…** mostra os oito passos e vai marcando cada um conforme o projeto
avança:

1. **Novo projeto:** na página **Projeto**, escolha DVD (NTSC ou PAL) ou Blu-ray, ou abra o projeto
   de exemplo (**Arquivo → Abrir o projeto de exemplo**).
2. **Importe** os vídeos, músicas e imagens (**Importar**, ou arraste do Finder para a janela).
   **Importar pasta…** transforma cada vídeo numa timeline, já com as legendas e o som que tiverem o
   mesmo nome.
3. **Faça uma timeline** para cada vídeo e **marque os capítulos** na página **Timelines** (tecla `M`
   no cursor, um capítulo a cada tantos minutos, ou **Lista…** para colar uma lista de tempos e nomes).
4. **Faça os menus** na página **Menus:** escolha um dos 20 visuais de cinema em
   **Visual** (cada um traz a cena de fundo, as cores e a letra), use um modelo, ou importe um `.psd`
   em camadas (**Novo → Menu em camadas (.psd)…**). **Fazer botões…** cria um botão para cada timeline,
   playlist ou capítulo.
5. **Ligue os botões:** no painel do botão (**Leva a**), arrastando uma timeline da lista **Ligar
   arrastando** para o botão, ou puxando as ligações na página **Fluxo**.
6. **Escolha o que toca primeiro** quando o disco entra (normalmente o menu principal), na página
   **Disco**.
7. **Disc Check** lista ligações quebradas e outros problemas e leva até cada um.
8. **Preview** testa o disco com o controle remoto. Depois, a página **Gerar** faz a pasta, a imagem
   ou grava o disco.

**Ver → Encontrar um comando…** (Cmd+K) acha qualquer comando pelo nome, e **Editar → Histórico…**
(Cmd+Y) mostra cada mudança para voltar a qualquer ponto. Os atalhos estão em **Ajuda → Atalhos de
teclado…**. O salvamento automático (nos Ajustes) guarda uma cópia do projeto a cada tantos minutos.

## Menus em camadas (.psd)

Um `.psd` em camadas vira um menu: cada grupo chamado `[Button] Nome` é um botão, as camadas
`[Highlight]` dentro dele são o destaque (a forma que acende quando o botão é escolhido), e as
outras camadas visíveis formam o fundo. Depois de editar o arquivo, **Menu → Atualizar do arquivo em
camadas** traz as mudanças e mantém as ligações. **Ajuda → Exemplo de menu em camadas…** gera um
exemplo pronto para abrir no seu editor de imagens.

## Som, legendas e idiomas

- Cada timeline aceita várias trilhas de som e de legendas (`.srt`, roteiros de imagem ou `.sup`
  no Blu-ray), cada uma com o seu idioma, que vai gravado no disco.
- Um som com mais de dois canais vai para o disco em 5.1 (AC-3, 448 kb/s no DVD e 640 no Blu-ray) e
  aparece marcado como **5.1** na timeline; os outros vão em estéreo. Num DVD, se uma trilha é 5.1
  numa timeline, a trilha de mesmo número é gravada em 5.1 em todas.
- Se o 5.1 veio em seis sons mono (seis arquivos, ou seis trilhas dentro do vídeo), use **Juntar seis
  sons em 5.1…**: o app reconhece os arquivos pelo nome (L, R, C, LFE, Ls, Rs), você confere a ordem e
  escolhe a timeline em que ele entra no lugar do som do vídeo. O som juntado, sem perda, fica em
  Documentos › Bolacha Studio › Joined Sound, e o projeto precisa dele. Os originais não mudam.
- Se o som do vídeo veio em duas trilhas mono (esquerda e direita), **Juntar dois sons em estéreo…** faz
  o mesmo com as duas; sem isso, só a primeira iria para o disco.
- **Volume dos sons**, na página **Disco**, mede os sons do disco e diz quando um está bem mais alto ou
  mais baixo que os outros (6 dB ou mais), ou em silêncio. **Igualar no disco** aumenta ou abaixa cada um
  por inteiro, sem distorcer, só na cópia que vai para o disco: os arquivos não mudam, e **Volume
  original** desfaz.
- **Som sem compressão no Blu-ray:** em **Disco → Som dos filmes**, **Sem compressão** grava o som em PCM
  (48 kHz, 24 bits), igual ao original. Ocupa mais: cada hora leva cerca de 1 GB em estéreo e 3 GB em 5.1.
  Cada filme leva assim até três trilhas 5.1; as que passarem disso, e os menus, vão em AC-3.
- **Legenda forçada:** marque **Forçada** numa legenda da timeline para ela aparecer mesmo com as legendas
  desligadas, como as falas em outro idioma de um filme dublado. É uma por timeline. Se houver também uma
  legenda completa, ela precisa trazer essas falas, porque o aparelho mostra uma legenda de cada vez.
- Um DVD leva até 99 menus; o Disc Check avisa quando passa disso.
- Vídeo **HDR** (HDR10, HLG, celulares) é convertido para o brilho e as cores comuns, que é o que o
  disco leva. Dolby Vision sem uma imagem comum dentro (perfil 5) não pode ser convertido.
- Vídeo **entrelaçado** (fitas, câmeras 50i/60i) mantém o movimento suave no DVD e no Blu-ray de 25 ou
  29,97, quando a cadência é a mesma do disco; nos outros casos vira imagens inteiras. O app olha as
  próprias imagens, e os detalhes do arquivo, em Projeto, dizem o que vai ser feito.
- **Filme de 24 quadros guardado em vídeo de 29,97** (fitas e masters de TV antigos) é reconhecido na
  importação, e no Blu-ray de 23,976 os quadros originais são recuperados.
- Legendas `.srt` antigas, que não foram salvas em UTF-8 (Windows, Mac ou UTF-16), entram com os
  acentos certos.
- Botões podem trocar a trilha de som e a legenda, por exemplo num menu de configurações ou num
  botão "Com comentário".
- **Estilo da legenda** define fonte, tamanho, cor, contorno, sombra e posição, igual no DVD e no
  Blu-ray.

## Guardar e entregar

- **Arquivo → Juntar o projeto numa pasta…** cria uma pasta com o projeto e cópias de tudo o que ele usa
  (vídeos, sons, imagens, legendas, fontes, arquivos extras), para arquivar ou levar a outro Mac. Os
  originais ficam onde estão, e a pasta abre de qualquer lugar.
- **Arquivo → Relatório em PDF…** põe o disco no papel, para o cliente: formato, duração, capítulos, sons
  e legendas de cada filme, as imagens dos menus e os problemas que o Disc Check acha. Se a imagem deste
  projeto já foi gerada, traz também o código de conferência dela.
- **Código de conferência da imagem (SHA-256):** aparece na página **Gerar** quando a `.iso` fica pronta e
  num arquivo `.sha256` ao lado dela. Quem recebe a imagem calcula o código do arquivo que chegou; se for
  igual, ela chegou inteira. No Terminal, dentro da pasta: `shasum -a 256 -c NOME.iso.sha256`.

## Gravar o disco

A página **Gerar** faz a pasta do disco (VIDEO_TS ou BDMV), a imagem `.iso` ou grava direto no
disco, com a barra de progresso e o tempo que falta. Cada imagem é aberta e conferida depois de
pronta. Ao gerar de novo, só é codificado o que mudou: um filme ou menu igual ao da vez anterior é
aproveitado como está (para codificar tudo do zero, apague a pasta do disco, que fica em
Filmes/Bolacha Studio se você não escolher outra). Para gravar, a mesma página grava este projeto,
uma imagem ou uma pasta de disco, mostra o gravador e o disco, faz gravação de teste e confere o
disco gravado, arquivo por arquivo. Se você estiver em outro app quando terminar ou der erro, o Mac
avisa com uma notificação (dá para desligar nos Ajustes).

- **Mais de um gravador ligado:** escolha qual usar em **Gravador**.
- **Gravar com:** pelo macOS (o normal, que relê o disco no fim) ou pelo **cdrecord**, que
  conversa direto com o gravador. O cdrecord serve para gravadores que o macOS não consegue usar,
  como alguns em caixas USB antigas, que respondem ao macOS de forma incompleta. Quando o app percebe
  um gravador assim, já escolhe o cdrecord sozinho.

## Ferramentas de disco

Na **primeira abertura**, o app baixa as ferramentas livres que usa para codificar o vídeo e escrever
os discos: ffmpeg, dvdauthor/spumux, tsMuxeR e cdrecord (cerca de 24 MB, uma vez só; precisa de internet).
O pacote é conferido pela impressão digital (SHA-256) antes de ser usado. **Ajuda → Ferramentas de
disco…** mostra as ferramentas e as versões, baixa de novo se precisar e, em **Licenças e
código-fonte**, mostra as licenças e onde está o código de cada uma. Cada ferramenta tem a sua
licença (GPL, Apache, CDDL); o código-fonte de todas está publicado ao lado do pacote, na página de
downloads (`disc-tools-3-sources.zip`).

As licenças das bibliotecas usadas pelo próprio app estão em **Ajuda → Licenças** (o arquivo
`Bolacha Studio.app/Contents/Resources/LICENCAS-TERCEIROS.txt`).

## Pelo Terminal

O motor que faz o disco fica dentro do app e responde pelo Terminal (as respostas saem em linhas de
JSON):

```
"/Applications/Bolacha Studio.app/Contents/Resources/engine/bolacha-engine" selftest
"/Applications/Bolacha Studio.app/Contents/Resources/engine/bolacha-engine" tools --install
```

`selftest` confere as ferramentas, a reprodução e faz um DVD e um Blu-ray de teste (o mesmo de
**Ajuda → Autoteste…**). `tools --install` baixa as ferramentas de disco sem abrir a janela.

## Requisitos

- Mac com chip Apple e macOS 14 (Sonoma) ou mais novo.
- **Na primeira abertura**, o app baixa as ferramentas de disco (uma vez só, cerca de 24 MB;
  precisa de internet).
- Para gravar discos: um gravador de DVD ou Blu-ray ligado ao Mac.
- Proteção contra cópia (CSS, AACS) não é aplicada; ela só é feita por fábricas licenciadas.

## Licença

Bolacha Studio © 2026 Guilherme Delamuta é software livre sob a Licença Pública Geral Affero GNU
(AGPL), versão 3
(o arquivo `LICENSE`, também em **Ajuda → Créditos**): você pode usar, copiar, modificar e
compartilhar, e quem compartilhar uma versão modificada, ou oferecê-la a outras pessoas pela rede,
precisa compartilhar o código-fonte sob a mesma licença. Não há garantia. O código-fonte de cada versão está na página da versão, no GitHub
(`BolachaStudio-<versão>-source.zip`).

## Créditos

O Bolacha Studio é feito com programas e bibliotecas livres. **Ajuda → Créditos** mostra a lista
dentro do app.

- **ffmpeg e ffprobe**, dos desenvolvedores do FFmpeg, e **x264**, do projeto x264 (GPL 2.0 ou mais nova): codificam o vídeo e o som.
- **dvdauthor e spumux**, de Scott Smith e colaboradores (GPL 2.0 ou mais nova): montam o DVD e os seus menus.
- **tsMuxeR**, dos seus colaboradores (Apache 2.0): monta os arquivos do Blu-ray.
- **cdrecord (cdrtools)**, de Joerg Schilling (CDDL 1.0): a segunda forma de gravar.
- **libpng** (licença libpng) e **FreeType** (licença FreeType; partes deste software são copyright © The FreeType Project, www.freetype.org).
- Cerca de 60 bibliotecas Rust (**image**, **psd**, **rodio**, **serde**, **ab_glyph** e outras; MIT, Apache 2.0, Zlib, BSD): o motor que faz o disco.
- A fonte **Ubuntu Light** (Canonical, Ubuntu Font Licence): o texto de menus e legendas quando nenhuma fonte é escolhida.
- **OndaKit**, a base da janela (AGPL 3), e **Sparkle**, do Sparkle Project (MIT): as atualizações automáticas.

Os avisos completos de cada peça estão no arquivo `LICENCAS-TERCEIROS.txt` dentro do app e na pasta
`LICENSES` das ferramentas de disco.

## Apoiar

O Bolacha Studio é gratuito e continua gratuito. Se ele ajuda no seu trabalho, você pode contribuir
com uma doação de qualquer valor, em **Ajuda → Apoiar o Bolacha Studio** ou em
<https://buymeacoffee.com/guidelamuta>. A doação é um presente: não compra licença, recurso nem
suporte.

## Termos de uso e marcas

O Bolacha Studio é gratuito e fornecido como está, sem garantia de nenhum tipo; o uso é por conta
de quem usa. Confira sempre o disco pronto antes de entregar ou duplicar. Os direitos sobre os
filmes, as músicas e as imagens postos num disco são de responsabilidade de quem o faz.

DVD e Blu-ray Disc são marcas dos seus respectivos donos, citadas aqui só para dizer com quais
formatos o app trabalha. O Bolacha Studio é um projeto independente: não é certificado, licenciado
nem endossado pelos donos dessas marcas ou formatos. Mac e macOS são marcas da Apple Inc.
