# Bolacha Studio

*Desenvolvido com a colaboração do Claude (Anthropic) · Developed in collaboration with Claude (Anthropic)*

**Autoração de DVD e Blu-ray no Mac: menus, timelines, capítulos, legendas e várias trilhas de som, gravados em pasta, imagem ou disco.**

*DVD and Blu-ray authoring on the Mac: menus, timelines, chapters, subtitles and multiple sound tracks, built as a folder, an image or a burned disc.*

- **Baixar / Download:** [última versão / latest release](https://github.com/guidelamuta/bolacha-studio-releases/releases/latest)
- **Requisitos / Requirements:** Mac com chip Apple · macOS 14 (Sonoma) ou mais novo / Apple silicon Mac · macOS 14 (Sonoma) or later
- **Atualizações / Updates:** automáticas, pelo menu Help → *Check for Updates…* / automatic, from the Help menu → *Check for Updates…*

(Chamava-se Discwright até a 1.1 e Bolacha na 1.2. / *Called Discwright up to 1.1 and Bolacha in 1.2.*)

## Instalar / Install

Baixe o `.dmg` em [Releases](https://github.com/guidelamuta/bolacha-studio-releases/releases/latest), abra e arraste o
app para **Applications**. O `.dmg` traz o app, o atalho para Applications, o guia em português
(`LEIA-ME.md`) e o guia em inglês (`README-EN.md`). Na primeira abertura, o app baixa as
ferramentas livres de disco que usa (cerca de 24 MB, uma vez só).

*Download the `.dmg` from [Releases](https://github.com/guidelamuta/bolacha-studio-releases/releases/latest), open it and
drag the app into **Applications**. The `.dmg` contains the app, the Applications shortcut, the
Portuguese guide (`LEIA-ME.md`) and the English guide (`README-EN.md`). On first launch the app
downloads the free disc tools it uses (about 24 MB, only once).*

## Atualizações / Updates

O app se atualiza sozinho: procura versão nova uma vez por dia (ou pelo menu Help →
*Check for Updates…*). Cada atualização é assinada (EdDSA), e o app só instala o que tiver a
assinatura certa. O `appcast.xml` desta pasta é o feed que ele consulta.

*The app updates itself: it looks for a new version once a day (or from the Help menu →
Check for Updates…). Every update is signed (EdDSA) and the app only installs what carries the
matching signature. `appcast.xml` in this folder is the feed it checks.*

## Ferramentas de disco e código-fonte / Disc tools and source code

O Bolacha Studio usa programas livres para codificar o vídeo e escrever os discos: ffmpeg/ffprobe (com
x264), dvdauthor/spumux, tsMuxeR e cdrecord, todos compilados a partir do código-fonte oficial. O app baixa
todos da Release [`tools`](https://github.com/guidelamuta/bolacha-studio-releases/releases/tag/tools),
que também traz o `disc-tools-3-sources.zip`: o código-fonte completo, a alteração no tsMuxeR e os
scripts de compilação. Cada programa mantém a sua licença (GPL 2.0 ou mais nova, Apache 2.0,
CDDL 1.0).

*Bolacha Studio runs free programs to encode video and write discs: ffmpeg/ffprobe (with x264),
dvdauthor/spumux, tsMuxeR and cdrecord, all built from their official source. The app downloads them from
the [`tools`](https://github.com/guidelamuta/bolacha-studio-releases/releases/tag/tools) release, which
also holds `disc-tools-3-sources.zip`: the complete source, the tsMuxeR change and the build
scripts. Each program keeps its own licence (GPL 2.0 or later, Apache 2.0, CDDL 1.0).*

## Termos de uso e marcas / Terms of use and trademarks

O Bolacha Studio é gratuito e fornecido como está, sem garantia de nenhum tipo; o uso é por conta
de quem usa. DVD e Blu-ray Disc são marcas dos seus respectivos donos, citadas só para dizer com
quais formatos o app trabalha. O Bolacha Studio é um projeto independente: não é certificado,
licenciado nem endossado pelos donos dessas marcas ou formatos. Mac e macOS são marcas da Apple Inc.

*Bolacha Studio is free and provided as is, without warranty of any kind; you use it at your own
risk. DVD and Blu-ray Disc are trademarks of their respective owners, named only to say which
formats the app works with. Bolacha Studio is an independent project: it is not certified, licensed
or endorsed by the owners of those trademarks or formats. Mac and macOS are trademarks of Apple Inc.*

Este repositório não tem código-fonte do app. / *This repository has no source code of the app.*
