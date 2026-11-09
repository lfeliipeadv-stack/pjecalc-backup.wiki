# Numeração dos cálculos

A aba **Numeração** (atalho **Ctrl + 5**) cuida da numeração dos cálculos do PJe-Calc:

- faz o PJe-Calc **reservar 1 número por vez**, para a numeração não pular mais;
- **muda o número dos cálculos**, um por um ou todos em sequência (1, 2, 3…).

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/numeracao-inicio.png" alt="Aba Numeração com a numeração 1, 33, 34, 35…" width="760">

> ⚠️ **Esta aba muda o banco de dados do PJe-Calc**, o que não é uma função oficial do PJe-Calc. Antes de cada mudança, o programa guarda uma cópia do banco na pasta de backups e faz tudo numa cópia; o banco só é trocado se a conferência passar. Dá para [desfazer](#desfazer).

## Por que a numeração pula

O PJe-Calc guarda os cálculos num banco de dados que **reserva os números de 32 em 32**. Quando o PJe-Calc fecha de forma anormal (queda de energia, computador desligado com ele aberto, processo encerrado à força), os números reservados e ainda não usados se perdem. Na abertura seguinte ele reserva um bloco novo, e a numeração pula: 1, 2, **33**, 34…

Nada dos cálculos se perde, só os números. Mesmo assim, uma lista 1, 33, 65, 97 confunde.

## O aviso no topo da janela

Quando o programa encontra uma versão do PJe-Calc que ainda reserva 32 números, ele mostra uma faixa no topo da janela, em qualquer aba:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/aviso-numeracao.png" alt="Faixa avisando que a numeração pode pular" width="760">

- **Ver e corrigir** abre a aba Numeração já na versão certa.
- **✕** deixa de avisar sobre aquela versão (a aba Numeração continua mostrando a situação dela).

A conferência é feita ao abrir o programa e depois de cada backup, restauração ou migração. Por isso, depois de [migrar](Migrar-entre-versões) para uma versão nova, que sempre vem com a reserva de 32, a faixa aparece para ela.

## A tela

No alto, escolha a **versão do PJe-Calc**. A pílula ao lado diz se ela está **aberta** ou **fechada**. Se estiver aberta na hora de aplicar uma mudança, o programa a fecha com segurança (como o **Sair** do ícone perto do relógio) e a reabre no fim, se a opção "Reabrir o PJe-Calc no final" estiver ligada nas [[Configurações]].

**Atualizar** (ou **F5**) lê o banco de novo. O aviso laranja sobre o banco pode ser recolhido em **Entendi**; ele continua aparecendo na confirmação de cada mudança.

## Reservar 1 número por vez

O cartão de cima mostra quantos números o PJe-Calc reserva de cada vez. Com 32, aparece o botão **Reservar 1 número por vez**:

- os números dos cálculos que já existem **não mudam**;
- o próximo cálculo criado recebe o **maior número existente + 1** (no exemplo, o 162 em vez do 193);
- depois disso, um fechamento anormal não faz mais a numeração pular.

Com a reserva já certa, o cartão vira uma linha só ("Reserva de 1 número por vez · próximo cálculo: nº 10"), para sobrar espaço para a lista.

Cada versão do PJe-Calc tem o próprio banco. Ao instalar uma versão nova, ela vem com a reserva de 32: corrija nela também.

## Mudar o número dos cálculos

1. Na lista, digite o novo número na coluna **Novo nº**, ou clique em **Colocar em sequência**: os cálculos que aparecem no PJe-Calc ficam 1, 2, 3…, e os excluídos (que só existem no banco e continuam ocupando um número) vêm depois. Ao lado do botão, escolha a ordem:

   | Ordem | Como fica |
   |---|---|
   | pelo número atual | Mantém a ordem de hoje, só fecha os buracos |
   | pela data de criação | Do cálculo mais antigo para o mais novo |
   | pelo reclamante | Em ordem alfabética do reclamante (e do reclamado) |
   | pelo processo | Pelo ano e pelo número do processo; os do mesmo processo ficam juntos |

   O programa lembra a ordem escolhida.

   <img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/numeracao-sequencia.png" alt="Novos números preenchidos em sequência" width="760">

   As linhas que vão mudar ficam destacadas. Número repetido, vazio ou com letras fica em vermelho, e o botão de aplicar não libera. **Desfazer edição** volta os campos para os números atuais.

   Para digitar à mão:
   - ao entrar num campo, o número já fica selecionado: é só digitar por cima;
   - **Enter** ou **↓** passam para o cálculo de baixo, **↑** volta para o de cima;
   - o **filtro** (**Ctrl + F**) mostra só os cálculos com aquele nome, número ou processo, e **Esc** limpa o filtro. "Colocar em sequência" e "Aplicar" valem para todos, mesmo os escondidos pelo filtro.

2. Deixe marcado **Também passar a reservar 1 número por vez** (aparece enquanto a reserva for de 32) e clique em **Aplicar mudanças…**, no pé da lista. Antes de qualquer coisa, o programa mostra o que vai mudar:

   <img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/numeracao-confirmar.png" alt="Confirmação com a lista de mudanças" width="460">

3. O andamento aparece passo a passo. Enquanto isso, as outras abas ficam travadas. No fim, **Abrir a cópia de segurança** mostra a pasta com o banco de antes, e **Fazer backup agora** leva para a aba Backup ([[Fazer backup]]): os backups anteriores guardam os `.PJC` com os números antigos, e um backup novo já sai com os números novos.

   <img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/numeracao-pronto.png" alt="Mudança concluída e conferida" width="760">

4. **Concluir** volta para a lista, já com os números novos:

   <img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/numeracao-depois.png" alt="Cálculos de 1 a 9, sem números pulados" width="760">

Trocas entre dois cálculos (por exemplo 5 ↔ 7) funcionam. Depois da mudança, o próximo cálculo criado recebe o maior número + 1.

## O que o programa faz para não perder nada

1. **Cópia de segurança:** o banco atual vai para a pasta de backups, numa pasta `AAAA-MM-DD_HHMM (antes de mudar a numeração)`, e a cópia é conferida byte a byte.
2. **Tudo numa cópia:** o número muda na tabela de cálculos e em todas as tabelas ligadas a ela (verbas, histórico salarial, FGTS, INSS, IR, honorários, custas, atualizações, cálculos recentes…). A lista dessas tabelas é lida do próprio banco, não fica fixa no programa.
3. **Conferência:** cada cálculo tem de continuar com os mesmos registros em cada tabela, nenhum registro pode ficar apontando para um cálculo que não existe, e o contador tem de estar certo. Se algo não bater, o banco original **nem é tocado**.
4. **Troca do banco:** só então a cópia substitui o banco do PJe-Calc, que é lido de novo para conferir.

Os comandos usados ficam registrados em `comandos-executados.sql`, junto com um `relatorio.txt`, na pasta da cópia de segurança.

### Por que só algumas versões

O PJe-Calc guarda um **código de validação** de cada cálculo liquidado e o confere ao exportar o `.PJC`. Se esse código usasse o número do cálculo, mudar o número faria o cálculo parecer alterado. Isso foi conferido no código do PJe-Calc **2.13.0, 2.14.0 e 2.16.0**, e testado na prática: os `.PJC` exportados antes e depois da mudança saem com a validação correta.

Numa versão que ainda não foi conferida, a mudança de número fica bloqueada (com um aviso explicando o motivo). A reserva de 1 número por vez continua disponível, porque não mexe nos números dos cálculos.

## Desfazer

A faixa **Última mudança**, logo abaixo da versão, tem o botão **Desfazer esta mudança…**. Ele coloca de volta o banco exatamente como estava antes:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/numeracao-desfazer.png" alt="Confirmação para desfazer a mudança" width="460">

- Se o PJe-Calc foi usado depois da mudança, o programa avisa: desfazer volta o banco **inteiro**, e cálculos criados ou alterados depois deixam de aparecer.
- Antes de desfazer, o banco atual também é guardado na pasta de backups, então dá para voltar atrás.

A mudança também aparece na aba [[Histórico|Histórico e busca]], como **Mudança na numeração**. O botão **Restaurar banco** desse item é outro jeito de desfazer:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/historico-numeracao.png" alt="Mudança na numeração no Histórico" width="760">

## O que muda nos backups

- O nome de cada `.PJC` exportado leva o número (`…_CALCULO_33_…`). Depois da mudança, os backups seguintes saem com o número novo. Os backups antigos continuam com o número antigo.
- **Restaurar um `.PJC` antigo** funciona normalmente. O aviso de cálculo que "parece já existir" compara reclamante, reclamado, processo e datas, não o número.
- O **backup rápido** confere se o arquivo do backup anterior é mesmo do cálculo antes de reaproveitá-lo, então não confunde cálculos que trocaram de número.
- **Restaurar um backup do banco** feito antes da mudança traz de volta a numeração antiga e a reserva de 32.
- A limpeza de backups antigos não apaga as cópias de segurança feitas por esta aba.

## Perguntas

**O número do cálculo aparece no processo?**
É um número interno do PJe-Calc. Ele aparece no nome do arquivo `.PJC` exportado. Se um `.PJC` já foi juntado ao processo, aquele arquivo continua com o número antigo.

**Preciso fechar o PJe-Calc antes?**
Não. Se ele estiver aberto, o programa o fecha com segurança e o reabre no fim.

## Pela versão para o CMD

No menu da [[Versão para o CMD]], a opção **N** mostra a reserva de cada versão e corrige a que ainda reserva 32 números, com a mesma cópia de segurança e as mesmas conferências:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/cmd-numeracao.png" alt="Reserva de números corrigida pela versão para o CMD" width="760">

Mudar o número de cada cálculo só dá para fazer pela janela do programa.
