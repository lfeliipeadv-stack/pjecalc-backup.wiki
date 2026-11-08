# PJe-Calc Backup

Programa gratuito para Windows que faz **backup, restauração e migração dos cálculos do PJe-Calc Cidadão**, em todas as versões instaladas no computador.

<p align="center"><img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/demonstracao.gif" alt="Demonstração do PJe-Calc Backup" width="720"></p>

> **Projeto independente e não oficial.** Não tem vínculo com nenhum TRT, com o CSJT ou com a equipe do PJe-Calc. Tudo roda só no seu computador.

> As imagens deste Wiki foram feitas com **dados fictícios**: nomes, empresas e processos inventados, em duas instalações de teste do PJe-Calc.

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
<td><a href="Migrar-entre-versões"><img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/migrar-3-concluida.png" alt="Migrar entre versões"></a><br><b><a href="Migrar-entre-versões">Migrar entre versões</a></b><br>Leva os cálculos de uma versão do PJe-Calc para outra, por exemplo da 2.14 para a 2.16.</td>
<td><a href="Histórico-e-busca"><img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/historico-busca.png" alt="Histórico e busca"></a><br><b><a href="Histórico-e-busca">Histórico e busca</a></b><br>Lista todos os backups e acha um cálculo dentro deles pelo nome ou pelo processo.</td>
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
| [Planilha (Excel)](Planilha-Excel) | Lista de todos os cálculos num arquivo `.xlsx` |
| [[Backup automático]] | Agendamento no Windows e avisos quando algo falha |
| [[Configurações]] | Temas, 33 cores, avisos, lembrete, limpeza e atalhos de teclado |
| [[Versão para o CMD]] | Menus no terminal e modo automático (parâmetros) |
| [[Perguntas frequentes]] | Problemas comuns e como resolver |
| [[Como funciona]] | O que o programa faz por dentro, em detalhes |
| [[Apoie o projeto]] | Como ajudar o projeto a continuar |

## Por que existe

O PJe-Calc guarda os cálculos num banco de dados **dentro da pasta de cada versão**. Ao instalar uma versão nova em outra pasta, os cálculos antigos **não vão junto**, e o PJe-Calc não tem backup automático. Exportar e importar cálculo por cálculo pela tela leva horas. O PJe-Calc Backup faz isso de forma automática e segura, e confere o resultado no final.

**[⬇ Baixar a versão mais recente](https://github.com/lfeliipeadv-stack/pjecalc-backup/releases/latest)**
