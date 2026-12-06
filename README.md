# SUPER DDS WORLD

Jogo de treinamento de segurança (DDS) em pixel art, com seis fases, EPIs colecionáveis, cartões, áreas secretas, desafios de múltipla escolha e música chiptune original.

**Jogue online:** https://diegocorramos-collab.github.io/SUPER-DDS-WORLD/

## Controles

### Desktop

- `A` / `D` ou setas: andar
- `W`, `↑` ou espaço: pular
- `E`: inspecionar / interagir
- `ESC`: pausar

### Celular / tablet

- Botões na tela: **←**, **→**, **AÇÃO** e **PULAR**
- Em paisagem, **← / →** ficam lado a lado no canto inferior esquerdo e menores, para não cobrir o personagem.
- Botão **II** no canto superior direito: pausar
- O jogo foi desenhado para **tela horizontal**. Em retrato, aparece o aviso para girar o aparelho; há também a opção **JOGAR EM RETRATO**.
- Em navegadores compatíveis, **JOGAR EM TELA CHEIA** também tenta travar a orientação em paisagem.

## Estrutura

- `index.html` — **versão final autossuficiente**, com imagens, EPIs, sprite, mapa e fonte embutidos. É a versão publicada no GitHub Pages.
- `source.html` — código-fonte de desenvolvimento, com imagens em arquivos separados.
- `assets/` — mapas, cenários, sprite do jogador e ícones de EPI usados pelo `source.html`.
- `dist/` — saída do build local (mesmo conteúdo do `index.html` final).
- `pacote-sharepoint/` — pacote de entrega do SharePoint, mantido separadamente e **fora deste repositório**.

## Progresso e ranking

O progresso de campanha (fases liberadas, cartões, segredos, conquistas e EPIs) é **por jogador**. O ranking local e as estatísticas gerais são do dispositivo.

O ranking é **local**, salvo no navegador do jogador (`localStorage`). Não há integração com API, servidor ou ranking global.

## Publicação no GitHub Pages

1. Envie `index.html`, `source.html`, `assets/` e este `README.md` para a branch `main`.
2. Em **Settings > Pages**, selecione **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Abra a URL publicada. O jogo funciona como site estático, sem build no servidor.

## Desenvolvimento

Edite `source.html`. Para gerar novamente o arquivo final:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools/build.ps1
```

O script lê `source.html`, embute os assets e grava `dist/SUPER-DDS-WORLD.html`. Copie o resultado para `index.html` ao publicar.

A versão de arquivo único para SharePoint (`dist/SUPER-DDS-WORLD.html`) também é gerada por esse build. A pasta `pacote-sharepoint/` não faz parte deste repositório.
