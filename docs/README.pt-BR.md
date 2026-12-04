# recomp-patches

[English](../README.md) | **Português (Brasil)**

Patches e cheats que escrevemos para jogos que rodam pelos nossos recompiladores e forks de emuladores
([PS2Recomp](https://github.com/batatinhafcbatatinha-pixel/PS2Recomp),
[AnyPS5](https://github.com/batatinhafcbatatinha-pixel/AnyPS5),
[KytyPS5](https://github.com/batatinhafcbatatinha-pixel/KytyPS5) e os outros que o
[port launcher](https://github.com/batatinhafcbatatinha-pixel/port-installer) conhece). Aqui entra só trabalho
nosso: os repositórios das comunidades (patches do PCSX2, CWCheat, patches de jogos do Xenia, GoldHEN) continuam
onde estão e o launcher já os lista.

Nada neste repositório é código ou dado de jogo. Um patch contém onde escrever e os valores que escrevemos.

## O que tem aqui

| Console | Jogo | Patch | Arquivo |
| --- | --- | --- | --- |
| PS2 | The Sopranos: Road to Respect | 60 fps | `ps2/SLUS-21388_sopranos-road-to-respect.pnach` |
| PSP | Grand Theft Auto: Chinatown Wars (ULUS-10490, 1.01) | 60 fps | `psp/ULUS-10490/60fps.toml` |
| PS5 | Control Ultimate Edition | Saída e renderização 854x480 | `ps5/PPSA01949/render-480p-output-480p.json` |
| PS5 | Control Ultimate Edition | Saída e renderização 1280x720 | `ps5/PPSA01949/render-720p-output-720p.json` |
| PS5 | Control Ultimate Edition | Saída e renderização 1920x1080 | `ps5/PPSA01949/render-1080p-output-1080p.json` |
| PS5 | Grand Theft Auto V | Saída e renderização 1280x720, modo Performance | `ps5/PPSA04264/render-720p-output-720p.json` |
| PS5 | Grand Theft Auto V | Saída e renderização 1920x1080, modo Performance | `ps5/PPSA04264/render-1080p-output-1080p.json` |

## Como usar

**Port launcher.** Selecione o jogo, abra **Patches** (menu Jogo), escolha **Add repository** e cole
`batatinhafcbatatinha-pixel/recomp-patches/ps2` (jogos de PS2) ou `batatinhafcbatatinha-pixel/recomp-patches/ps5`
(jogos de PS5). Os itens de PS2 são aplicados com **Apply** (`tools/ps2port hotpatch`). Os itens de PSP (listados
pelos launchers depois da v0.10.0) vão para o `patches.toml` do port; o `tools/pspport` do PSPRecomp os traduz e
compila no próximo play. Manualmente: copie o arquivo para `<port>/patches.toml`. Os itens de PS5 aparecem na
lista; para aplicá-los pelo launcher é preciso um launcher e um `tools/ps5port` do AnyPS5 com suporte ao formato
JSON deste repositório, que ainda não foi lançado. Até lá, use a ferramenta abaixo.

**AnyPS5 `tools/ps5port`** (inclui escritas em memória): coloque o arquivo JSON na pasta `patches` do port
(`.local/ports/<TITLE ID>/patches/`); ele é aplicado a cada PLAY e remover o arquivo desfaz o patch.

**Manualmente, port do AnyPS5** (os módulos convertidos em `build/out/app0`; recompilar o port desfaz o patch):

    python tools/recomp_patch.py apply ps5/PPSA01949/render-720p-output-720p.json <port>/build/out/app0
    python tools/recomp_patch.py revert <port>/build/out/app0

**Manualmente, KytyPS5** (nada muda no disco, o emulador aplica o patch no módulo carregado):

    python tools/recomp_patch.py kyty ps5/PPSA01949/render-720p-output-720p.json control-720p.json
    kyty_emulator --game <dump> --game-patch control-720p.json

## Estrutura e formatos

- `ps2/<SERIAL>_<name>.pnach`: texto pnach do PCSX2 (`patch=1,EE,<address>,extended,<value>`), uma seção `[Title]`
  por patch com `author=` e `description=`.
- `ps5/<TITLE ID>/<name>.json`: veja [FORMAT.md](../FORMAT.md).
- `psp/<DISC ID>/<name>.toml`: lista de patches do PSPRecomp, as tabelas `[[patches]]` que o `psp_recomp` lê ao
  traduzir o jogo (`address`, palavra `original`, palavra `replace`, `name`, condição `enabled_by` sobre uma
  configuração; veja `docs/PROFILE_GUIDE.md` do PSPRecomp). Os textos que o launcher mostra vêm das linhas de
  comentário `# title:`, `# description:`, `# author:`, `# version:` e `# tested:`. Uma palavra diferente do
  `original` esperado interrompe a tradução.
- Outros consoles ganham uma pasta no formato que o recompilador deles lê, quando tivermos um patch para eles.

Cada patch vale para a versão exata do jogo que ele nomeia. Um padrão que não é encontrado exatamente uma vez
indica outra versão: as ferramentas se recusam a escrever.

## Regras para contribuições

- Apenas trabalho seu, com o que ele faz, a versão do jogo e onde foi testado.
- Sem código de jogo, sem disassembly, sem dumps. Os padrões de busca devem ser constantes de dados (números como
  uma resolução ou uma flag de taxa de quadros), curtos, nunca instruções.
