# Versão para o CMD

<p align="center"><img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/demonstracao-cmd.gif" alt="Versão para o CMD em funcionamento" width="620"></p>

A versão para o CMD (`PJeCalcBackup-Console.exe`) tem as mesmas funções do programa com janela, em menus no terminal. Ela é instalada junto com o programa (veja [[Instalação]]) e também vem no pacote `.zip`. É ela que o [[Backup automático]] usa por trás.

## Menus interativos

Dê dois cliques em **`backup-calculos.bat`**. Aparece o menu principal:

<img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/cmd-menu.png" alt="Menu principal da versão para o CMD" width="560">

| Nº | Opção | Equivale a |
|---|---|---|
| 1 | Fazer backup | [[Fazer backup]] |
| 2 | Restaurar cálculos (.PJC) | [[Restaurar]] |
| 3 | Migrar cálculos entre versões | [[Migrar entre versões]] |
| 4 | Restaurar o banco completo (.zip) | [Restaurar o banco](Restaurar#restaurar-o-banco-de-dados-completo) |
| 5 | Histórico de backups | [Histórico](Histórico-e-busca) |
| 6 | Buscar um cálculo nos backups | [Busca](Histórico-e-busca#buscar-um-cálculo-dentro-dos-backups) |
| 7 | Planilha dos cálculos (Excel) | [Planilha (Excel)](Planilha-Excel) |
| 8 | Limpar backups antigos | [Limpeza](Histórico-e-busca#limpar-backups-antigos) |
| 9 | Configurações | Backup automático, atualização, pasta dos backups e "Sobre e apoie" |
| N | Numeração | Faz o PJe-Calc reservar 1 número por vez, para a numeração não pular. Veja [Numeração dos cálculos](Numeração-dos-cálculos) |
| 0 | Sair | |

As listas funcionam como na tela, com caixas para marcar. Exemplo da etapa de versões do backup:

<img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/cmd-versoes.png" alt="Escolha das versões no CMD" width="560">

### Teclas

| Tecla | Ação |
|---|---|
| ↑ ↓ | Mover |
| Enter | Escolher / confirmar |
| Espaço | Marcar ou desmarcar (nas listas) |
| A | Marcar ou desmarcar todos |
| PgUp / PgDn | Rolar listas longas |
| Esc | Voltar |
| 0 a 9, N | Ir direto à opção |

## Arrastar e soltar

- Arraste **arquivos `.PJC`** (ou uma pasta de backup) sobre o `backup-calculos.bat` para **restaurá-los**.
- Arraste o **`.zip` de um backup do banco** para **restaurar o banco**.

## Modo automático (sem perguntas)

Com parâmetros, a versão para o CMD roda do começo ao fim sem perguntar nada. Antes de começar, ela também confere se há espaço livre no destino. Exemplo de um backup rápido:

```
PJeCalcBackup-Console.exe --backup --rapido
```

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/cmd-backup-automatico.png" alt="Backup automático no CMD" width="760">

Todos os parâmetros:

```
PJeCalcBackup-Console.exe --backup [--destino "pasta"] [--versoes 2.16.0,2.14.0]
                          [--pasta "C:\pjecalc-..."] [--sem-pjc] [--sem-banco] [--nao-reabrir]
                          [--agendado] [--limpar] [--rapido | --completo]
PJeCalcBackup-Console.exe --atualizar
PJeCalcBackup-Console.exe --ajuda
```

| Parâmetro | O que faz |
|---|---|
| `--destino "pasta"` | Pasta dos backups (padrão: a das configurações) |
| `--versoes 2.16.0,2.14.0` | Só estas versões (padrão: todas) |
| `--pasta "C:\…"` | Usa esta instalação, sem procurar no computador (pode repetir) |
| `--sem-pjc` / `--sem-banco` | Não exporta os `.PJC` / não copia o banco |
| `--nao-reabrir` | Não reabre o PJe-Calc no final |
| `--agendado` | Modo do [[Backup automático]]: respeita as versões desmarcadas, avisa e espera se o PJe-Calc estiver aberto, e mostra notificação no final |
| `--limpar` | Depois do backup, aplica a limpeza de backups antigos sem perguntar |
| `--rapido` / `--completo` | Força o backup rápido ou a exportação de todos |
| `--atualizar` | Baixa e instala a versão nova, conferindo o SHA-256 |

**Código de saída:** 0 quando deu tudo certo; 1 quando houve falhas. Útil em scripts.

## Exemplo: agendar por conta própria

```
schtasks /Create /TN "Meu backup do PJe-Calc" /SC WEEKLY /D FRI /ST 18:00 ^
  /TR "\"%LOCALAPPDATA%\Programs\PJe-Calc Backup\PJeCalcBackup-Console.exe\" --backup --rapido"
```

Na maioria dos casos é mais simples usar a tela de [[Backup automático]].

## Sobre e apoie

Em **9 Configurações → Sobre e apoie este projeto**, a versão para o CMD mostra a história do projeto, a licença e a chave PIX:

<img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/cmd-apoie.png" alt="Sobre e apoie na versão para o CMD" width="560">
