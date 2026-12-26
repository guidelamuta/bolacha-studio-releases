<img src="assets/bolacha-studio-icone.png" width="96" align="right" alt="">

# Bolacha Studio

**Autoração de DVD e Blu-ray no Mac: menus, timelines, capítulos, legendas e várias trilhas de som, gravados em pasta, imagem ou disco.**

[English](README-EN.md) · [Guia completo](guia/LEIA-ME.md) · [Histórico de versões](CHANGELOG.md)

![Bolacha Studio](assets/bolacha-studio.png)

## Recursos

- DVD (NTSC ou PAL) e Blu-ray (1080p e 1080i), com menus que funcionam no aparelho da sala
- Menus da biblioteca ou de um `.psd` em camadas; botões criados sozinhos para cada timeline ou capítulo
- Várias trilhas de som e de legendas por timeline, com idioma; botões que trocam o som e a legenda
- Fluxo das ligações, Disc Check (que avisa até faixa sem idioma) e um controle remoto virtual para testar antes de gravar
- Gera a pasta (VIDEO_TS ou BDMV), a imagem `.iso` ou grava direto no disco, conferindo arquivo por arquivo

## Baixar e instalar

- **Baixar:** [versão 2026.12.26 (.dmg)](https://github.com/guidelamuta/bolacha-studio-releases/releases/download/v2026.12.26/BolachaStudio-2026.12.26.dmg) · [página da versão](https://github.com/guidelamuta/bolacha-studio-releases/releases/tag/v2026.12.26)
- **Requisitos:** Mac com chip Apple · macOS 14 (Sonoma) ou mais novo · gravador de DVD ou Blu-ray para gravar discos
- **Primeira abertura:** o app não é verificado pela Apple: no macOS 15 ou mais novo, tente abrir e depois vá em *Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim* (o macOS pode pedir isso primeiro para o `.dmg` e depois para o app); no macOS 14, botão direito → *Abrir*. Ou no Terminal: `xattr -dr com.apple.quarantine "/Applications/Bolacha Studio.app"`. [Passo a passo](#instalar)
- **Atualizações:** automáticas, ou pelo menu Bolacha Studio → *Verificar atualizações…*
- **Apoie:** gostou do app? [Um café pelo Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — opcional, o app continua gratuito

O `.dmg` traz o app, o atalho para Applications, o guia em português (`LEIA-ME.md`) e em inglês (`README-EN.md`).
`appcast.xml` nesta pasta é o feed que o app consulta para se atualizar.

## Instalar

1. Baixe o `.dmg` acima (ou em [Releases](https://github.com/guidelamuta/bolacha-studio-releases/releases/latest)), abra e
   arraste o **Bolacha Studio** para **Applications**.
2. **Primeira abertura (app não verificado pela Apple).** O app não tem a assinatura paga da Apple, então na
   primeira vez o macOS bloqueia com um aviso de que não pode verificar o desenvolvedor. Ele pode bloquear primeiro o
   próprio `.dmg` e depois o app: libere cada um do mesmo jeito, e nunca clique em *Mover para o Lixo*. Para liberar:
   - **macOS 15 (Sequoia) ou mais novo:** tente abrir o app uma vez e feche o aviso. Vá em
     **Ajustes do Sistema → Privacidade e Segurança**, role até o fim e clique em **Abrir Mesmo Assim** ao lado
     do nome do app. Confirme com **Abrir Mesmo Assim** e digite a senha do Mac.
   - **macOS 14 (Sonoma):** clique com o **botão direito** no app em Applications → **Abrir** → **Abrir**.
   - **Ou, de uma vez, pelo Terminal:**
     ```
     xattr -dr com.apple.quarantine "/Applications/Bolacha Studio.app"
     ```
   Isso só é preciso na primeira vez. Depois o app abre normal, e as atualizações chegam sem esse aviso.
3. Na primeira abertura, o app baixa as ferramentas livres de disco que usa (cerca de 24 MB, uma vez só).

(Chamava-se Discwright até a 1.1 e Bolacha na 1.2; ao abrir, ele se renomeia sozinho na pasta Applications.)

## Atualizações

O app se atualiza sozinho: procura versão nova uma vez por dia (ou pelo menu Bolacha Studio → *Verificar atualizações…*).
Cada atualização é assinada (EdDSA), e o app só instala o que tiver a assinatura certa. O `appcast.xml` desta
pasta é o feed que ele consulta, e o [histórico de versões](CHANGELOG.md) diz o que mudou em cada uma.

## Apoie

O Bolacha Studio é gratuito e continua gratuito. Se ele ajuda no seu trabalho, você pode apoiar com um café:
[buymeacoffee.com/guidelamuta](https://buymeacoffee.com/guidelamuta) (também em Ajuda → *Apoiar o Bolacha Studio*).
A doação é um presente: não compra licença, recurso nem suporte.

## Problemas e sugestões

Abra uma [issue](https://github.com/guidelamuta/bolacha-studio-releases/issues/new/choose) dizendo a versão, o macOS,
o tipo de disco e o que aconteceu.

## Licenças e créditos

Bolacha Studio © 2026 Guilherme Delamuta é software livre sob a [Licença Pública Geral Affero GNU (AGPL), versão 3](LICENSE):
você pode usar, copiar, modificar e compartilhar, e quem compartilhar uma versão modificada, ou oferecê-la a
outras pessoas pela rede, precisa compartilhar o código-fonte sob a mesma licença. Não há garantia. O código-fonte
de cada versão fica ao lado do `.dmg`, na [página da versão](https://github.com/guidelamuta/bolacha-studio-releases/releases/tag/v2026.12.26) (`BolachaStudio-<versão>-source.zip`).

O Bolacha Studio usa programas livres para codificar o vídeo e escrever os discos, todos compilados a partir do
código-fonte oficial e baixados pelo app da Release [`tools`](https://github.com/guidelamuta/bolacha-studio-releases/releases/tag/tools),
que também traz o `disc-tools-3-sources.zip` (o código-fonte completo, a alteração no tsMuxeR e os scripts de compilação):

- **ffmpeg, ffprobe** (FFmpeg developers) · **x264** (x264 project) — GPL 2.0+
- **dvdauthor, spumux** (Scott Smith e colaboradores) — GPL 2.0+
- **tsMuxeR** (seus colaboradores) — Apache 2.0
- **cdrecord / cdrtools** (Joerg Schilling) — CDDL 1.0
- **libpng** — licença libpng · **FreeType** — licença FreeType (partes deste software são copyright © The FreeType Project, www.freetype.org)
- Cerca de 65 bibliotecas Rust no motor (**image**, **psd**, **rodio**, **serde**, **ab_glyph** e outras) — MIT, Apache 2.0, Zlib, ISC, BSD
- **Ubuntu Light** (Canonical, Ubuntu Font Licence), o texto de menus e legendas quando nenhuma fonte é escolhida
- **OndaKit** (a base da janela) — AGPL 3
- **Sparkle** (Sparkle Project) — MIT

Os avisos completos estão em **Ajuda → Créditos** e **Ajuda → Licenças**, no `LICENCAS-TERCEIROS.txt` dentro do app e na pasta `LICENSES`
das ferramentas. O app não coleta dados pessoais. Este repositório guarda os instaladores e a página; o código-fonte vai em cada versão.

## Termos de uso e marcas

O Bolacha Studio é gratuito e fornecido como está, sem garantia de nenhum tipo; o uso é por conta de quem usa.
DVD e Blu-ray Disc são marcas dos seus respectivos donos, citadas só para dizer com quais formatos o app trabalha.
O Bolacha Studio é um projeto independente: não é certificado, licenciado nem endossado pelos donos dessas marcas
ou formatos. Mac e macOS são marcas da Apple Inc.
