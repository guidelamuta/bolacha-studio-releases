# Bolacha Studio

**Autoração de DVD e Blu-ray no Mac: menus, timelines, capítulos, legendas e várias trilhas de som, gravados em pasta, imagem ou disco.**

Para montar DVDs e Blu-rays de verdade, com menus que funcionam no aparelho da sala. Você importa
os vídeos, monta as timelines com capítulos, desenha os menus (com os modelos da biblioteca ou com
um `.psd` em camadas), liga os botões e testa tudo num controle remoto virtual. Depois o app gera a
pasta do disco (VIDEO_TS ou BDMV), uma imagem `.iso` ou grava direto no disco.

---

## Instalar

1. Abra o `.dmg` e arraste o **Bolacha Studio** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   No macOS 14 ou anterior, basta clicar com o botão direito no app → **Abrir** → **Abrir**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/Bolacha Studio.app"
   ```

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**Help → Check for Updates…**. Salve o projeto antes de instalar uma atualização.

---

## Como usar

O menu **Help → Getting Started** mostra os oito passos e vai marcando cada um conforme o projeto
avança:

1. **Novo projeto:** escolha DVD (NTSC ou PAL) ou Blu-ray.
2. **Importe** os vídeos, músicas e imagens (arraste do Finder para a janela). **Import Folder**
   transforma cada vídeo numa timeline, já com as legendas e o som que tiverem o mesmo nome.
3. **Faça uma timeline** para cada vídeo e **ponha os capítulos** (tecla `*` no ponto atual, ou
   **Add Chapters Every…**).
4. **Faça os menus:** escolha um visual na **Library**, ou importe um `.psd` em camadas
   (**Menu → Import Layered Menu**). **Make Buttons** cria um botão para cada timeline ou capítulo.
5. **Ligue os botões:** em **Properties → Goes to**, arrastando uma timeline para o botão, ou
   puxando as ligações no **Flowchart**.
6. **Escolha o First Play**, o que toca quando o disco entra (normalmente o menu principal).
7. **Disc Check** lista ligações quebradas e outros problemas e leva até cada um.
8. **Preview** testa o disco com o controle remoto virtual. Depois, **Build** gera a pasta, a
   imagem ou grava o disco.

**Find a Command** (Cmd+K) acha qualquer comando pelo nome. Em **Help → Keyboard Shortcuts** estão
os atalhos.

## Menus em camadas (.psd)

Um `.psd` em camadas vira um menu: cada grupo chamado `[Button] Nome` é um botão, as camadas
`[Highlight]` dentro dele são o destaque (a forma que acende quando o botão é escolhido), e as
outras camadas visíveis formam o fundo. Depois de editar o arquivo, **Update from Layered File**
traz as mudanças e mantém as ligações. **Help → Layered Menu Sample** gera um exemplo pronto para
abrir no seu editor de imagens.

## Som, legendas e idiomas

- Cada timeline aceita várias trilhas de som e de legendas (`.srt`, roteiros de imagem ou `.sup`
  no Blu-ray), cada uma com o seu idioma, que vai gravado no disco.
- Botões podem trocar a trilha de som e a legenda, por exemplo num menu de configurações ou num
  botão "Com comentário".
- **Subtitle Style** define fonte, tamanho, cor, contorno, sombra e posição, igual no DVD e no
  Blu-ray.

## Gravar o disco

**Build** gera a pasta do disco (VIDEO_TS ou BDMV) ou a imagem `.iso`, com a barra de progresso e o
tempo que falta. Cada imagem é aberta e conferida depois de pronta. Ao gerar de novo, só é
codificado o que mudou: um filme ou menu igual ao da vez anterior é aproveitado como está (para
codificar tudo do zero, apague a pasta do disco em Movies/Bolacha Studio). A janela **Burn Disc** (menu
File) grava este projeto, uma imagem ou uma pasta de disco, mostra o drive e o disco, faz gravação
de teste e confere o disco gravado, arquivo por arquivo.

- **Mais de um gravador ligado:** escolha qual usar em **Burner**.
- **Burn with:** grava pelo macOS (o normal, que relê o disco no fim) ou pelo **cdrecord**, que
  conversa direto com o gravador. O cdrecord serve para gravadores que o macOS não consegue usar,
  como alguns em caixas USB antigas, que respondem ao macOS de forma incompleta. Quando o app percebe
  um gravador assim, já escolhe o cdrecord sozinho.

## Ferramentas de disco

Na **primeira abertura**, o app baixa as ferramentas livres que usa para codificar o vídeo e escrever
os discos: ffmpeg, dvdauthor/spumux, tsMuxeR e cdrecord (cerca de 24 MB, uma vez só; precisa de internet).
O pacote é conferido pela impressão digital (SHA-256) antes de ser usado. **Help → Disc Tools**
mostra as ferramentas e as versões, baixa de novo se precisar e abre as licenças e as indicações do
código-fonte. Cada ferramenta tem a sua licença (GPL, Apache, CDDL); o código-fonte de todas está publicado ao
lado do pacote, na página de downloads (`disc-tools-3-sources.zip`).

As licenças das bibliotecas usadas pelo próprio app estão em
`Bolacha Studio.app/Contents/Resources/Licenses.txt`.

## Pelo Terminal

```
"/Applications/Bolacha Studio.app/Contents/MacOS/Bolacha Studio" --self-test
"/Applications/Bolacha Studio.app/Contents/MacOS/Bolacha Studio" --install-tools
"/Applications/Bolacha Studio.app/Contents/MacOS/Bolacha Studio" --check-disc "<pasta do disco>" "<imagem.iso>"
```

`--self-test` confere as ferramentas, a reprodução e faz um DVD e um Blu-ray de teste (o mesmo de
**Help → Run Self-Test**). `--install-tools` baixa as ferramentas de disco sem abrir a janela.

## Requisitos

- Mac com chip Apple e macOS 14 (Sonoma) ou mais novo.
- **Na primeira abertura**, o app baixa as ferramentas de disco (uma vez só, cerca de 24 MB;
  precisa de internet).
- Para gravar discos: um gravador de DVD ou Blu-ray ligado ao Mac.
- Proteção contra cópia (CSS, AACS) não é aplicada; ela só é feita por fábricas licenciadas.

## Licença

Bolacha Studio © 2026 Guilherme Delamuta é software livre sob a Licença Pública Geral Affero GNU
(AGPL), versão 3
(o arquivo `LICENSE`, também em **Help → About and Credits**): você pode usar, copiar, modificar e
compartilhar, e quem compartilhar uma versão modificada, ou oferecê-la a outras pessoas pela rede,
precisa compartilhar o código-fonte sob a mesma licença. Não há garantia. O código-fonte de cada versão está na página da versão, no GitHub
(`BolachaStudio-<versão>-source.zip`).

## Créditos

O Bolacha Studio é feito com programas e bibliotecas livres. **Help → About and Credits** mostra a
lista dentro do app.

- **ffmpeg e ffprobe**, dos desenvolvedores do FFmpeg, e **x264**, do projeto x264 (GPL 2.0 ou mais nova): codificam o vídeo e o som.
- **dvdauthor e spumux**, de Scott Smith e colaboradores (GPL 2.0 ou mais nova): montam o DVD e os seus menus.
- **tsMuxeR**, dos seus colaboradores (Apache 2.0): monta os arquivos do Blu-ray.
- **cdrecord (cdrtools)**, de Joerg Schilling (CDDL 1.0): a segunda forma de gravar.
- **libpng** (licença libpng) e **FreeType** (licença FreeType; partes deste software são copyright © The FreeType Project, www.freetype.org).
- **egui e eframe**, de Emil Ernerfeldt e colaboradores, e cerca de 150 outras bibliotecas Rust (MIT, Apache 2.0, Zlib, ISC, BSD): a interface e o resto do app.
- Fontes da interface: **Ubuntu Light** (Canonical, Ubuntu Font Licence), **Hack** (MIT), **Noto Emoji** (OFL) e **emoji-icon-font** (MIT).
- **Sparkle**, do Sparkle Project (MIT): as atualizações automáticas.

Os avisos completos de cada peça estão no arquivo `Licenses.txt` dentro do app e na pasta `LICENSES`
das ferramentas de disco.

## Apoiar

O Bolacha Studio é gratuito e continua gratuito. Se ele ajuda no seu trabalho, você pode contribuir
com uma doação de qualquer valor, em **Help → Support Bolacha Studio** ou em
<https://buymeacoffee.com/guidelamuta>. A doação é um presente: não compra licença, recurso nem
suporte.

## Termos de uso e marcas

O Bolacha Studio é gratuito e fornecido como está, sem garantia de nenhum tipo; o uso é por conta
de quem usa. Confira sempre o disco pronto antes de entregar ou duplicar. Os direitos sobre os
filmes, as músicas e as imagens postos num disco são de responsabilidade de quem o faz.

DVD e Blu-ray Disc são marcas dos seus respectivos donos, citadas aqui só para dizer com quais
formatos o app trabalha. O Bolacha Studio é um projeto independente: não é certificado, licenciado
nem endossado pelos donos dessas marcas ou formatos. Mac e macOS são marcas da Apple Inc.
