# Umbriel Speed Test (`thiago/speedtest`)

Plugin nativo de medição de velocidade de internet desenvolvido para o ambiente **Umbriel / [Noctalia Shell](https://noctalia.dev/) (v5.8+)**.

Combina renderização nativa em OpenGL ES (Luau declarativo, sem Qt nem GTK) com dois mostradores circulares logarítmicos lado a lado para **Download** e **Upload**, animações gráficas direcionais em tempo real a 60 FPS, leitura de **Ping** e **Jitter**, detecção de servidor/provedor e **histórico local persistente**.

<p align="center">
  <img src="preview.png" alt="Painel do Speed Test durante medição ao vivo" width="380" />
  <img src="preview-history.png" alt="Tela de histórico de medições com rolagem e média fixa" width="380" />
</p>

## O que o plugin faz

- **Dois mostradores logarítmicos lado a lado (`0 – 1 Gbps`):**
  - **Download (ciano `#22d3ee`):** arco aberto de 270° com suavização `OutCubic`, ponta luminosa pulsante, anel interno de 32 pontos com 3 ondas luminosas viajando no **sentido horário** e **14 traços radiais voando de fora para dentro**, acelerando conforme a velocidade medida.
  - **Upload (lilás `#a78bfa`):** arco aberto de 270° com suavização `OutCubic`, ponta luminosa pulsante, anel interno de 32 pontos com 3 ondas luminosas viajando no **sentido anti-horário** e **14 partículas circulares irradiando de dentro para fora**.
- **Latência (Ping), Jitter e Metadados:** mede latência sem carga, jitter, servidor mais próximo e operadora (ISP) utilizando o binário oficial **Speedtest CLI** instalado no sistema.
- **Histórico persistente:** armazena até **100 medições** localmente (`history.json`) em uma tabela com **cabeçalho fixo**, **área de rolagem vertical exclusiva para as medições** (sem alterar o tamanho do painel), **linha fixa de Média** no rodapé da tabela e botão de limpeza com confirmação em dois cliques.
- **Widget na barra + Atalho no Control Center:**
  - Ícone de velocímetro (`gauge`) na barra que pulsa suavemente a cada 700 ms durante o teste e exibe a velocidade ao vivo no tooltip.
  - Clique esquerdo abre/fecha o painel; clique do meio inicia ou interrompe o teste diretamente em segundo plano.
  - Teclas `Space` ou `Enter` iniciam/interrompem o teste com o painel aberto; `Esc` fecha o painel.
- **Execução em segundo plano (`[[service]]`):** o teste continua executando e salva o resultado no histórico mesmo se o painel for fechado, com watchdog automático de 45s e cancelamento limpo via `SIGTERM`.
- **Suporte a tradução (i18n):** usa o catálogo nativo `noctalia.tr()` com arquivos em `translations/`:
  - Inglês (`translations/en.json`, padrão/fallback)
  - Português do Brasil (`translations/pt-BR.json`)
  - Espanhol (`translations/es.json`)
  - Para adicionar outro idioma, basta criar `translations/<codigo-idioma>.json` (ex.: `fr.json`, `de.json`) seguindo as mesmas chaves.

## Requisitos e Dependências

- **Ambiente:** **Umbriel / Noctalia Shell `>= 5.8.0`** com suporte a **`plugin_api >= 55`** (`ui.ring`, transformações compositadas GPU `translateX`/`translateY`/`rotation`/`scale`, `panel.setNeedsFrameTick` e `noctalia.tr`).
- **Compositor Wayland:** Umbriel (ou qualquer compositor Wayland suportado pelo Noctalia, como Hyprland, Niri, Sway, Mango, Labwc).
- **Speedtest CLI oficial (`speedtest`):** binário de linha de comando oficial da Ookla, instalado separadamente pelo usuário (não incluído nem redistribuído neste repositório).
  - **Arch / CachyOS (AUR):** `yay -S ookla-speedtest-bin` (ou `paru -S ookla-speedtest-bin`)
  - **Outras distribuições:** consulte a [página oficial do Speedtest CLI](https://www.speedtest.net/apps/cli).
  - **Primeiro uso (obrigatório):** execute `speedtest` uma vez no terminal para ler e aceitar os termos de licença (EULA/GDPR) da Ookla para uso pessoal e não comercial. O plugin **não** aceita a licença automaticamente.

> **Nota sobre licenciamento:** este plugin é um projeto independente sob licença MIT, sem afiliação ou endosso da Ookla. Ele apenas invoca o binário `speedtest` previamente instalado e autorizado pelo usuário no sistema.

## Instalação

1. Clone o repositório na pasta de plugins locais do Noctalia:

```bash
git clone https://github.com/ArchGuima/umbriel-speedtest.git ~/.local/share/noctalia/plugins/speedtest
```

2. Valide e ative o plugin:

```bash
noctalia plugins lint ~/.local/share/noctalia/plugins/speedtest
noctalia msg plugins enable thiago/speedtest
```

3. *(Opcional)* Adicione o widget `thiago/speedtest:widget` na configuração da sua barra do Noctalia e/ou o atalho `thiago/speedtest:toggle` no Control Center.

## Uso via IPC / Atalhos

```bash
# Abrir ou fechar o painel
noctalia msg panel-toggle thiago/speedtest:panel

# Abrir o painel já iniciando um teste
noctalia msg panel-open thiago/speedtest:panel start

# Abrir direto na tela de histórico
noctalia msg panel-open thiago/speedtest:panel history
```

## Privacidade e Segurança

- **Somente sob demanda:** nenhum tráfego de rede é gerado em segundo plano; as conexões ocorrem apenas quando você inicia um teste.
- **Execução local sob demanda:** o plugin apenas invoca o binário `speedtest` já instalado no sistema via `--format=jsonl --progress=yes`, sem exigir privilégios administrativos (`sudo`/`pkexec`).
- **Armazenamento local privado:** o histórico fica salvo apenas localmente no diretório de dados do plugin gerenciado pelo Noctalia (`noctalia.pluginDataDir()`, permissões `0700`/`0600`), limitado a 100 registros / 256 KB.

## Estrutura do Projeto

```text
umbriel-speedtest/
├── plugin.toml                 # Manifesto do plugin Noctalia (API 55)
├── panel.luau                  # Interface declarativa e animações a 60 FPS
├── service.luau                # Serviço em background, watchdog e histórico
├── widget.luau                 # Widget da barra com pulso e tooltip ao vivo
├── shortcut.luau               # Tile para o Control Center
└── translations/
    ├── en.json                 # Inglês (fallback)
    ├── pt-BR.json              # Português do Brasil
    └── es.json                 # Espanhol
```

## Licença

[MIT](LICENSE)
