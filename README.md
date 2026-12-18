<p align="center">
  <img src="https://github.com/diogopessoa/silverblue-one/blob/main/files/new_banner_silverblueone.png" alt="Silverblue One Banner" width="90%" style="border-radius: 8px;">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Fedora-Atomic%20OS-blue?style=for-the-badge&logo=fedora&logoColor=white" alt="Fedora OS">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
</p>

**Silverblue One** é um script de pós-instalação pessoal para [Fedora Atomic](https://fedoraproject.org/atomic-desktops/), compatível com as versões 42>45+.

## O que o script entrega

- **Bash Shell**: terminal configurado com [Starship](https://starship.rs/) (prompt), [fzf](https://github.com/junegunn/fzf) (busca com `Ctrl+R`, `Ctrl+T` e `Alt+C`) e histórico de comandos compartilhado entre abas (seta para cima ↑ no teclado)
- **Homebrew**: gerenciador de pacotes para programas CLI
  - Instala com `brew`: Starship + fzf + Btop + fastfetch
- **Terminal**: integrado e configurado com **Bash** e **Homebrew**; mantém as notificações de comandos concluídos do Ptyxis funcionando
- **Bootc Manager**: CLI simples para gerenciar o sistema atômico com Bootc
- **Distrobox**: contêiner para instalar e executar distribuições Linux via terminal
- **Alias Distrobox (APT & DNF)**: cria `alias` para executar `apt` (Ubuntu) e `dnf` (Fedora) via Distrobox
- **Micro**: editor de texto de terminal, instalado via Flatpak (Flathub) com `alias micro`
- **Fontes Office**: compatível com OnlyOffice, LibreOffice e etc.
- **Hatter**: tema de ícones com visual moderno e consistente sem perder o estilo original
- **Desativa network wait-online**: acelera a inicialização do sistema
- **Remove Fedora Flatpak**: transição para o Flathub e FlatPark
- **Flathub e FlatPark remotes**: migra os programas do Fedora para Flatpak do Flathub e FlatPark e instala mais apps da minha preferência pessoal
- **Idempotente**: o bloco do `~/.bashrc` usa marcadores, então rodar o script de novo não duplica configurações

## Compatibilidade

- Fedora Silverblue
- Fedora Kinoite
- Fedora COSMIC Atomic
- Fedora Atomic base

## Instalação

Execute:

```bash
curl -fsSL https://raw.githubusercontent.com/diogopessoa/silverblue-one/main/install.sh | bash
````

Após a instalação, reinicie o sistema para aplicar todos os ajustes.

```bash
systemctl reboot
```

## Destino dos Arquivos

Após a execução do script, os arquivos estarão localizados em:

```text
/ (root)
├── etc/
│   ├── profile.d/
│   │   └── homebrew.sh              <-- Script de inicialização do Brew (Bash/Zsh)
│   └── shells                       <-- Lista de shells válidos (inclui o Zsh do Brew)
│
└── var/home/user/                   
    ├── .zshrc                       <-- Configuração principal (Brew env, Starship, Aliases e Plugins)
    │
    ├── .local/
    │   └── share/
    │       ├── fonts/
    │       │   └── office_fonts/    <-- Fontes de escritório (.ttf/.otf)
    │       │
    │       └── icons/
    │           └── Hatter/          <-- Tema de ícones Hatter
    │
    └── ../linuxbrew/.linuxbrew/     <-- Instalação do Homebrew
        └── share/
            ├── zsh-autosuggestions/ <-- Plugin de sugestões automáticas
            └── zsh-syntax-highlighting/ <-- Plugin de destaque de sintaxe
```


## Alias APT DNF e Distrobox

Para utilizar os comandos `apt` e `dnf` no terminal com Distrobox é necessário que os containers **Ubuntu** e **Fedora** tenham o mesmo nome:

- ubuntu
- fedora

## Ajustes Pós Script

Após concluir a execução do script, fazer os [meus ajustes](https://github.com/diogopessoa/silverblue-one/blob/main/files/meus-ajustes.md)  pessoais de programas. 
  
## Licença

- [MIT](https://github.com/diogopessoa/silverblue-one/blob/main/LICENSE)

## Referências 

* [Fedora Atomic Desktops](https://fedoraproject.org/atomic-desktops/)
* [Homebrew](https://brew.sh)
* [Distrobox](https://distrobox.it)
* [Hatter Icons Theme](https://github.com/Mibea/Hatter)
* [Bootc](https://bootc.dev/)
* [Flathub](https://flathub.org/)
* [FlatPark](https://flatpark.org/)
