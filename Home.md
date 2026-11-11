# PJe-Calc Backup

Programa gratuito para Windows que faz **backup, restauração e migração dos cálculos do PJe-Calc Cidadão**, em todas as versões instaladas no computador, e ainda **arruma a numeração** dos cálculos.

<p align="center"><img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/demonstracao.gif" alt="Demonstração do PJe-Calc Backup" width="720"></p>

> O **PJe-Calc** é desenvolvido pelo **TRT da 8ª Região** e adotado pelo CSJT em toda a Justiça do Trabalho. Este é um projeto **independente e não oficial**: não tem vínculo com o TRT da 8ª Região, com o CSJT ou com a equipe do PJe-Calc. Tudo roda só no seu computador.

> As imagens deste Wiki foram feitas na versão **1.5.1** com **dados fictícios**: nomes, empresas e processos inventados, em duas instalações de teste do PJe-Calc.

**Novidades da 1.5:** aviso quando o TRT da 8ª Região publica uma versão nova do PJe-Calc, com download conferido; migração para a versão nova sem precisar abri-la antes; conferência de espaço em disco; **Relatar um problema** no rodapé; e o logo novo, o cofre. Veja o [[Histórico de versões]].

## Por onde começar

1. **[[Instalação]]**: baixar, abrir e, se quiser, instalar com um clique.
2. **[[Primeiros passos]]**: o que é cada parte da tela.
3. **[[Fazer backup]]**: o primeiro backup, passo a passo.
4. **[[Backup automático]]**: deixar o backup rodando sozinho, nos dias e no horário escolhidos.

## O que dá para fazer

<table>
<tr>
<td width="50%"><a href="Fazer-backup"><img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/backup-2-calculos.png" alt="Fazer backup"></a><br><b><a href="Fazer-backup">Fazer backup</a></b><br>Exporta cada cálculo em <code>.PJC</code> e copia o banco inteiro, com conferência no final.</td>
<td width="50%"><a href="Restaurar"><img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/restaurar-3-destino.png" alt="Restaurar"></a><br><b><a href="Restaurar">Restaurar</a></b><br>Traz de volta cálculos ou o banco completo, sem duplicar o que já existe.</td>
</tr>
<tr>
<td><a href="Migrar-entre-versões"><img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/migrar-3-concluida.png" alt="Migrar entre versões"></a><br><b><a href="Migrar-entre-versões">Migrar entre versões</a></b><br>Leva os cálculos de uma versão do PJe-Calc para outra, sem duplicar os que já existem lá.</td>
<td><a href="Histórico-e-busca"><img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/historico-busca.png" alt="Histórico e busca"></a><br><b><a href="Histórico-e-busca">Histórico e busca</a></b><br>Lista todos os backups e acha um cálculo dentro deles pelo nome ou pelo processo.</td>
</tr>
<tr>
<td><a href="Numeração-dos-cálculos"><img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/numeracao-sequencia.png" alt="Numeração dos cálculos"></a><br><b><a href="Numeração-dos-cálculos">Numeração dos cálculos</a></b><br>Para a numeração não pular mais e coloca os cálculos em sequência (1, 2, 3…), com opção de desfazer.</td>
<td><a href="Versão-para-o-CMD"><img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/cmd-backup-automatico.png" alt="Versão para o CMD"></a><br><b><a href="Versão-para-o-CMD">Versão para o CMD</a></b><br>As mesmas funções em menus no terminal, e um modo automático para o backup agendado.</td>
</tr>
</table>

## Guia completo

| Página | O que tem |
|---|---|
| [[Instalação]] | Download, aviso do Windows, instalar, atualizar e desinstalar |
| [[Primeiros passos]] | A tela principal parte por parte e os avisos que aparecem ao abrir |
| [[Fazer backup]] | As 4 etapas, backup rápido, conferência e onde ficam os arquivos |
| [[Restaurar]] | Restaurar cálculos (.PJC) ou o banco completo, sem duplicar |
| [[Migrar entre versões]] | Levar os cálculos de uma versão do PJe-Calc para outra |
| [[Histórico e busca]] | Lista de backups, busca de um cálculo e limpeza dos antigos |
| [Numeração dos cálculos](Numeração-dos-cálculos) | Aba Numeração: reserva de números e mudança do número dos cálculos |
| [Planilha (Excel)](Planilha-Excel) | Lista de todos os cálculos num arquivo `.xlsx` |
| [[Backup automático]] | Agendamento no Windows e avisos quando algo falha |
| [[Configurações]] | Temas, 33 cores, avisos, lembrete, limpeza e atalhos de teclado |
| [[Versão para o CMD]] | Menus no terminal e modo automático (parâmetros) |
| [[Perguntas frequentes]] | Problemas comuns e como resolver |
| [[Como funciona]] | O que o programa faz por dentro, em detalhes |
| [[Histórico de versões]] | O que mudou em cada versão do programa |
| [[Apoie o projeto]] | Como ajudar o projeto a continuar |

## Por que existe

O PJe-Calc guarda os cálculos num banco de dados **dentro da pasta de cada versão**. Ao instalar uma versão nova em outra pasta, os cálculos antigos **não vão junto**, e o PJe-Calc não tem backup automático. Exportar e importar cálculo por cálculo pela tela leva horas. O PJe-Calc Backup faz isso de forma automática e segura, e confere o resultado no final.

**[⬇ Baixar a versão mais recente](https://github.com/lfeliipeadv-stack/pjecalc-backup/releases/latest)**
