# Perguntas frequentes

### O Windows mostrou "O Windows protegeu o computador". É seguro?

O aviso aparece porque o programa não tem assinatura digital, que é paga. Clique em **Mais informações → Executar assim mesmo**. O código é aberto e os arquivos são compilados pelo próprio GitHub; o SHA-256 de cada um aparece na página da versão.

### O programa não encontrou a minha versão do PJe-Calc.

Na etapa **Versões** do backup, use **Adicionar pasta…** e indique a pasta da instalação, a que tem `iniciarPjeCalc.bat`, por exemplo `C:\pjecalc-windows64-2.16.0`.

### Uma versão aparece como "Sem cálculos".

Ela ainda não tem banco de dados. Abra essa versão **uma vez pelo atalho oficial** do PJe-Calc; na primeira abertura, ele cria o banco.

### Preciso fechar o PJe-Calc antes do backup?

Salve o que estiver editando. Se o PJe-Calc estiver aberto, o programa o **fecha com segurança**, como o "Sair" do ícone perto do relógio, e o **reabre no final**. Ele nunca encerra à força. Durante a operação, não abra o PJe-Calc pelo atalho.

### Apareceu "É preciso ter o Microsoft Edge ou o Google Chrome".

A exportação e a importação de `.PJC` usam o Edge ou o Chrome de forma invisível. Instale um deles. Sem eles, ainda dá para copiar o **banco de dados completo**.

### Restaurei e o cálculo ficou com outro número.

É o normal do PJe-Calc: cada `.PJC` importado vira um cálculo **novo**, com número novo.

### Como evito cálculos duplicados?

Na restauração e na migração, os que **parecem já existir** no destino vêm **desmarcados**. Veja [[Restaurar]].

### O backup rápido pode deixar passar uma alteração?

Ele compara o contador de versão que o próprio PJe-Calc atualiza a cada gravação, no cálculo e em todas as partes ligadas a ele. Se quiser exportar tudo de novo mesmo assim, desmarque **Backup rápido** na etapa Destino ou use `--completo` na [[Versão para o CMD]]. O **banco completo** é sempre copiado, em qualquer caso.

### Onde ficam os backups?

Por padrão, em **`BKP PJC PJECALC`**, na Área de Trabalho. Dá para trocar em [[Configurações]]. Veja a estrutura em [Fazer backup → Onde ficam os arquivos](Fazer-backup#onde-ficam-os-arquivos).

### Posso guardar os backups no OneDrive, no Google Drive ou num pendrive?

Sim: escolha a pasta sincronizada ou o pendrive como pasta de backups. Atenção: em **pendrive e rede** não há Lixeira, então a limpeza de backups antigos apagaria de vez (o programa avisa antes).

### Meus dados vão para a internet?

Não. Tudo roda **somente no seu computador**. A única consulta à internet é a verificação de versão nova no GitHub, que pode ser desligada, e o download da versão nova, quando você clica em "Atualizar agora".

### Os backups têm dados sensíveis?

Sim. Os `.PJC`, o banco e a planilha têm nomes, CPF e outros dados das partes. Guarde-os em local seguro e **nunca** os coloque em repositórios públicos nem os anexe a uma *issue*.

### Encontrei um problema. Como relato?

Abra uma [issue](https://github.com/lfeliipeadv-stack/pjecalc-backup/issues) dizendo a versão do PJe-Calc e do Windows, e o que aconteceu. Se colar o `relatorio.txt`, **apague os nomes das partes antes**.
