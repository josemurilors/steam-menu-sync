<div align="center">

# steam-menu-sync

*Mantém o menu de aplicativos do Linux igual à sua biblioteca da Steam, com a arte do SteamGridDB, atualizado segundos depois de instalar ou remover um jogo.*

</div>

<p align="center">
  <img src="https://img.shields.io/badge/status-em_uso-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/licen%C3%A7a-MIT-blue" alt="Licença">
  <img src="https://img.shields.io/badge/stack-Bash_%7C_systemd_%7C_Python-blueviolet" alt="Stack">
</p>

| | |
| --- | --- |
| **Versão** | 1.0 |
| **Estado** | Em uso diário no Ubuntu (GNOME); KDE Plasma ainda não testado |
| **Contexto** | Projeto pessoal |
| **Alvo** | Linux com Steam nativa e systemd (sessão de usuário) |

> **Limite principal:** apaga de `~/.local/share/applications` todo `.desktop` cujo `Exec=` comece com `steam steam://rungameid/` e que não corresponda a um jogo instalado, inclusive os atalhos que a própria Steam cria. Não suporta a Steam em Flatpak.

## Início rápido

```bash
git clone https://github.com/josemurilors/steam-menu-sync.git
install -Dm755 steam-menu-sync/steam-menu-sync ~/.local/bin/steam-menu-sync
steam-menu-sync            # sincroniza uma vez
steam-menu-sync --install  # ativa a sincronização automática (systemd)
```

## 1. Objetivo

Para cada jogo instalado na Steam, e para cada jogo "não Steam" adicionado à biblioteca, cria um atalho `.desktop` no menu, com nome, ícone e comando `steam://rungameid/`. Atalhos de jogos desinstalados são removidos.

O ícone segue esta prioridade:

