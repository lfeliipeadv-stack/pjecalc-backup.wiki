# Backup automático

Em **⚙ → Backup automático**, escolha:

- **Todos os dias** ou **Em dias da semana** (marque os dias);
- o **horário**, por exemplo 18:00;
- se quer **aplicar a limpeza de backups antigos** logo depois.

Clique em **Ligar / salvar**. Para parar, clique em **Desligar**.

## Como funciona

- O programa cria a tarefa **"PJe-Calc Backup automático"** no **Agendador de Tarefas do Windows**.
- O backup roda **com você conectado** ao Windows.
- Se o computador estiver **desligado na hora marcada**, o backup roda **assim que ele for ligado**.
- Ele usa a pasta de backups e as versões marcadas na aba Backup, e o [backup rápido](Fazer-backup#backup-rápido), se estiver ligado.
- Se o **PJe-Calc estiver aberto**, aparece uma janela avisando que ele será fechado com segurança em **2 minutos**. Nela dá para:
  - **Enter**: fazer agora;
  - **A**: adiar 30 minutos;
  - **Esc**: pular o backup de hoje.
- No final aparecem uma **notificação do Windows** e um som.

> **Instale o programa** (veja [[Instalação]]) antes de ligar o backup automático. A tarefa aponta para a pasta de onde o programa estava rodando.

## Avisos quando algo dá errado

- Se um backup automático **falhar** ou for **pulado**, o programa mostra uma faixa vermelha ao abrir, com o botão **Ver relatório**.
- Se o backup automático **deixar de rodar** por mais tempo que o normal (computador desligado por vários dias, por exemplo), o programa avisa: "O último backup foi em dd/mm (há N dias)". Backups feitos manualmente também contam.
- Uma segunda tarefa, **"PJe-Calc Backup automático (verificação)"**, roda 3 minutos depois de você entrar no Windows, sem abrir janela. Ela mostra uma **notificação** só se houver algum desses problemas.

## Pela linha de comando

A tarefa executa:

```
PJeCalcBackup-Console.exe --backup --agendado [--limpar]
```

Veja todos os parâmetros em [[Versão para o CMD]].
