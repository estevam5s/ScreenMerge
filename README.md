<div align="center">

<img src="docs/marca/logo.svg" alt="Logo: ScreenMerge" width="120" />

# ScreenMerge: dois monitores viram uma tela só no macOS

**Duas telas de 1920×1080 passam a ser um ultrawide de 3840×1080.**

Aplicativo nativo da barra de menus, em Swift. Cria um monitor virtual, captura com o ScreenCaptureKit e desenha cada metade num monitor, com tela cheia, Dock e Spaces atravessando a emenda.

🔗 **Site do autor:** [www.estevamsouza.com.br](https://www.estevamsouza.com.br)

> 🤝 **Vai continuar o projeto (você ou outro agente/dev)?** O aplicativo inteiro está em `Sources/main.swift`. A captura usa IOSurface sem cópia: qualquer conversão de pixel no caminho derruba os 60 quadros por segundo.

<br/>

![Swift 5.9](https://img.shields.io/badge/Swift_5.9-F05138?style=for-the-badge&logo=swift&logoColor=white)
![macOS 14+](https://img.shields.io/badge/macOS_14%2B-000000?style=for-the-badge&logo=apple&logoColor=white)
![ScreenCaptureKit](https://img.shields.io/badge/ScreenCaptureKit-1F6FEB?style=for-the-badge&logoColor=white)
![MIT](https://img.shields.io/badge/MIT-111827?style=for-the-badge&logoColor=white)

</div>

---

## 📑 Sumário

1. [O que é](#-o-que-é)
2. [É um SaaS ou Micro-SaaS?](#-é-um-saas-ou-micro-saas)
3. [Em números](#-em-números)
4. [Como funciona em 30 segundos](#-como-funciona-em-30-segundos)
5. [O que é](#-o-que-é-1)
6. [Como funciona por dentro](#-como-funciona-por-dentro)
7. [Requisitos](#-requisitos)
8. [Instalação](#-instalação)
9. [Uso](#-uso)
10. [Arquitetura](#-arquitetura)
11. [Problemas comuns](#-problemas-comuns)
12. [Limitações](#-limitações)
13. [Perguntas frequentes](#-perguntas-frequentes)
14. [Licença](#-licença)

---

## 🎯 O que é

App nativo para macOS que junta dois monitores 1920x1080 num único display virtual de 3840x1080 sem emenda. Captura o display virtual a 60 fps com ScreenCaptureKit, renderiza cada metade num monitor, move as janelas e prende o cursor. Alternativa gratuita ao BetterDisplay Pro.

---

## 🏷 É um SaaS ou Micro-SaaS?

Aplicativo gratuito. Não tem conta, plano nem cobrança.

---

## 📊 Em números

| Item | Quantidade |
|---|---|
| Resolução final | 3840×1080 (dois monitores 1920×1080) |
| Taxa de captura | 60 fps, formato BGRA |
| Arquivos de código | 1 (`Sources/main.swift`) |
| Linhas de código | ~770 em Swift |
| Dependências | BetterDisplay CLI para criar o display virtual |

---

## ⚡ Como funciona em 30 segundos

1. O BetterDisplay CLI cria um display virtual de 3840×1080, que o macOS trata como um monitor só.
2. O ScreenCaptureKit captura esse display a 60 fps.
3. Cada metade da imagem vai para um overlay em tela cheia num dos monitores físicos, sem copiar pixels.
4. O app move as janelas e prende o cursor para que tudo atravesse a emenda como se fosse uma tela.

---

## 📌 O que é

Quem liga dois monitores Full HD num Mac (por DisplayLink, dock USB-C ou adaptador) recebe duas telas separadas:
uma janela em tela cheia ocupa só uma delas e a emenda no meio interrompe qualquer coisa larga, como uma linha do
tempo de vídeo, uma planilha ou um jogo. O ScreenMerge cria um display virtual de 3840×1080, captura o que o macOS
desenha nele e mostra a metade esquerda num monitor e a metade direita no outro.

| Sem ScreenMerge | Com ScreenMerge |
|---|---|
| Dois displays de 1920×1080 | Um display de 3840×1080 |
| Tela cheia ocupa um monitor | Tela cheia ocupa os dois |
| Dock e Spaces por monitor | Dock e Spaces únicos |
| Janela cortada ao cruzar a emenda | Janela contínua de ponta a ponta |

---

## ⚡ Como funciona por dentro

```mermaid
flowchart LR
  BD["BetterDisplay CLI<br/>cria o display virtual"] --> V["Display virtual<br/>3840×1080"]
  V -->|ScreenCaptureKit<br/>60 fps, BGRA| C["Captura"]
  C -->|IOSurface<br/>sem cópia| L["Overlay esquerdo<br/>contentsRect 0 a 0,5"]
  C -->|IOSurface<br/>sem cópia| R["Overlay direito<br/>contentsRect 0,5 a 1"]
  L --> ME["Monitor esquerdo"]
  R --> MD["Monitor direito"]
  T["CGEventTap"] -.->|prende o cursor| V
```

1. **Cria o display virtual** de 3840×1080 pelo `betterdisplaycli` (a versão gratuita do BetterDisplay basta).
2. **Captura** o display virtual a 60 fps com ScreenCaptureKit.
3. **Mostra cada metade** numa janela de overlay que cobre um monitor físico. O corte é feito pelo `contentsRect`
   de uma `CALayer`, na GPU, sem copiar o quadro.
4. **Move as janelas** que estavam nos monitores físicos para o display virtual (AppleScript via System Events).
5. **Prende o cursor** dentro do display virtual com um `CGEventTap`, para o mouse não "cair" atrás dos overlays.

Ao desativar, o caminho é o inverso: as janelas voltam para os monitores físicos, os overlays saem e o display
virtual é destruído.

---

## 💻 Requisitos

| Item | Detalhe |
|---|---|
| Sistema | macOS 14 Sonoma ou mais novo |
| BetterDisplay | Gratuito. O app procura o CLI em `/opt/homebrew/bin/betterdisplaycli` |
| Monitores | Dois externos de 1920×1080 |
| Permissões | Gravação de Tela, Acessibilidade e Automação (System Events) |
| Para compilar | Xcode 15 ou Command Line Tools com Swift 5.9 |

```bash
brew install --cask betterdisplay
brew install waydabber/betterdisplay/betterdisplaycli
```

---

## 💻 Instalação

### 1. Compilar

```bash
git clone https://github.com/estevam5s/ScreenMerge.git
cd ScreenMerge
swift build -c release
```

### 2. Montar o `.app`

O macOS só guarda a permissão de Gravação de Tela para um app com identificador fixo, por isso o binário vai dentro
de um bundle:

```bash
APP=/Applications/ScreenMerge.app
mkdir -p "$APP/Contents/MacOS"
cp .build/release/ScreenMerge "$APP/Contents/MacOS/"

cat > "$APP/Contents/Info.plist" << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleExecutable</key>
    <string>ScreenMerge</string>
    <key>CFBundleIdentifier</key>
    <string>com.estevam.screenmerge</string>
    <key>CFBundleName</key>
    <string>ScreenMerge</string>
    <key>CFBundleVersion</key>
    <string>3.0</string>
    <key>CFBundleShortVersionString</key>
    <string>3.0</string>
    <key>LSMinimumSystemVersion</key>
    <string>14.0</string>
    <key>LSUIElement</key>
    <true/>
    <key>NSScreenCaptureUsageDescription</key>
    <string>ScreenMerge precisa capturar o display virtual para renderizar nos monitores fisicos.</string>
</dict>
</plist>
EOF

codesign -f -s - --deep "$APP"
xattr -cr "$APP"
```

`LSUIElement` deixa o app só na barra de menus, sem ícone no Dock.

### 3. Permissões (primeira vez)

1. Abra o ScreenMerge e conceda **Gravação de Tela** quando o macOS pedir.
2. Em **Ajustes do Sistema → Privacidade e Segurança → Acessibilidade**, ative o ScreenMerge (sem ela o cursor não é preso).
3. Na primeira ativação, permita que o ScreenMerge controle o **System Events** (é o que move as janelas).
4. Feche e abra o app de novo.

---

## 💻 Uso

| Ação | Como |
|---|---|
| Abrir o painel | Ícone do ScreenMerge na barra de menus |
| Juntar as telas | Botão **Ativar Merge** |
| Abrir já juntando | `open /Applications/ScreenMerge.app --args --activate` |
| Soltar ou prender o cursor | **Ctrl+Shift+Esc**, ou o botão no painel |
| Voltar ao normal | Botão **Desativar Merge** |

Com o cursor solto dá para usar a tela do MacBook normalmente; prenda de novo para voltar a trabalhar na tela larga.

Para abrir junto com o Mac: **Ajustes do Sistema → Geral → Itens de Início**, adicione o ScreenMerge. Para ativar
automaticamente, crie um atalho no app Atalhos que rode o comando `open` acima.

---

## 🧠 Arquitetura

Tudo está em [`Sources/main.swift`](Sources/main.swift), dividido por `// MARK:`:

| Parte | Responsabilidade |
|---|---|
| `BD` | Chama o `betterdisplaycli` numa fila própria: garante o BetterDisplay aberto, cria e remove o display virtual e ajusta a resolução |
| `OverlayWindow` | Janela sem borda, acima de tudo, que cobre um monitor físico e mostra uma das metades |
| `Capture` | `SCStream` a 60 fps do display virtual; entrega cada `IOSurface` às duas camadas |
| `MergeController` | Orquestra ativar e desativar: acha os monitores, cria o virtual, move as janelas, liga o event tap |
| `MergeView` | Painel SwiftUI da barra de menus (estado, botões, cursor) |
| `AppDelegate` | Item da barra de menus e a flag `--activate` |

Decisões que valem saber antes de mexer:

- **Sem cópia de quadro.** A captura entrega `IOSurface`; as duas camadas apontam para a mesma superfície e cada uma
  recorta a sua metade com `contentsRect`. É isso que mantém 60 fps com pouca CPU.
- **Quem é esquerdo e quem é direito** sai da posição dos monitores em Ajustes → Monitores. Se as metades aparecerem
  trocadas, arraste os monitores lá.
- **O cursor fica preso por um event tap**, não por `CGWarpMouseCursorPosition` a cada movimento: sem Acessibilidade o
  app funciona, mas o cursor pode sair da área virtual.

---

## 🩹 Problemas comuns

| Sintoma | Causa e saída |
|---|---|
| "Screen Recording not granted" no log | Conceda Gravação de Tela. Depois de recompilar, remova o app da lista e conceda de novo: a assinatura mudou |
| Cursor escapa para trás dos overlays | Falta Acessibilidade. Ative e reabra o app |
| Janelas não mudam de tela ao ativar | Falta a permissão de Automação para o System Events |
| Nada acontece ao ativar | O `betterdisplaycli` não está em `/opt/homebrew/bin` (Mac Intel instala em `/usr/local/bin`: crie um link) |
| Vídeo protegido aparece preto | Conteúdo com HDCP não é capturado; limitação do macOS, não do app |
| Pequeno atraso no movimento | É o tempo de um quadro de captura (cerca de 16 ms a 60 fps) |

Para ver o log: rode o binário direto, `/Applications/ScreenMerge.app/Contents/MacOS/ScreenMerge`, e leia as linhas
`[ScreenMerge]`.

---

## 📌 Limitações

- Feito para dois monitores iguais de 1920×1080; outras resoluções exigem mudar o tamanho do display virtual.
- Depende do BetterDisplay para criar o display virtual (a API pública do macOS não cria um).
- O que aparece nos monitores é uma captura: há a latência de um quadro e conteúdo com HDCP fica preto.
- Recompilar troca a assinatura ad-hoc e o macOS pede a Gravação de Tela de novo.

---

## ❓ Perguntas frequentes

**Serve para monitores de tamanhos diferentes?**
Foi feito para dois monitores iguais de 1920×1080. Veja **Limitações**.

**Por que o macOS pede permissão de gravação de tela?**
O aplicativo precisa ler o monitor virtual para desenhá-lo nos dois monitores. Nada é gravado nem enviado.

**Substitui o BetterDisplay Pro?**
Só no recurso de juntar telas.

---

## 📄 Licença

MIT, conforme declarado pelo autor. O arquivo `LICENSE` ainda não foi incluído no repositório.

---

<div align="center">

Feito por [Estevam Souza](https://www.estevamsouza.com.br)

</div>