1. arte personalizada aplicada com o [SGDBoop](https://github.com/SteamGridDB/SGDBoop) (botão "Boop" do [SteamGridDB](https://www.steamgriddb.com));
2. o maior `steam_icon_<id>.png` que a Steam instalou em `~/.local/share/icons/hicolor`;
3. o ícone do cache da Steam (`appcache/librarycache`).

**Não faz:** baixar arte (quem baixa é o SGDBoop), nem criar atalhos para ferramentas (Proton, Steam Linux Runtime, Steamworks).

## 2. Como funciona

```mermaid
flowchart LR
    A["Steam instala / remove jogo<br>SGDBoop troca a arte"] -->|"PathChanged"| B["steam-menu-sync.path"]
    T["steam-menu-sync.timer<br>(30 s após o login, depois a cada 10 min)"] --> S
    B --> S["steam-menu-sync.service"]
    S --> D["~/.local/share/applications/steam-*.desktop"]
    S -.->|"opcional"| W["wsn-icons<br>(normaliza o ícone)"]
    D --> M["Menu do GNOME / KDE / outros"]
```

- O **`.path`** observa os `steamapps` de todas as bibliotecas (lidas do `libraryfolders.vdf`) e as pastas `userdata/*/config` e `config/grid`. O menu atualiza poucos segundos depois da mudança.
- O **`.timer`** é a rede de segurança: pega ícones que a Steam atualiza depois e bibliotecas novas.
- O nome do arquivo leva um hash do ícone (`steam-<appid>-<hash>.desktop`), porque o GNOME guarda o primeiro ícone que vê para cada id de aplicativo; com o hash, um ícone novo vira um atalho novo.
- Os jogos "não Steam" vêm do `shortcuts.vdf` (binário, lido por um parser embutido em Python). O id do `rungameid` é `(appid << 32) | 0x02000000`.
- Um arquivo só é regravado se o conteúdo mudou, para o menu não piscar à toa.

### Stack tecnológica

| Área | Escolha | Papel |
| --- | --- | --- |
| Script | Bash | Leitura dos `.acf`, geração dos `.desktop` |
| Parser VDF binário | Python 3 (só biblioteca padrão) | Lê o `shortcuts.vdf` |
| Gatilho | systemd `--user` (`.path` + `.timer`) | Executa ao detectar mudanças |
| Menu | Especificação freedesktop `.desktop` | Funciona em qualquer ambiente que siga o padrão |

## 3. Estrutura do repositório

```text
steam-menu-sync/
├── steam-menu-sync   # o script (sincroniza; --install cria as units do systemd)
├── LICENSE
└── README.md
```

## 4. Configuração

Tudo por variável de ambiente; os padrões servem para a Steam nativa.

| Variável | Padrão | Função |
| --- | --- | --- |
| `STEAM` | `~/.local/share/Steam` | Pasta da Steam |
| `APPS` | `~/.local/share/applications` | Onde os atalhos são gravados |
| `ICONS` | `~/.local/share/icons/hicolor` | Onde a Steam instala os ícones dos jogos |
| `CACHE` | `~/.local/share/icons/steam-menu-sync` | Cópias dos ícones de jogos "não Steam" |
| `NORM` | `~/.local/share/icons/WhiteSur-Normalized` | Tema gerado pelo wsn-icons |
| `WSN` | `~/.local/share/wsn-icons/wsn-icons.py` | Script do wsn-icons (se não existir, é ignorado) |

Para usar valores diferentes também no modo automático, edite `~/.config/systemd/user/steam-menu-sync.service` e acrescente `Environment=VAR=valor`.

### Integração com o wsn-icons (opcional)

Com o [wsn-icons](https://github.com/josemurilors/wsn-icons) instalado, cada ícone é normalizado no estilo macOS/WhiteSur **antes** de o atalho aparecer no menu, e o atalho passa a usar o nome do ícone no tema `WhiteSur-Normalized`. Sem ele, o atalho aponta direto para a imagem original.

## 5. Instalação e execução

### Pré-requisitos

- Steam nativa (pacote `.deb`/`.rpm`/distro), **não** Flatpak.
- systemd com sessão de usuário (`systemctl --user`).
- `bash`, `python3`, `md5sum`, `flock` (já vêm na maioria das distros).
- Opcional: [SGDBoop](https://github.com/SteamGridDB/SGDBoop) para trocar a arte pelo site do SteamGridDB.

### Passo a passo

1. Copie o script para o `PATH`:

   ```bash
   install -Dm755 steam-menu-sync ~/.local/bin/steam-menu-sync
   ```

2. Rode uma vez e confira o menu:

   ```bash
   steam-menu-sync
   ls ~/.local/share/applications/steam-*.desktop
   ```

3. Ative o modo automático. O `--install` grava `steam-menu-sync.{service,path,timer}` em `~/.config/systemd/user/` com os caminhos das **suas** bibliotecas e já os habilita:

   ```bash
   steam-menu-sync --install
   ```

   Rode `--install` de novo sempre que adicionar uma biblioteca da Steam em outro disco.

### Desinstalar

```bash
systemctl --user disable --now steam-menu-sync.path steam-menu-sync.timer
rm ~/.config/systemd/user/steam-menu-sync.{service,path,timer} ~/.local/bin/steam-menu-sync
rm ~/.local/share/applications/steam-*.desktop ~/.local/share/applications/steam-shortcut-*.desktop
```

### Verificação

```bash
bash -n steam-menu-sync && shellcheck -S warning steam-menu-sync
# simulação sem tocar no seu menu
APPS=$(mktemp -d) WSN=/nonexistent ./steam-menu-sync
```

## 6. Compatibilidade

O script só escreve arquivos `.desktop` padrão freedesktop em `~/.local/share/applications`; não depende de API do GNOME. Por isso deve funcionar em qualquer ambiente que leia esse padrão (GNOME, KDE Plasma, XFCE, Cinnamon, launchers como Vicinae/Rofi).

| Ambiente | Situação |
| --- | --- |
| GNOME (Ubuntu) | Testado, em uso |
| KDE Plasma | Não testado; o Plasma reindexa `~/.local/share/applications` sozinho (KSycoca) |
| Vicinae | Reiniciado automaticamente quando um atalho muda (a v0.31 perde atalhos regravados) |

## 7. Critérios de aceite

- [x] Jogo instalado aparece no menu com nome e ícone
- [x] Jogo desinstalado some do menu
- [x] Jogos "não Steam" aparecem e abrem pela Steam
- [x] Arte aplicada pelo SGDBoop substitui o ícone sem precisar relogar
- [x] Várias bibliotecas (outros discos) são lidas do `libraryfolders.vdf`
- [ ] KDE Plasma — não testado
- [ ] Steam em Flatpak — não suportada (o `Exec=` usa o binário `steam`)

## 8. Limites e evolução

**Dentro:** jogos instalados e atalhos "não Steam" visíveis. **Fora:** download de arte, jogos ocultos, Steam Flatpak/Snap.

**Limitações conhecidas:**

- Arte personalizada salva em JPEG pelo SGDBoop não é detectada (o original da Steam também é JPEG); outros formatos são.
- Trocar o ícone de um jogo muda o id do atalho; se ele estiver fixado no dock, é preciso fixar de novo.

**Evoluções possíveis:** suporte a Steam Flatpak (`flatpak run com.valvesoftware.Steam`), detecção de arte em JPEG pelo hash do nome.

## 9. Autor e licença

| Nome | Papel | GitHub |
| --- | --- | --- |
| José Murilo R. Sabalo | Autor | [@josemurilors](https://github.com/josemurilors) |

Licença: [MIT](LICENSE).
