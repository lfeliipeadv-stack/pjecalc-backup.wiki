# Planilha (Excel)

O programa gera uma planilha `.xlsx` com **todos os cálculos** das versões do PJe-Calc marcadas. Serve para ter uma lista para consulta, conferir o que existe em cada versão ou fazer um controle no escritório.

## Como gerar

1. Na aba **Backup**, etapa **Versões**, marque as versões que entram na lista.
2. Clique em **Planilha (Excel)…** e escolha onde salvar.

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/backup-1-versoes.png" alt="Botão Planilha (Excel) na etapa Versões" width="760">

A lista é lida direto do banco de dados, **sem abrir o PJe-Calc** e sem alterar nada. Ao terminar, o programa avisa quantos cálculos entraram:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/planilha-salva.png" alt="Planilha salva" width="520">

**Abrir a planilha** abre o arquivo no Excel, no LibreOffice ou no programa que estiver associado a `.xlsx`.

## O que tem na planilha

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/planilha-excel.png" alt="Planilha aberta no Excel" width="760">

Uma linha por cálculo, com as colunas:

| Coluna | Conteúdo |
|---|---|
| Versão | A versão do PJe-Calc onde o cálculo está |
| Nº | O número do cálculo naquela versão |
| Reclamante / Reclamado | As partes |
| Processo | Número do processo |
| Admissão / Demissão / Ajuizamento | Datas do contrato e da ação |
| Início do cálculo / Término do cálculo | O período calculado |
| Criado em | Quando o cálculo foi criado no PJe-Calc |

O cabeçalho fica fixo e já vem com **filtro** em todas as colunas, para ordenar ou procurar por nome, processo ou versão.

## Pela versão para o CMD

No menu principal do `backup-calculos.bat`, escolha **Planilha (Excel)**. Veja [[Versão para o CMD]].

> A planilha tem nomes e outros dados das partes. Guarde-a em local seguro e não a compartilhe sem necessidade.
