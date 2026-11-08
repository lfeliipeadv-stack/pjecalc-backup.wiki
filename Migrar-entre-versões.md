# Migrar entre versões

<img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/tela-migrar.png" alt="Migrar entre versões" width="640">

Serve para quando você instala uma **versão nova do PJe-Calc** e quer levar os cálculos da versão antiga para ela, por exemplo da 2.14 para a 2.16.

## Passo a passo

1. **Versões**: escolha **de qual** versão levar os cálculos e **para qual**.
2. **Cálculos**: a lista da versão de origem, lida direto do banco. Os que **já existem no destino** aparecem como "Já existe no destino (nº X)" e vêm **desmarcados**, para não duplicar. Tem filtro e "Marcar/Desmarcar todos".
3. **Migração**: o programa:
   - exporta os cálculos escolhidos da origem, que **não é alterada**;
   - guarda uma **cópia do banco de destino**, para poder desfazer;
   - importa os cálculos no destino;
   - reabre o PJe-Calc no final, se ele estava aberto.

## Onde ficam os arquivos

Na pasta de backups, numa pasta própria:

```
2026-10-25_1800 (migração 2.14.0 para 2.16.0)\
├── Exportados 2.14.0\   (os .PJC levados)
└── Banco 2.16.0 antes\  (o banco de destino antes da migração)
```

## Dicas

- Abra a versão nova pelo atalho oficial **pelo menos uma vez** antes de migrar. Na primeira abertura, o PJe-Calc prepara o banco dele.
- Os cálculos migrados ganham **números novos** na versão de destino.
