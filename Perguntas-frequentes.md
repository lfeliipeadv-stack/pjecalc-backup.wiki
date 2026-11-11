# Perguntas frequentes

**Instalação e início**
- [O Windows mostrou "O Windows protegeu o computador". É seguro?](#o-windows-mostrou-o-windows-protegeu-o-computador-é-seguro)
- [O programa não encontrou a minha versão do PJe-Calc](#o-programa-não-encontrou-a-minha-versão-do-pje-calc)
- [Uma versão aparece como "Sem cálculos"](#uma-versão-aparece-como-sem-cálculos)
- [Apareceu "É preciso ter o Microsoft Edge ou o Google Chrome"](#apareceu-é-preciso-ter-o-microsoft-edge-ou-o-google-chrome)

**Backup**
- [Preciso fechar o PJe-Calc antes do backup?](#preciso-fechar-o-pje-calc-antes-do-backup)
- [Como sei que o backup deu certo?](#como-sei-que-o-backup-deu-certo)
- [O backup rápido pode deixar passar uma alteração?](#o-backup-rápido-pode-deixar-passar-uma-alteração)
- [Onde ficam os backups?](#onde-ficam-os-backups)
- [Posso guardar os backups no OneDrive, no Google Drive ou num pendrive?](#posso-guardar-os-backups-no-onedrive-no-google-drive-ou-num-pendrive)
- [Como sei se o backup automático está rodando?](#como-sei-se-o-backup-automático-está-rodando)

**Restaurar e migrar**
- [Restaurei e o cálculo ficou com outro número](#restaurei-e-o-cálculo-ficou-com-outro-número)
- [Como evito cálculos duplicados?](#como-evito-cálculos-duplicados)
- [Posso desfazer uma restauração ou uma migração?](#posso-desfazer-uma-restauração-ou-uma-migração)
- [Na migração, todos os cálculos vieram desmarcados](#na-migração-todos-os-cálculos-vieram-desmarcados)

**Numeração dos cálculos**
- [A numeração dos cálculos pulou (1, 2, 33…)](#a-numeração-dos-cálculos-pulou-1-2-33)
- [Dá para mudar o número de um cálculo?](#dá-para-mudar-o-número-de-um-cálculo)

**Privacidade e suporte**
- [Meus dados vão para a internet?](#meus-dados-vão-para-a-internet)
- [Os backups têm dados sensíveis?](#os-backups-têm-dados-sensíveis)
- [Encontrei um problema. Como relato?](#encontrei-um-problema-como-relato)
- [O que o programa ainda não faz ou não garante?](#o-que-o-programa-ainda-não-faz-ou-não-garante)

---

### O Windows mostrou "O Windows protegeu o computador". É seguro?

O aviso aparece porque o programa não tem assinatura digital, que é paga. Clique em **Mais informações → Executar assim mesmo**. O código é aberto e os arquivos são compilados pelo próprio GitHub; o SHA-256 de cada um aparece na página da versão.

### O programa não encontrou a minha versão do PJe-Calc

Na etapa **Versões** do backup, clique em **Adicionar pasta…** e indique a pasta da instalação, a que tem o `iniciarPjeCalc.bat`, por exemplo `C:\pjecalc-windows64-2.16.0`. Depois de instalar uma versão nova, **Procurar de novo** também resolve.

### Uma versão aparece como "Sem cálculos"

Ela ainda não tem banco de dados. Se você acabou de instalar essa versão pelo instalador do TRT8, o programa prepara a primeira abertura sozinho na hora da migração (veja [[Migrar entre versões]]). Se mesmo assim ela continuar "Sem cálculos", abra essa versão **uma vez pelo atalho oficial** do PJe-Calc e feche; na primeira abertura, ele cria o banco.

### Apareceu "É preciso ter o Microsoft Edge ou o Google Chrome"

A exportação e a importação de `.PJC` usam o Edge ou o Chrome de forma invisível. Instale um deles. Sem eles, ainda dá para copiar o **banco de dados completo**.

### Preciso fechar o PJe-Calc antes do backup?

Salve o que estiver editando. Se o PJe-Calc estiver aberto, o programa o **fecha com segurança**, como o "Sair" do ícone perto do relógio, e o **reabre no final**. Ele nunca encerra à força. Durante a operação, não abra o PJe-Calc pelo atalho.

### Como sei que o backup deu certo?

No fim de cada backup aparece a **conferência**: o programa abre cada `.PJC` gerado e compara com a lista tirada do banco, por exemplo **"21 de 21 conferidos"**. A cópia do banco também é aberta para provar que está íntegra.

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/backup-4-concluido.png" alt="Conferência no final do backup" width="640">

Depois, no [[Histórico|Histórico e busca]], a bolinha ao lado de cada backup fica verde quando não houve falhas e amarela quando houve. Cada pasta de backup também tem um `relatorio.txt` com tudo o que foi feito.

### O backup rápido pode deixar passar uma alteração?

Ele compara o contador de versão que o próprio PJe-Calc atualiza a cada gravação, no cálculo e em todas as partes ligadas a ele, e confere se o arquivo do backup anterior é mesmo daquele cálculo antes de reaproveitá-lo. Se quiser exportar tudo de novo mesmo assim, desmarque **Backup rápido** na etapa Destino ou use `--completo` na [[Versão para o CMD]]. O **banco completo** é sempre copiado, em qualquer caso.

### Onde ficam os backups?

Por padrão, em **`BKP PJC PJECALC`**, na Área de Trabalho. Dá para trocar em [[Configurações]]. Veja a estrutura em [Fazer backup → Onde ficam os arquivos](Fazer-backup#onde-ficam-os-arquivos).

### Posso guardar os backups no OneDrive, no Google Drive ou num pendrive?

Sim: escolha a pasta sincronizada ou o pendrive como pasta de backups. Em **pendrive e rede** não há Lixeira, então a limpeza de backups antigos apagaria de vez; o programa avisa antes.

### Como sei se o backup automático está rodando?

Em **⚙ → Backup automático**, a linha de estado mostra "Ligado", o próximo horário e o resultado do último. Se um backup automático falhar, for pulado ou deixar de rodar por vários dias, o programa avisa com uma faixa vermelha ao abrir e com uma notificação do Windows. Veja [[Backup automático]].

### Restaurei e o cálculo ficou com outro número

É o normal do PJe-Calc: cada `.PJC` importado vira um cálculo **novo**, com número novo. Para pôr os números em ordem depois, use a aba [[Numeração|Numeração dos cálculos]].

### Como evito cálculos duplicados?

Na restauração e na migração, os que **parecem já existir** no destino vêm **desmarcados**, com a etiqueta "Parece já existir (nº X)" ou "Já existe no destino (nº X)". Veja [[Restaurar]].

### Posso desfazer uma restauração ou uma migração?

Sim. Antes de importar qualquer coisa, o programa guarda uma cópia do banco de destino. Ela aparece no [[Histórico|Histórico e busca]]; clique em **Restaurar banco** nesse item e a versão volta a ser como era antes.

### Na migração, todos os cálculos vieram desmarcados

Quer dizer que todos já existem na versão de destino, provavelmente de uma migração anterior. Cada um mostra o número que tem no destino, em "Já existe no destino (nº X)". Se quiser levar de novo, marque à mão.

### A numeração dos cálculos pulou (1, 2, 33…)

Não é defeito nos cálculos. O banco do PJe-Calc reserva os números de 32 em 32, e quando o PJe-Calc fecha de forma anormal (queda de energia, computador desligado com ele aberto) os números reservados se perdem. A aba [[Numeração|Numeração dos cálculos]] faz o PJe-Calc reservar 1 número por vez, para isso não acontecer de novo, e pode colocar os cálculos em sequência.

### Dá para mudar o número de um cálculo?

Pelo PJe-Calc, não. A aba [[Numeração|Numeração dos cálculos]] do PJe-Calc Backup muda o número direto no banco, com cópia de segurança, conferência e opção de desfazer. Isso não é uma função oficial do PJe-Calc.

### Meus dados vão para a internet?

Não. Tudo roda **somente no seu computador**. As únicas consultas à internet, que podem ser desligadas em **⚙ → Atualizações**, são:

- a verificação de versão nova do PJe-Calc Backup, na página do projeto no GitHub;
- o aviso de versão nova do PJe-Calc, na página de instalação do site do TRT da 8ª Região.

Downloads só acontecem quando você clica em **Atualizar agora** ou em **Baixar e instalar**. Em nenhum caso algum dado seu é enviado.

### Os backups têm dados sensíveis?

Sim. Os `.PJC`, o banco e a planilha têm nomes, CPF e outros dados das partes. Guarde-os em local seguro e **nunca** os coloque em repositórios públicos nem os anexe a uma *issue*.

### Encontrei um problema. Como relato?

Clique em **Relatar um problema**, no rodapé do programa:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/relatar-problema.png" alt="Tela Relatar um problema" width="760">

1. Conte o que aconteceu no campo de cima.
2. Embaixo, o programa já preenche as **informações técnicas**: versão do programa e do Windows, versões do PJe-Calc encontradas e as últimas operações. Os **nomes das partes, os números de processo e os CPFs são trocados** por `[nome]`, `[processo]` e `[CPF]`. Dá para apagar o que não quiser mandar.
3. Escolha por onde enviar:
   - **Enviar por e-mail…** abre o seu programa de e-mail com a mensagem pronta para **pjecalcbkp@gmail.com**;
   - **Enviar pelo GitHub…** abre uma *issue* pública já preenchida (precisa de conta no GitHub);
   - **Copiar o texto** copia tudo, para colar onde preferir.

Nada é enviado sozinho: você confere a mensagem antes de mandar. Se for colar um `relatorio.txt` à mão, **apague os nomes das partes antes**.

### O que o programa ainda não faz ou não garante?

- **Versões do PJe-Calc:** foi testado na 2.13.0, na 2.14.0 e na 2.16.0. O passo automático da primeira abertura de uma versão recém-instalada foi conferido só na 2.16.0; numa versão diferente, o programa não mexe e pede para abrir a versão uma vez pelo atalho oficial.
- **Aviso de versão nova do PJe-Calc:** depende do formato da página de instalação no site do TRT8. Se o site mudar, o aviso deixa de aparecer até o programa ser atualizado. O download é conferido pelo código MD5 que o próprio TRT8 publica, que mostra que o arquivo chegou igual ao da página.
- **Espaço em disco:** a conta é uma estimativa com folga; o backup costuma ocupar menos.
- **Mudar o número dos cálculos:** não é uma função oficial do PJe-Calc. Só é liberada nas versões conferidas, sempre com cópia de segurança e opção de desfazer. Veja [[Numeração dos cálculos]].
- **Senha nos backups:** os backups ainda não têm senha. Guarde-os num lugar seguro.
