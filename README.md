# Mapa de NPCs (Tormenta20)

Módulo para Foundry VTT v13 (sistema Tormenta20). Cada jogador faz as próprias notas e locais e os liga aos NPCs que pode ver, num mapa mental parecido com o grafo do Obsidian.

## Instalação

Em **Add-on Modules → Install Module**, cole este manifesto:

```
https://github.com/fernandowrpg/t20-mapa-npcs/releases/latest/download/module.json
```

## Uso

- Abra o mapa pelo botão na barra de Tokens ou no topo da aba Atores.
- O jogador vê os NPCs em que tem permissão **Limitada** ou maior. Para revelar um NPC, dê essa permissão.
- Crie **notas** e **locais** e ligue-os aos NPCs. Arraste os nós, use a roda do mouse para zoom e dê clique duplo para abrir.
- O mestre escolhe nas configurações qual campo da ficha do NPC aparece no painel e pode ver o mapa de qualquer jogador.

## Lançar uma versão

```
git tag v1.0.1 && git push origin v1.0.1
```

O workflow ajusta a versão no `module.json` e publica `module.json` e `module.zip` na release.
