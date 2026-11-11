# Histórico de versões

O que mudou em cada versão do PJe-Calc Backup. Só a versão mais recente fica para download em [Releases](https://github.com/lfeliipeadv-stack/pjecalc-backup/releases/latest); o código de cada versão anterior continua em [Tags](https://github.com/lfeliipeadv-stack/pjecalc-backup/tags).

> Use sempre a versão mais recente. O programa avisa quando sai uma nova e atualiza com um clique (veja [Instalação → Atualizar](Instalação#atualizar)).

## 1.5.1 (10/11/2026)

- **Logo novo**: um cofre azul-marinho cuja maçaneta é o sinal de igual, em âmbar. Aparece no ícone do programa, no cabeçalho e no site. Num cabeçalho escuro, o cofre aparece na versão de fundo branco.
- Nada mudou no funcionamento.

## 1.5.0 (10/11/2026)

- **Aviso de versão nova do PJe-Calc**: ao abrir, o programa consulta a página de instalação do PJe-Calc no site do TRT da 8ª Região. Se houver versão mais nova que as instaladas, a faixa oferece **Baixar e instalar**: o instalador oficial vem do site do TRT8 e é conferido pelo código MD5 publicado lá. Veja [Instalação → Versão nova do PJe-Calc](Instalação#versão-nova-do-pje-calc).
- **Levar os cálculos para a versão nova**: quando a versão mais nova instalada ainda não tem cálculos, uma faixa abre a aba Migrar já preenchida. Não é mais preciso abrir o PJe-Calc novo uma vez antes de migrar: o programa faz sozinho o passo da primeira abertura.
- **Espaço em disco**: antes do backup, o programa confere se há espaço livre no destino (também em pendrive e rede) e avisa antes de começar. Vale também para a versão para o CMD e para o backup automático.
- **Relatar um problema**: novo link no rodapé. Monta as informações técnicas sem os nomes das partes, os números de processo e os CPFs, e abre o e-mail (pjecalcbkp@gmail.com) ou o GitHub com a mensagem pronta. Veja [Perguntas frequentes](Perguntas-frequentes#encontrei-um-problema-como-relato).
- **Sobre, licença e apoio** saíram das Configurações e viraram uma aba aberta pelo rodapé. O texto do Sobre foi reescrito.

## 1.4.0 (09/11/2026)

- **Aba Numeração** (Ctrl + 5): faz o PJe-Calc reservar 1 número por vez, para a numeração dos cálculos não pular, e muda o número dos cálculos, um por um ou todos em sequência. Guarda antes uma cópia do banco e permite desfazer. Veja [[Numeração dos cálculos]].
- Aviso no topo quando alguma versão ainda reserva 32 números, com o botão "Ver e corrigir".
- Versão para o CMD: opção **N** do menu corrige a reserva de números.
- Backup rápido mais seguro: antes de reaproveitar um arquivo do backup anterior, confere se ele é mesmo daquele cálculo.

## 1.3.2 (08/11/2026)

- Versão para o CMD: a mensagem "DevTools listening on ws://…" não aparece mais na janela durante a exportação.
- README e Wiki com guia passo a passo e fotos de cada tela.

## 1.3.1 (08/11/2026)

- **Backup rápido**: exporta só os cálculos novos ou alterados; os outros são copiados do backup anterior.
- Aviso quando o backup automático falha ou deixa de rodar, também ao entrar no Windows.
- Instalação com um clique (atalhos e "Aplicativos instalados") e desinstalação.
- Atalhos de teclado (Enter, Esc, Ctrl+F, Ctrl+1 a 4, Ctrl+vírgula, F1).
- Interruptores e caixas de seleção no estilo do Windows 11; bordas corretas em telas com escala de 125% e 150%.

## 1.3.0 (08/11/2026)

- **Backup automático** pelo Agendador de Tarefas do Windows.
- Busca de cálculos dentro de todos os backups, com restauração de um só.
- Planilha (Excel) dos cálculos de todas as versões.
- Limpeza de backups antigos e atualização com um clique.
- Cálculos agrupados por versão, ordenação, "últimos N dias" e lembrança dos desmarcados.
- 33 paletas de cores, engrenagem das Configurações e versão no rodapé.
- Sobre, licença MIT e "Apoie o projeto".
- Versão para o CMD: novos menus, arrastar `.PJC` sobre o `.bat` e modo automático.

## 1.2.0 (08/11/2026)

- Assistentes em etapas para backup, restauração e migração.
- Escolha dos cálculos lida direto do banco, sem abrir o PJe-Calc.
- **Migração entre versões**, aviso de duplicados e conferência do backup.
- Histórico, lembrete de backup, aviso de nova versão e restauração do banco.
- Temas claro, escuro e do Windows, cores, sons e notificações.
- Primeira versão para o CMD.

## 1.1.0 (08/11/2026)

- Primeira versão publicada: encontra as instalações do PJe-Calc, copia o banco e exporta todos os cálculos em `.PJC`.
- Restaura arquivos `.PJC` em qualquer versão, guardando antes uma cópia do banco.
- Fecha o PJe-Calc aberto com segurança e o reabre no final.
