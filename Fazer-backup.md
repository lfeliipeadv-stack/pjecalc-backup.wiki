# Fazer backup

O backup é feito em **4 etapas**, com os botões **Voltar**, **Avançar** e **Concluir**. Pelo teclado, **Enter** avança e **Esc** volta.

> Antes de começar, **salve e feche o que estiver editando no PJe-Calc**. Se ele estiver aberto, o programa o fecha com segurança e o reabre no final.

## 1. Versões

<img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/tela-versoes.png" alt="Escolha das versões" width="640">

O programa encontra sozinho as versões do PJe-Calc instaladas no computador e mostra:

- o **estado**: *Fechada*, *Aberta agora* ou *Sem cálculos*;
- quantos **cálculos** cada uma tem.

Marque as versões que entram no backup. Se alguma não aparecer, use **Adicionar pasta…** e indique a pasta dela, por exemplo `C:\pjecalc-windows64-2.16.0`.

O botão **Planilha (Excel)…** salva um `.xlsx` com todos os cálculos das versões marcadas: versão, número, reclamante, reclamado, processo e datas, com filtro e cabeçalho fixo.

## 2. Cálculos

<img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/tela-calculos.png" alt="Cálculos agrupados por versão" width="640">

A lista é lida **direto do banco de dados**, sem abrir o PJe-Calc.

- Cada versão aparece **recolhida**, com o resumo "12 cálculo(s) · todos marcados". **Mostrar cálculos ▾** abre a lista.
- A caixa da versão marca ou desmarca todos os cálculos dela.
- **Filtro** (Ctrl+F) por nome, número ou processo.
- **Ordenar** por número, por nome ou pelos mais recentes.
- **Marcar só os criados nos últimos 7 / 30 / 90 dias.**
- Os cálculos que você desmarca são lembrados e vêm desmarcados no próximo backup.

## 3. Destino

- **Pasta dos backups**: por padrão, `BKP PJC PJECALC` na Área de Trabalho.
- **O que incluir**:
  - **Cálculos em .PJC**: um arquivo por cálculo, para importar no PJe-Calc.
  - **Banco de dados completo**: a cópia inteira da versão, conferida depois de copiada.
- **Backup rápido** (ligado por padrão): veja abaixo.

## 4. Backup

Barra de progresso, registro de cada cálculo e, no final, a **conferência**: o programa abre cada `.PJC` gerado e confere com o banco, por exemplo "**12 de 12 conferidos**". No fim também aparecem um som e uma notificação do Windows, e o progresso é mostrado no ícone da barra de tarefas.

## Backup rápido

O programa tira uma "impressão digital" de cada cálculo a partir do banco do PJe-Calc. Ela usa o contador de versão que o PJe-Calc atualiza a cada gravação, no próprio cálculo e nas verbas, no histórico salarial, no FGTS e nas outras partes.

- O que **não mudou** desde o backup anterior é **copiado** de lá, o que é instantâneo.
- Só o que é **novo ou foi alterado** é exportado.
- Se não houver nada novo, o PJe-Calc **nem é aberto**.

Cada pasta de backup continua **completa**, e o banco inteiro continua sendo copiado sempre. Num teste com 9 cálculos, o segundo backup levou **9 segundos** em vez de 2 minutos e 19 segundos.

## Onde ficam os arquivos

Cada backup cria uma pasta nova com a data e a hora. Nada é apagado, a não ser que você ligue a limpeza em [[Configurações]].

```
BKP PJC PJECALC\
└── 2026-11-08_0930\
    ├── relatorio.txt      (resumo legível)
    ├── backup.json        (usado pelo Histórico e pelo backup rápido)
    ├── PJe-Calc 2.16.0\
    │   ├── banco-de-dados-pjecalc-2.16.0.zip
    │   └── CALCULO_1_FULANO DE TAL_DATA_..._HORA_....PJC  …
    └── PJe-Calc 2.14.0\  …
```

> Os `.PJC` e o banco têm dados pessoais das partes. Guarde os backups em local seguro.
