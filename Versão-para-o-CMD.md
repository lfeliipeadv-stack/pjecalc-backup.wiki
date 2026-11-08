# Versão para o CMD

<p align="center"><img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/demonstracao-cmd.gif" alt="Versão para o CMD" width="620"></p>

A versão para o CMD (`PJeCalcBackup-Console.exe`) tem as mesmas funções do programa com janela. Ela é instalada junto com ele (veja [[Instalação]]) e também vem no pacote `.zip`.

## Menus interativos

Dê dois cliques em **`backup-calculos.bat`**. Os menus são navegados com:

| Tecla | Ação |
|---|---|
| ↑ ↓ | Mover |
| Enter | Escolher / confirmar |
| Espaço | Marcar ou desmarcar (nas listas) |
| A | Marcar ou desmarcar todos |
| PgUp / PgDn | Rolar listas longas |
| Esc | Voltar |
| 0 a 9 | Ir direto à opção |

Menu principal: Fazer backup · Restaurar cálculos (.PJC) · Migrar entre versões · Restaurar o banco completo · Histórico · Buscar um cálculo nos backups · Planilha (Excel) · Limpar backups antigos · Configurações (incluindo backup automático, atualização e "Sobre e apoie").

## Arrastar e soltar

- Arraste **arquivos `.PJC`** (ou uma pasta de backup) sobre o `backup-calculos.bat` para **restaurá-los**.
- Arraste o **`.zip` de um backup do banco** para **restaurar o banco**.

## Modo automático (sem perguntas)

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

**Código de saída:** 0 quando deu tudo certo; 1 quando houve falhas.

## Exemplo: agendar por conta própria

```
schtasks /Create /TN "Meu backup do PJe-Calc" /SC WEEKLY /D FRI /ST 18:00 ^
  /TR "\"%LOCALAPPDATA%\Programs\PJe-Calc Backup\PJeCalcBackup-Console.exe\" --backup --rapido"
```

Na maioria dos casos é mais simples usar a tela de [[Backup automático]].
