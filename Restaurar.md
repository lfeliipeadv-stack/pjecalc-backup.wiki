# Restaurar

<img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/tela-restaurar.png" alt="Restaurar" width="640">

Na aba **Restaurar**, escolha **o que** restaurar.

> Nos dois casos, **antes de mexer em qualquer coisa**, o programa guarda uma cópia do banco atual numa pasta `… (antes da restauração)`, dentro da pasta de backups. Assim dá para desfazer.

## Cálculos (.PJC)

1. **Arquivos**: escolha arquivos `.PJC` ou uma pasta de backup (as subpastas entram também). Os arquivos aparecem **agrupados pela versão de onde vieram**, e cada grupo pode ser aberto ou fechado.
2. **Destino**: escolha a versão do PJe-Calc que vai receber os cálculos. O programa lê os `.PJC`, compara com os cálculos que já existem no destino e marca **"Parece já existir (nº 35)"**. Esses vêm **desmarcados**, para não duplicar.
3. **Restauração**: os arquivos são importados um a um, como se fosse pela tela do PJe-Calc.

Cada arquivo importado vira um **cálculo novo**, com número novo: o PJe-Calc não preserva o número original.

### Como os duplicados são detectados

São comparados: reclamante, reclamado, nº do processo, datas de admissão, demissão e ajuizamento, e início e término do cálculo. Dois cálculos iguais em todos esses dados são tratados como o mesmo.

## Banco de dados completo (.zip)

Volta a versão **inteira** para como estava no backup, substituindo **todos** os cálculos atuais dela.

- Só é permitido na **mesma versão** do PJe-Calc do backup. Para levar cálculos de uma versão para outra, use [[Migrar entre versões]].
- O programa confere quantos cálculos o backup tem, antes e depois de restaurar.

## Atalhos

- No [[Histórico e busca]], cada backup tem os botões **Restaurar .PJC** e **Restaurar banco**.
- Na busca, o botão **Restaurar** de um resultado restaura **só aquele cálculo**.
- Na [[Versão para o CMD]], basta **arrastar** arquivos `.PJC` (ou uma pasta) sobre o `backup-calculos.bat`.
