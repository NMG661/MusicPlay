# Changelog — MusicPlay

Todas as versões distribuídas publicamente ficam neste repositório em [`apk/`](apk/) e, quando disponíveis, em [Releases](https://github.com/SEU-USUARIO/MusicPlay/releases).

## 3.14 — 28/12/2026

**Notificação**
- Os botões **Faixa anterior** e **Próxima faixa** agora aparecem por padrão na notificação.
- Limite de 5 ações do Android respeitado: `−10s`, `Faixa anterior`, `Tocar/Pausar`, `Próxima faixa`, `+10s`.
- O botão de favoritar não aparece na notificação (prioridade para os controles de faixa).

**Widgets**
- Nova tela de configuração do widget, com:
  - Prévia em tempo real no topo.
  - **Tema do widget**: claro, escuro, combinar com o sistema, adaptado da arte do álbum e adaptar do papel de parede.
  - Controle de **transparência** com percentual.
  - Abas **Simples**, **Avançado** e **Fila tocando agora**.
  - Opções de capa do álbum, artista, adicionar às playlists, adicionar/remover favoritos, botões de faixa e fila.
  - Botão circular de confirmação.
- Widget real atualizado com tema, transparência, botão de adicionar à playlist e fila no tamanho 4×2.
- Nova opção **“Ver prévia em tempo real”** em Configurações → Notificações e widgets, que salva os padrões globais dos widgets novos.

**Correções**
- Ajustes de layout e sobreposição na prévia do widget.

## 3.13 — 27/12/2026

- Reprodução de **vídeos como áudio**.
- Varredura de arquivos **DSD**.
- Modo de **áudio direto (sem DSP)** para saídas USB/HDMI.
- Notificação de mídia reformulada.
- **Widgets em 3 tamanhos** (compacto 2×2, padrão 4×1, grande 4×2) com configuração por widget.
- Idiomas **Português, English, Español**.

## Versões anteriores (3.9 – 3.12)

- Base do player local: biblioteca, artistas, álbuns, pastas, playlists, favoritas, recentes e mixes.
- Ordem de reprodução sempre fiel à lista; modo aleatório apenas quando acionado manualmente.
- Configurações no visual original ou por categorias, tema inicial e tutorial de primeiro uso.
- Correções de navegação e estabilidade (menu lateral, tela do player e voltar protegido).
- Transferência por Wi-Fi, backup e restauração, widgets e notificação.
