<p align="center">
  <img src="Branding/quadra-icon-1024.png" width="128" alt="Ícone do Quadra">
</p>

<h1 align="center">Quadra</h1>

<p align="center">
  Organize as janelas do Mac numa grade. Grátis e de código aberto.<br>
  <a href="README.md">Read in English</a>
</p>

<p align="center">
  <a href="https://github.com/vulpini-br/quadra/releases/latest/download/Quadra.zip"><img src="docs/images/download-mac-pt-BR.png" width="300" alt="Baixar o Quadra para Mac"></a>
  &nbsp;
  <a href="https://apps.apple.com/br/app/id6836876160"><img src="docs/images/mac-app-store-badge-pt-BR.svg" height="57" alt="Baixar na Mac App Store"></a>
  &nbsp;
  <a href="https://github.com/vulpini-br/quadra/releases/download/windows-v1.3.0/Quadra-x64.exe"><img src="docs/images/download-windows-pt-BR.png" width="300" alt="Baixar o Quadra para Windows"></a>
  <br>
  <sub>Windows num PC com processador ARM (Snapdragon, Surface Pro X)? <a href="https://github.com/vulpini-br/quadra/releases/download/windows-v1.3.0/Quadra-arm64.exe">Baixe a versão ARM para Windows</a>.</sub>
</p>

<p align="center">
  <a href="https://appdropping.com/drops/quadra"><img src="docs/images/appdropping-badge.svg" width="180" alt="Destaque no AppDropping"></a>
</p>

O Quadra é um app de barra de menus que organiza as suas janelas numa grade. Aperte um
atalho ou clique no ícone, arraste na grade, e a janela vai para aquela área da tela.

> **Usa Windows?** O Quadra também roda no Windows 10 e 11: veja o [Quadra para Windows](Windows/README.pt-BR.md).

## O que ele faz

- **Arraste numa grade** para escolher qualquer área, com 1 a 20 colunas e linhas.
- **Painel translúcido** no meio da tela, com uma prévia de onde a janela vai parar.
- **Clique em outra janela** com a grade aberta para mover essa no lugar.
- **Layouts com atalho próprio**: salve áreas como "metade esquerda" ou "centro" e aplique com
  um atalho. Já vem com seis layouts prontos.
- **Espaços de trabalho**: salve onde ficam as janelas de vários apps e ponha todas de volta com
  um atalho. Os apps e documentos fechados são abertos para você.
- **Vários monitores**: escolha a tela no painel ou mande a janela para a próxima tela.
- **Pensado para monitores ultrawide**, e funciona com monitores em pé e telas de notebook.
- Espaço entre janelas, formato, tamanho e opacidade da grade ajustáveis.
- Em inglês e português do Brasil.

## Instalar

**Com o [Homebrew](https://brew.sh):**

```bash
brew install --cask vulpini-br/tap/quadra
```

Depois siga o passo 2 abaixo. Para atualizar no futuro: `brew upgrade --cask quadra`.

**Ou baixe direto:**

1. Baixe o [`Quadra.zip`](https://github.com/vulpini-br/quadra/releases/latest/download/Quadra.zip) (o botão **Baixar para Mac** lá em cima), descompacte e mova o
   **Quadra.app** para **Aplicativos**. As versões anteriores estão na
   [página de versões](https://github.com/vulpini-br/quadra/releases).
2. Abra o app e permita a **Acessibilidade** quando ele pedir: a janela de boas-vindas abre o lugar
   certo nos Ajustes do Sistema, onde você liga o Quadra. Nas versões mais novas do macOS, essa
   lista se chama **Controle do Dispositivo e Acesso a Dados**. O Quadra precisa disso para mover
   as janelas dos outros apps.

O Quadra é assinado com um Developer ID da Apple e verificado (notarizado) pela Apple, então o macOS
abre o app direto, sem bloquear.

Precisa do macOS 14 Sonoma ou mais novo, em Mac com Apple Silicon ou Intel.

### Atualizações

Uma vez por dia o Quadra pergunta ao GitHub se saiu uma versão nova e te avisa quando houver
(dá para desligar nos Ajustes). É a única vez que o Quadra usa a internet.

O macOS mantém a permissão de Acessibilidade quando o Quadra atualiza. A versão 1.3.1 mudou a
assinatura do Quadra, então, vindo da 1.3.0 ou anterior, libere uma vez mais: remova o Quadra da
lista com **–** e adicione de novo com **+** (ou siga a janela de boas-vindas).

## Como usar

| Atalho | O que faz |
|---|---|
| **⌃⌥G** ou clique no ícone da barra de menus | Abre a grade |
| Arrastar na grade | Leva a janela para aquela área |
| **← → ↑ ↓** / **↩** (com a grade aberta) | Metades / tela cheia |
| **esc** | Fecha a grade |
| **⌃⌥← → ↑ ↓**, **⌃⌥↩**, **⌃⌥C** | Layouts padrão: metades, tela cheia, centro |
| **⌃⌥⌘→** / **⌃⌥⌘←** | Leva para a próxima tela / tela anterior |

O menu abre com o botão direito no ícone ou na engrenagem do painel. Todos os atalhos podem ser
trocados em **Ajustes e layouts**.

### Espaços de trabalho

Arrume as janelas dos apps que você usa juntos, clique com o botão direito no ícone da barra de
menus e escolha **Salvar as janelas atuais como espaço de trabalho…**. Dê um atalho a ele em
**Ajustes e layouts → Espaços de trabalho**. O atalho põe cada janela de volta onde estava, na
mesma tela, e abre os apps e documentos que estiverem fechados.

<p align="center">
  <img src="docs/images/workspaces-pt-BR.png" width="560" alt="Espaços de trabalho nos ajustes do Quadra">
</p>

## Compilar

Precisa do macOS 14 ou mais novo e do Xcode 15.3 ou mais novo.

```bash
git clone https://github.com/vulpini-br/quadra.git
cd quadra
./build.sh --install   # gera o build/Quadra.app, copia para Aplicativos e abre
swift test             # roda os testes
```

Para mexer no código, abra o `Package.swift` no Xcode.

## Contribuir

Relatos de problemas, ideias e pull requests são bem-vindos, em português ou inglês.
Veja o [CONTRIBUTING.md](CONTRIBUTING.md).

## Apoie o Quadra

O Quadra é grátis. Se ele te ajuda, você pode apoiar o projeto com qualquer valor. O apoio paga a
conta de desenvolvedor da Apple (US$ 99 por ano), que mantém o Quadra assinado e verificado, e o
desenvolvimento.

**Pix**, para a Vulpini Contabilidade: aponte a câmera do app do banco para o QR code, ou use a chave
`contato@vulpini.com.br`.

<img src="docs/images/pix-qr.png" width="200" alt="QR code do Pix para apoiar o Quadra">

Pix copia e cola:

```
00020126440014br.gov.bcb.pix0122contato@vulpini.com.br5204000053039865802BR5921VULPINI CONTABILIDADE6009SAO PAULO62070503***6304518C
```

## Licença

[MIT](LICENSE)

O Quadra é feito pela [Vulpini](https://vulpini.com.br).
