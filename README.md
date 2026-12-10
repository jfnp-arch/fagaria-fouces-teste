# Fagaria Fouces: O Fogo Antigo

Jogo de ação lateral em 3D, feito em Godot 4.3, inspirado no romance *Fagaria Fouces*, de Joel Perpétuo.
Fagar avança pela Foz do Munda, atravessa a Floresta Nebulosa, a Margem Sul, o Desfiladeiro e a Frente Leste,
e chega ao acampamento de Sairuk, o Senhor dos Ossos.

## Controlos

| Ação | Teclado | Comando |
|---|---|---|
| Mover | A / D ou setas | Stick esquerdo |
| Saltar | Espaço, W ou seta para cima | A |
| Marreta leve | J | X |
| Marreta pesada | K | Y |
| Pausa / música | M | |
| Confirmar (menus) | ENTER ou Espaço | A |
| Sair | ESC | Start |

## Níveis

1. **Floresta Nebulosa**: perseguição ao urso, com o rugido ao aproximar-se e a cabana dos druidas.
2. **Margem Sul**: Khadir al-Rashid, o Vândalo, montado num camelo. Tem uma só barra de vida.
3. **Desfiladeiro do Norte**: desafio de fuga, sem combate com Julius Perversus.
4. **Frente Leste**: Malchior, o Senhor do Fogo, com poças de fogo que surgem à frente do Fagar.
5. **Acampamento de Sairuk**: estátuas do panteão lusitano atrás das fogueiras. Sairuk ben-Barca, o chefe final.

## Mecânicas

- **Inimigos cartagineses**: guerreiros com escudo e batedores com dardos e espada curva. Os trasgos e os vaurgos
  são aliados do Fagar e são extintos na guerra.
- **Escudo do guerreiro**: bloqueia golpes leves vindos da frente. A marreta pesada parte-o.
  Pelas costas, qualquer golpe apanha o guerreiro.
- **Ritmo de combate**: o inimigo prepara o golpe (fica avermelhado) antes de atacar. Lê o aviso e salta ou afasta-te.
- **Impacto**: golpes com a marreta pesada fazem uma pausa curta e tremor de câmara.
- **Mapa**: entre níveis, o mapa mostra o caminho percorrido.

## Abrir no Godot (editor)

1. Abre o Godot 4.3 e importa a pasta `FagariaFouces` (ficheiro `project.godot`).
2. Carrega em F5 para correr o jogo.

## Linux (PC)

Descarrega o pacote mais recente e corre o binário:

```bash
cd ~ && wget -O FagariaFouces_Linux.tar.xz https://raw.githubusercontent.com/jfnp-arch/fagaria-fouces-teste/main/FagariaFouces_Linux.tar.xz
tar -xJf FagariaFouces_Linux.tar.xz && ./FagariaFouces/FagariaFouces.x86_64
```

## Batocera (pendrive)

1. Exporta o jogo:

   ```bash
   GODOT=/caminho/para/godot ./build_batocera.sh
   ```

2. Vai a `build/roms/` e copia a pasta `roms` para a partição SHARE do Batocera.
   O resultado deve ficar assim:

   ```
   roms/ports/FagariaFouces/
     FagariaFouces.sh
     FagariaFouces.x86_64
     FagariaFouces.pck
   ```

3. No Batocera, em *Game Settings > Refresh gamelists* (ou reinicia), o jogo aparece na secção **Ports**.

Notas:
- Esta exportação é para PCs x86_64. Para Raspberry Pi (ARM) é preciso outro preset, com arquitetura arm64,
  e o desempenho pode ser limitado.
- As músicas são do próprio autor, criadas com o Suno, e estão em `assets/audio/`.

## Estrutura

```
project.godot          configuração do projeto
export_presets.cfg     presets de exportação (Linux PC e Batocera)
build_batocera.sh      exporta e prepara a pasta para o Batocera
batocera/FagariaFouces.sh   lançador do Batocera
scenes/main.tscn       cena principal (quase vazia; o main.gd constrói o mundo)
scripts/main.gd        fluxo do jogo, níveis, mundo, spawn, HUD
scripts/player.gd      Fagar: movimento, salto, marreta
scripts/enemy.gd       guerreiros e batedores cartagineses, trasgos e vaurgos, com IA
scripts/boss.gd        chefes de nível (Khadir, Malchior, Sairuk)
scripts/camera_rig.gd  câmara lateral com tremor
assets/                imagens, arte, sons e músicas
```

## Próximos passos sugeridos

- Testar o equilíbrio do combate e do chefe Sairuk, jogando o nível completo.
- Arte realista para o Khadir, o Malchior, o Julius e o cenário da Foz do Munda.
- Recortar o Endovélico, a Ataegina e a Nabia e colocá-los no acampamento de Sairuk.
- Sons de marreta, impacto e escudo.
