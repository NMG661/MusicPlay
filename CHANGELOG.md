# Changelog — MusicPlay

Todas as versões distribuídas publicamente ficam neste repositório em [`apk/`](apk/) e, quando disponíveis, em [Releases](https://github.com/NMG661/MusicPlay/releases).

## 3.16 — 02/01/2027

**Destaque da música tocando**
- A faixa atual aparece com o título na cor de destaque do tema e barras animadas de equalizador antes do nome, em todas as listas, favoritos, fila e tela do player.
- As barras param de animar ao pausar e o destaque acompanha a troca de faixa.

**Aleatório melhorado**
- Histórico do ciclo aleatório salvo junto com a fila: músicas ainda não tocadas têm prioridade e o ciclo só recomeça quando todas as músicas da fila já tocaram.
- Ao fechar um ciclo, uma nova ordem é sorteada sem repetir a música atual em seguida; sem repetições consecutivas.
- Funciona em próxima, anterior, pausar/retomar e após reiniciar o app.

**Retomada após encerramento inesperado**
- Estado da reprodução salvo automaticamente a cada ~5s enquanto toca (e a cada ~10s pausado), ao pausar, ao trocar de faixa e ao fechar normalmente.
- São salvos: fila, índice, posição exata, modo aleatório, repetição, histórico do ciclo e se estava tocando ou pausada.
- Ao reabrir, a música volta do ponto salvo (não reinicia do 0:00) no estado em que estava.

**Playlists**
- Modo de reordenação manual com botões ↑/↓; a nova ordem fica salva após reiniciar.
- Edição de nome e descrição ("informações") da playlist.
- Remoção de faixas agora oferece **Desfazer** por alguns segundos (individual e em lote).
- Confirmação ao adicionar músicas informando o nome da playlist de destino.

**Reprodução em segundo plano**
- O serviço mantém a notificação em primeiro plano enquanto existe fila (mesmo pausado), evitando que o Android encerre o processo e deixe os controles da notificação sem resposta.
- Loop de atualização reduzido: 10×/s só enquanto toca, 2×/s quando pausado.

**Biblioteca**
- Varredura em lotes com atualização incremental: as músicas já aparecem na tela antes do fim da busca.
- Mensagens de busca sem resultado agora explicam o motivo e trazem botão para limpar pesquisa/filtros.

**Equalizador**
- Novo gráfico de resposta de frequência que acompanha em tempo real as bandas do equalizador do sistema ou do EQ paramétrico (DSP).
- Presets continuam com troca rápida, efeito imediato e preferências salvas.

**Player**
- Transições suaves ao trocar de faixa: capa com fade/zoom curto e título/artista deslizando com fade.
- Indicador animado de "tocando agora" no título e botão de favorito com animação de pulso.
- Barra de progresso interativa por toque/arraste; erro de reprodução mostra o motivo e o botão **Tentar novamente**.

**Modo som inteligente no sono**
- Novo modo no timer de desativação: monitora a bateria do aparelho e a do fone Bluetooth conectado (quando o dispositivo informa) ou usa a do aparelho para fones com fio/USB.
- Regras: acima do limite inicial o volume fica normal; entre o limite inicial e o limite de pausa o volume cai gradualmente; no limite de pausa (ou abaixo) a reprodução é pausada. Enquanto o aparelho carrega, nada é alterado.
- Limites configuráveis (padrão: começar a reduzir em 30%, pausar em 10%) e salvos nas preferências.

**Importar músicas (Compartilhar → MusicPlay)**
- O app agora aparece na lista de "Compartilhar" e "Abrir com" para arquivos de áudio (um ou vários).
- Nova tela **Importar músicas** para escolher o destino: playlist existente, nova playlist e/ou subpasta em `Music/MusicPlay`.
- Arquivos que já estão na biblioteca do Android ou que já existem na pasta de destino são referenciados sem duplicar; os novos são copiados para `Music/MusicPlay[/subpasta]`.

Todas as versões distribuídas publicamente ficam neste repositório em [`apk/`](apk/) e, quando disponíveis, em [Releases](https://github.com/NMG661/MusicPlay/releases).

## 3.15 — 28/12/2026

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
