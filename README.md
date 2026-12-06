# SUPER DDS WORLD

Jogo de treinamento de segurança (DDS) em pixel art, com seis fases, EPIs colecionáveis, cartões, áreas secretas e desafios de múltipla escolha.

**Jogue online:** https://diegocorramos-collab.github.io/SUPER-DDS-WORLD/

## Controles

### Desktop

- `A` / `D` ou setas: andar
- `W`, `↑` ou espaço: pular
- `E`: inspecionar / interagir
- `ESC`: pausar

### Celular / tablet

- Botões na tela: **←**, **→**, **AÇÃO** e **PULAR**
- Botão **II** no canto superior direito: pausar
- O jogo foi desenhado para **tela horizontal**. Em retrato, aparece o aviso para girar o aparelho; há também a opção **JOGAR EM RETRATO**.
- Em navegadores compatíveis, **JOGAR EM TELA CHEIA** também tenta travar a orientação em paisagem.

## Estrutura

- `index.html` — versão web do jogo, com imagens em arquivos separados.
- `assets/` — mapas, cenários, sprite do jogador, ícones de EPI e efeitos.
- `dist/` — versão final em arquivo único (imagens e fonte embutidas), gerada localmente para SharePoint.
- `pacote-sharepoint/` — pacote de entrega do SharePoint, mantido separadamente e **fora deste repositório**.

## Progresso e ranking

O progresso de campanha (fases liberadas, cartões, segredos, conquistas e EPIs) é **por jogador**. O ranking local e as estatísticas gerais são do dispositivo.

O ranking é **local**, salvo no navegador do jogador (`localStorage`). Não há integração com API, servidor ou ranking global.

## Publicação no GitHub Pages

1. Envie `index.html`, `assets/` e este `README.md` para a branch `main`.
2. Em **Settings > Pages**, selecione **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Abra a URL publicada. O jogo funciona como site estático, sem build.

## Desenvolvimento

Não há etapa de build para a versão web: basta abrir `index.html` no navegador ou servir a pasta como site estático.

A versão de arquivo único para SharePoint (`dist/SUPER-DDS-WORLD.html`) é gerada separadamente no projeto local, fora deste repositório. A pasta `pacote-sharepoint/` também não faz parte deste repositório.
