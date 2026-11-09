# Configurações

As configurações ficam na **engrenagem ⚙**, à direita das abas (atalho **Ctrl + ,**). Tudo é gravado na hora, em `%APPDATA%\PJeCalcBackup\config.json`; não há botão "Salvar". A tela é dividida em cartões, um embaixo do outro.

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-tela.png" alt="Tela de configurações" width="760">

## Aparência

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-aparencia.png" alt="Cartão Aparência" width="760">

- **Tema**: **Seguir o Windows** (muda junto com o modo claro ou escuro do Windows), **Claro** ou **Escuro**.
- **Paleta de cores**: 33 cores, aplicadas na hora. Nas cores claras, como Branco, Amarelo e Limão, o texto dos botões fica escuro automaticamente, para continuar legível.

Exemplo com o tema **Escuro** e a paleta **Esmeralda**:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/tema-escuro.png" alt="Tema escuro com a paleta Esmeralda" width="760">

## Avisos ao terminar

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-avisos.png" alt="Cartão Avisos ao terminar" width="760">

| Opção | O que faz |
|---|---|
| **Sons** | Toca o som de sucesso ou de erro do próprio Windows |
| **Notificação do Windows** | Mostra, por exemplo, "Backup concluído: 12 cálculos" no canto da tela |
| **Abrir a pasta do backup ao terminar** | Abre a pasta no Explorador |
| **Reabrir o PJe-Calc no final** | Se ele estava aberto e foi fechado para o backup |

## Backups

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-backups.png" alt="Cartão Backups" width="760">

- **Pasta padrão dos backups**: onde cada backup cria a sua pasta. **Escolher…** troca.
- **Lembrete de backup**: ao abrir o programa, avisa quando o último backup passou de **7, 15 ou 30 dias**.
- **Limpeza de backups antigos**: "Manter só os últimos 5, 10, 20 ou 30 backups" ou "Apagar backups com mais de 3, 6 ou 12 meses".
  - Ao terminar um backup, o programa mostra quais backups sairiam e **pergunta antes** (veja [Limpar backups antigos](Histórico-e-busca#limpar-backups-antigos)).
  - Eles vão para a **Lixeira**. Em pendrive ou rede, onde não há Lixeira, o programa avisa que seriam apagados de vez.
  - O backup mais recente sem falhas **nunca** é apagado, e as cópias de segurança de restaurações, migrações e mudanças na numeração não entram na limpeza.

## Backup automático

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-backup-automatico.png" alt="Cartão Backup automático" width="760">

Dias, horário e limpeza automática. Explicado em detalhes em [[Backup automático]].

## Atualizações

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-atualizacoes.png" alt="Cartão Atualizações" width="760">

- **Verificar se há versão nova ao abrir**: só consulta a página do projeto no GitHub; nenhum dado seu é enviado.
- **Verificar agora**: faz a consulta na hora.
- **Instalar neste computador** (quando o programa roda da pasta de Downloads) ou **Desinstalar…** (quando já está instalado). Veja [[Instalação]].

## Atalhos do teclado

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-atalhos.png" alt="Cartão Atalhos do teclado" width="760">

| Tecla | Ação |
|---|---|
| Enter | Avançar / Concluir a etapa |
| Esc | Voltar uma etapa (ou limpar a busca) |
| Ctrl + F | Ir para o filtro ou para a busca da tela atual |
| Ctrl + 1 a 5 | Backup, Restaurar, Migrar, Histórico, Numeração |
| Ctrl + , | Configurações |
| F1 | Ajuda (a seção "Como usar" da página do projeto) |

## Sobre

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-sobre.png" alt="Cartão Sobre" width="760">

A história do projeto, o aviso de que ele é independente e não oficial, e a **Licença MIT**: o programa é software livre e pode ser usado, copiado, modificado e compartilhado, mantendo o aviso de autoria. **Ler a licença** abre o texto completo no GitHub. O link **Sobre** do rodapé leva direto a este cartão.

## Apoie este projeto

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/config-apoie.png" alt="Cartão Apoie este projeto" width="760">

A chave PIX, o QR Code e os botões **Copiar chave PIX** e **Copiar "Pix Copia e Cola"**. O link **Apoiar** do rodapé leva direto a este cartão. Veja [[Apoie o projeto]].
