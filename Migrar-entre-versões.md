# Migrar entre versões

Serve para quando você instala uma **versão nova do PJe-Calc** e quer levar os cálculos da versão antiga para ela, por exemplo da 2.14 para a 2.16. Sem o programa, isso significa exportar e importar cálculo por cálculo pela tela.

> **Antes de migrar**, abra a versão nova pelo atalho oficial **pelo menos uma vez** e feche. Na primeira abertura o PJe-Calc cria o banco dele; sem isso, a versão aparece como *Sem cálculos*.

## Etapa 1: Versões

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/migrar-1-versoes.png" alt="Escolha da versão de origem e de destino" width="760">

- **Levar os cálculos de**: a versão antiga (origem).
- **Para**: a versão nova (destino).

A frase embaixo confirma a direção: "Os cálculos escolhidos do PJe-Calc 2.14.0 serão levados para o PJe-Calc 2.16.0". A origem **não é alterada**.

## Etapa 2: Cálculos

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/migrar-2-calculos.png" alt="Lista de cálculos da origem com os que já existem no destino" width="760">

A lista mostra os cálculos da versão de origem, lidos direto do banco. O programa compara cada um com os cálculos do destino:

- os que **já existem no destino** ganham a etiqueta **"Já existe no destino (nº 43)"** e vêm **desmarcados**, para não duplicar;
- os outros vêm marcados.

Na imagem, todos os cálculos da 2.14.0 já tinham sido levados para a 2.16.0, por isso aparecem desmarcados. Numa primeira migração, a lista vem toda marcada.

Também há o **filtro** por nome, número ou processo e os botões **Marcar todos / Desmarcar todos**.

Ao clicar em **Concluir ✓**, aparece o aviso para salvar e fechar o PJe-Calc:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/migrar-confirmar.png" alt="Aviso antes de migrar" width="520">

## Etapa 3: Migração

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/migrar-3-concluida.png" alt="Migração concluída" width="760">

A migração tem duas partes, e a tela mostra cada uma:

1. **Exportar** os cálculos escolhidos da origem, com o PJe-Calc antigo ligado em segundo plano.
2. **Importar** no destino: antes, o programa guarda uma **cópia do banco de destino**; depois liga o PJe-Calc novo em segundo plano e importa os arquivos um a um. Cada linha mostra o número que o cálculo ganhou no destino, por exemplo **"→ cálculo nº 43"**.

No final, o PJe-Calc é reaberto se estava aberto antes.

## Onde ficam os arquivos

Na pasta de backups, numa pasta própria:

```
2026-11-08_1227 (migração 2.14.0 para 2.16.0)\
├── relatorio.txt
├── backup.json
├── Exportados 2.14.0\     (os .PJC levados)
└── Banco 2.16.0 antes\    (o banco de destino antes da migração)
```

Para desfazer, use o botão **Restaurar banco** dessa migração no [[Histórico|Histórico e busca]]. O destino volta a ser como era antes.

## Dicas

- Os cálculos migrados ganham **números novos** na versão de destino.
- Dá para migrar aos poucos: o que já foi levado aparece como "Já existe no destino" nas próximas vezes.
- Faça um [[backup|Fazer backup]] das duas versões antes de uma migração grande. Não é obrigatório, mas é uma boa prática.
